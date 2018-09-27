BFT-SMaRt provides a middleware to replicate request from multiple clients to multiple servers. This page has the instructions to download and install BFT-SMaRt.

### Download

First, download the latest stable version of BFT-SMaRt from [our site](http://bft-smart.github.io/library/) or from the [repository](https://github.com/bft-smart/library).

### Installation

BFT-SMaRt's code must be installed in each replica and client that will use it.
To do so, first, extract the downloaded archive. After that, copy the following files and folders to each of the replicas and clients:

- bin/BFT-SMaRt.jar
- config/
- lib/

After copying the files to the replicas, the first step is to get the IP addresses from each replica and define a port for each one to receive the messages from other replicas. After that, edit the file config/hosts.config in each replica to set the IP address and port for each one. The information must be the same across all replicas. Let's use as example this configuration:

    0 127.0.0.1 10001
    1 127.0.0.2 10001
    2 127.0.0.3 10001
    3 127.0.0.4 10001

For each line, the first parameter is the replica ID. The second parameter is the IP address and the third is the port. This information must be the same across all replicas.

If you wish to install all BFT-SMaRt replicas in the same host, do not forget to assign different ports to each replica, like this:

    0 127.0.0.1 10000
    1 127.0.0.1 11000
    2 127.0.0.1 12000
    3 127.0.0.1 13000

By now you should be able to start replicas and run demo examples included in BFT-SMaRt binary. Instructions to run these demos can be found at our [Demos page](https://github.com/bft-smart/library/wiki/BFT-SMaRt-Demos).

Below, we describe how to use BFT-SMaRt to build your own application. We will take as an example a implementation of the `java.util.Map` interface. In this example, multiple clients will be able to perform operations in a `TreeMap`, whose data will be replicated among several replicas.

### Preliminaries

The implementation uses generic types to allow key-value pairs to be of any type (in this example, key-value pairs are Strings).

Firstly, all operations supported by the application are specified in the following enum, shared by both clients and servers:

```
package bftsmart.demo.map;

public enum MapRequestType {
	PUT, 
	GET, 
	SIZE, 
	REMOVE, 
	KEYSET;
}
```

### Client code

Now we start by creating the client implementation of the Map interface.

```
package bftsmart.demo.map;

// Classes that need to be declared to implment this replicate Map
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.ObjectInput;
import java.io.ObjectInputStream;
import java.io.ObjectOutput;
import java.io.ObjectOutputStream;
import java.util.Collection;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

//This is the class that provides connection to replicated system
import bftsmart.tom.ServiceProxy;

public class MapClient<K, V> implements Map<K, V> {
```

The interface java.util.Map defines several methods to be implemented. The objective of this example is to show how to extend BFT-SMaRt to do your own application, thats why, we will only implement the methods put(K, V), get(Object), remove(Object), size() and keySet().

The TreeMap we are creating will be implemented as a BFT-SMARt client that interact with replicas through the class bftsmart.tom.ServiceProxy, which can interact with the replicas in a transparent way. We will also create a constructor to pass the client ID as a parameter, so the requests performed by this client will be uniquely identified.

```
	ServiceProxy serviceProxy;
		
	public MapClient(int clientId) {
		serviceProxy = new ServiceProxy(clientId);
	}
```

To implment the put method, we use ByteArrayOutputStream and ObjectOutputStream to encode client's <key, value> pair into a byte array, since the ServiceProxy.invokeOrdered method takes a byte array as paramenter. We are using the invokeOrdered method because put is a write operation, hence it is necessary to guarantee that all replicas see the same sequence of operations.

```
	@Override
	public V put(K key, V value) {
		try (ByteArrayOutputStream byteOut = new ByteArrayOutputStream();
				ObjectOutput objOut = new ObjectOutputStream(byteOut);) {
			
			objOut.writeObject(MapRequestType.PUT);
			objOut.writeObject(key);
			objOut.writeObject(value);
			
			objOut.flush();
			byteOut.flush();
			
			byte[] reply = serviceProxy.invokeOrdered(byteOut.toByteArray());
			if (reply.length == 0)
				return null;
			try (ByteArrayInputStream byteIn = new ByteArrayInputStream(reply);
					ObjectInput objIn = new ObjectInputStream(byteIn)) {
				return (V)objIn.readObject();
			}
				
		} catch (IOException | ClassNotFoundException e) {
			System.out.println("Exception putting value into map: " + e.getMessage());
		}
		return null;
	}
```

The get method is similar to the put method. The difference is that get invokes theServiceProxy.invokeUnordered method to read values. The invokeUnordered method will not trigger the BFT-SMaRt's protocol to order the requests since it is a read-only operation, which does not change the state of the application.

```
	@Override
	public V get(Object key) {
		try (ByteArrayOutputStream byteOut = new ByteArrayOutputStream();
				ObjectOutput objOut = new ObjectOutputStream(byteOut);) {
			
			objOut.writeObject(MapRequestType.GET);
			objOut.writeObject(key);
			
			objOut.flush();
			byteOut.flush();
			
			byte[] reply = serviceProxy.invokeUnordered(byteOut.toByteArray());
			if (reply.length == 0)
				return null;
			try (ByteArrayInputStream byteIn = new ByteArrayInputStream(reply);
					ObjectInput objIn = new ObjectInputStream(byteIn)) {
				return (V)objIn.readObject();
			}
				
		} catch (IOException | ClassNotFoundException e) {
			System.out.println("Exception getting value from map: " + e.getMessage());
		}
		return null;
	}
```

The remove method will look similar to the put method, since removing a key is also a write operation.

```
	@Override
	public V remove(Object key) {
		try (ByteArrayOutputStream byteOut = new ByteArrayOutputStream();
				ObjectOutput objOut = new ObjectOutputStream(byteOut);) {
			
			objOut.writeObject(MapRequestType.REMOVE);
			objOut.writeObject(key);
			
			objOut.flush();
			byteOut.flush();
			
			byte[] reply = serviceProxy.invokeOrdered(byteOut.toByteArray());
			if (reply.length == 0)
				return null;
			try (ByteArrayInputStream byteIn = new ByteArrayInputStream(reply);
					ObjectInput objIn = new ObjectInputStream(byteIn)) {
				return (V)objIn.readObject();
			}
				
		} catch (IOException | ClassNotFoundException e) {
			System.out.println("Exception removing value from map: " + e.getMessage());
		}
		return null;
	}
```

The size and keyset methods are almost the same as get, with the difference that they do not pass any parameter.

```
	@Override
	public int size() {
		try (ByteArrayOutputStream byteOut = new ByteArrayOutputStream();
				ObjectOutput objOut = new ObjectOutputStream(byteOut);) {
			objOut.writeObject(MapRequestType.SIZE);
			objOut.flush();
			byteOut.flush();
			
			byte[] reply = serviceProxy.invokeUnordered(byteOut.toByteArray());
			try (ByteArrayInputStream byteIn = new ByteArrayInputStream(reply);
					ObjectInput objIn = new ObjectInputStream(byteIn)) {
				return objIn.readInt();
			}
				
		} catch (IOException e) {
			System.out.println("Exception reading size of map: " + e.getMessage());
		}
		return -1;
	}

	@Override
	public Set<K> keySet() {
		try (ByteArrayOutputStream byteOut = new ByteArrayOutputStream();
				ObjectOutput objOut = new ObjectOutputStream(byteOut);) {
			
			objOut.writeObject(MapRequestType.KEYSET);
			
			objOut.flush();
			byteOut.flush();
			
			byte[] reply = serviceProxy.invokeUnordered(byteOut.toByteArray());
			try (ByteArrayInputStream byteIn = new ByteArrayInputStream(reply);
					ObjectInput objIn = new ObjectInputStream(byteIn)) {
				int size = objIn.readInt();
				Set<K> result = new HashSet<>();
				while (size-- > 0) {
					result.add((K)objIn.readObject());
				}
				return result;
			}
				
		} catch (IOException | ClassNotFoundException e) {
			System.out.println("Exception getting keyset from map: " + e.getMessage());
		}
		return null;
	}
```

Given that in this example we do not aim to support all methods provided by the Map interface, we need to implement the remaining methods using the following code:

```
throw new UnsupportedOperationException("Not supported yet.");
```

### Replica code

To implement the application on replicas, an object must be instantiated to deliver client requests to that application.

BFT-SMaRt requires the replicas to implement the `Executable` and 
`Recoverable` interfaces. The `Executable` interface defines methods to process ordered and unordered requests. The application must implement it's business logic within these methods.

The `Recoverable` interface defines methods to manage the application's state. It is used to store the state during system execution and fetch it back if a replica fails or is added into the system on-the-fly.

In our example, we extend the class `DefaultSingleRecoverable`, which provides a basic state management strategy. It extends the `SingleExecutable` interface, that receives one request at a time from BFT-SMaRt.

### Request processing

```
package bftsmart.demo.map;

// Classes that need to be declared to implement this replicated Map
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.ObjectInput;
import java.io.ObjectInputStream;
import java.io.ObjectOutput;
import java.io.ObjectOutputStream;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
import java.util.logging.Level;
import java.util.logging.Logger;

// These are the classes which receive requests from clients
import bftsmart.tom.MessageContext;
import bftsmart.tom.ServiceReplica;
import bftsmart.tom.server.defaultservices.DefaultSingleRecoverable;

public class MapServer<K, V> extends DefaultSingleRecoverable {

	private Map<K, V> replicaMap;
	private Logger logger;

	public MapServer(int id) {
		replicaMap = new TreeMap<>();
		logger = Logger.getLogger(MapServer.class.getName());
		new ServiceReplica(id, this, this);
	}

	public static void main(String[] args) {
		if (args.length < 1) {
			System.out.println("Usage: demo.map.MapServer <server id>");
			System.exit(-1);
		}
		new MapServer<String, String>(Integer.parseInt(args[0]));
	}
```

The Map<K, V> table is the actual object in which the data will be stored in the server. The ServiceReplica object is responsible for delivering requests and return replies. We also need to implement the main method, since MapServer is also responsible for launching the processes associated with the application and the BFT-SMaRt replication protocol and it is here that is defined that key and value are of type String.

Because BFT-SMaRt provides execution of ordered and unordered requestes, we need to implement abstract methods appExecuteOrdered and appExecuteUnordered. Operations that are of type writes (put, remove) and reads (get, size, keyset) are implemented in appExecuteOrdered, but only read operations are implemented in appExecuteUnordered.
The implmentation of this two methods are similares. Starts by parsing the request type to identify the operation. After that, it reads the respective arguments (if exist), applies the operation into the TreeMap and returns the result that will be delivered to the client that issued the request.

```
	@Override
	public byte[] appExecuteOrdered(byte[] command, MessageContext msgCtx) {
		byte[] reply = null;
		K key = null;
		V value = null;
		boolean hasReply = false;
		try (ByteArrayInputStream byteIn = new ByteArrayInputStream(command);
				ObjectInput objIn = new ObjectInputStream(byteIn);
				ByteArrayOutputStream byteOut = new ByteArrayOutputStream();
				ObjectOutput objOut = new ObjectOutputStream(byteOut);) {
			MapRequestType reqType = (MapRequestType)objIn.readObject();
			switch (reqType) {
				case PUT:
					key = (K)objIn.readObject();
					value = (V)objIn.readObject();

					V oldValue = replicaMap.put(key, value);
					if (oldValue != null) {
						objOut.writeObject(oldValue);
						hasReply = true;
					}
					break;
				case GET:
					key = (K)objIn.readObject();
					value = replicaMap.get(key);
					if (value != null) {
						objOut.writeObject(value);
						hasReply = true;
					}
					break;
				case REMOVE:
					key = (K)objIn.readObject();
					value = replicaMap.remove(key);
					if (value != null) {
						objOut.writeObject(value);
						hasReply = true;
					}
					break;
				case SIZE:
					int size = replicaMap.size();
					objOut.writeInt(size);
					hasReply = true;
					break;
				case KEYSET:
					keySet(objOut);
					hasReply = true;
					break;
			}
			if (hasReply) {
				objOut.flush();
				byteOut.flush();
				reply = byteOut.toByteArray();
			} else {
				reply = new byte[0];
			}

		} catch (IOException | ClassNotFoundException e) {
			logger.log(Level.SEVERE, "Ocurred during map operation execution", e);
		}
		return reply;
	}

	@SuppressWarnings("unchecked")
	@Override
	public byte[] appExecuteUnordered(byte[] command, MessageContext msgCtx) {
		byte[] reply = null;
		K key = null;
		V value = null;
		boolean hasReply = false;

		try (ByteArrayInputStream byteIn = new ByteArrayInputStream(command);
				ObjectInput objIn = new ObjectInputStream(byteIn);
				ByteArrayOutputStream byteOut = new ByteArrayOutputStream();
				ObjectOutput objOut = new ObjectOutputStream(byteOut);) {
			MapRequestType reqType = (MapRequestType)objIn.readObject();
			switch (reqType) {
				case GET:
					key = (K)objIn.readObject();
					value = replicaMap.get(key);
					if (value != null) {
						objOut.writeObject(value);
						hasReply = true;
					}
					break;
				case SIZE:
					int size = replicaMap.size();
					objOut.writeInt(size);
					hasReply = true;
					break;
				case KEYSET:
					keySet(objOut);
					hasReply = true;
					break;
				default:
					logger.log(Level.WARNING, "in appExecuteUnordered only read operations are supported");
			}
			if (hasReply) {
				objOut.flush();
				byteOut.flush();
				reply = byteOut.toByteArray();
			} else {
				reply = new byte[0];
			}
		} catch (IOException | ClassNotFoundException e) {
			logger.log(Level.SEVERE, "Ocurred during map operation execution", e);
		}

		return reply;
	}

	private void keySet(ObjectOutput out) throws IOException, ClassNotFoundException {
		Set<K> keySet = replicaMap.keySet();
		int size = replicaMap.size();
		out.writeInt(size);
		for (K key : keySet)
			out.writeObject(key);
	}
```


### State management

State management is needed to support recovery of replicas. `DefaultRecoverable` provides developers with a basic state management strategy, by periodically performing a checkpoint. This checkpoint is done by taking a snapshot of the application state and storing the following requests into a log. Furthermore, `DefaultRecoverable` also sends the snapshot and correspondent log to replicas that request the state.

It is the onus of the developer to define how the state is encoded (when taking a periodic snapshot) and decoded (when installing a snapshot on the recovered replica). This must be implemented, respectively, in the abstract methods `getSnapshot` and `installSnapshot`. Whereas `getSnapshot` is invoked periodically, `installSnapshot` might be invoked when (1) replicas that are to late to process requests jump to a more up-to-date state, or (2) replicas that were once failed/crashed re-start their execution from scratch.

Below there are simple implementations of these methods, using a methodology similar to the one used to send and receive client requests. 

	@Override
	public void installSnapshot(byte[] state) {
		ByteArrayInputStream bis = new ByteArrayInputStream(state);
		try {
			ObjectInput in = new ObjectInputStream(bis);
			table = (Map<String, String>)in.readObject();
			in.close();
			bis.close();
		} catch (ClassNotFoundException e) {
			System.out.print("Coudn't find Map: " + e.getMessage());
			e.printStackTrace();
		} catch (IOException e) {
			System.out.print("Exception installing the application state: " + e.getMessage());
			e.printStackTrace();
		}
	}

	@Override
	public byte[] getSnapshot() {
		try {
			ByteArrayOutputStream bos = new ByteArrayOutputStream();
			ObjectOutputStream out = new ObjectOutputStream(bos);
			out.writeObject(table);
			out.flush();
			out.close();
			bos.close();
			return bos.toByteArray();
		} catch (IOException e) {
			System.out.println("Exception when trying to take a + " +
					"snapshot of the application state" + e.getMessage());
			e.printStackTrace();
			return new byte[0];
		}
	}

### Test

To test this replicated Map implementation, you can use a small console application to perform operations in the classes we described. This example is similar to the demo found in `bftsmart.demo.bftmap.BFTMapInteractiveClient`.

    package foo.gettingstarted.client;
    
    import java.io.Console;
    import java.util.Scanner;
    
    public class ConsoleClient {
    
    	public static void main(String[] args) {
    		if(args.length < 1) {
    			System.out.println("Usage: ConsoleClient <client id>");
    		}
    
    		HashMapClient client = new HashMapClient(Integer.parseInt(args[0]));
    		Console console = System.console();
    
    		Scanner sc = new Scanner(System.in);
    
    		while(true) {
    			System.out.println("Select an option:");
    			System.out.println("1. ADD A KEY AND VALUE TO THE MAP");
    			System.out.println("2. READ A VALUE FROM THE MAP");
    			System.out.println("3. REMOVE AND ENTRY FROM THE MAP");
    			System.out.println("4. GET THE SIZE OF THE MAP");
    
    			int cmd = sc.nextInt();
    
    			switch(cmd) {
    			case 1:
    				System.out.println("Putting value in the map");
    				String key = console.readLine("Enter the key:");
    				String value = console.readLine("Enter the value:");
    				String result =  client.put(key, value);
    				System.out.println("Previous value: " + result);
    				break;
    			case 2:
    				System.out.println("Reading value from the map");
    				key = console.readLine("Enter the key:");
    				result =  client.get(key);
    				System.out.println("Value read: " + result);
    				break;
    			case 3:
    				System.out.println("Removing value in the map");
    				key = console.readLine("Enter the key:");
    				result =  client.remove(key);
    				System.out.println("Value removed: " + result);
    				break;
    			case 4:
    				System.out.println("Getting the map size");
    				int size = client.size();
    				System.out.println("Map size: " + size);
    				break;
    			}
    		}
    	}
    }

### Running the test

To execute this test it is necessary to reference all the libraries and binaries to the java classpath.

Lets assume ./foo to be the directory were the test is executed. It is necessary to have in this directory the BFT-SMaRt binary (which we assume it is placed in ./foo/bin/BFT-SMaRt.jar), configuration files (./foo/config), the libraries (./foo/lib) and the custom application code we developed (which we assume it is already compiled into a jar file and placed in ./foo/dist/foo.jar).

The ./foo/lib/ directory must contain all libraries from BFT-SMaRt' zip file. The same must be ensured for ./foo/config/, that must contain the configuration files included in the zip file, as well as the modifications to hosts.config that we described in the beginning of this tutorial.

If you are running the test in multiple hosts, please remember to do this process in all replicas and also to set hosts.config up to reflect the correct IPs for the replicas.

Assuming that the current directory is ./foo/, the command to start the replicas is:

<code language="sh">
$ java -cp bin/BFT-SMaRt.jar:lib/*:dist/foo.jar foo.gettingstarted.server.TreeMapServer <replica id>
</code>

It is necessary to instantiate 3f+1 or more replicas to perform this test. The parameter 'f' represents the number of faults we wish to tolerate. TAssuming that the protocol will tolerate one faulty replica, it is necessary to launch four replicas, so you need to repeat the command above with replicas ID from 0 to 3. Replicas must be launched in that order.

To run the console client, the command line is:

<code language="sh">
$ java -cp bin/BFT-SMaRt.jar:lib/*:dist/foo.jar foo.gettingstarted.client.ConsoleClient 1001
</code>

After that the text interface will be displayed and it will be possible to test the implemented TreeMap operations.

#### Code

The complete source code for this example can be found [here](http://bft-smart.github.io/library/foo.zip), and 'foo.jar' can be downloaded [here](http://bft-smart.github.io/library/foo.jar).