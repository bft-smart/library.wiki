There are several demo applications deployed together with the BFT-SMaRt source code.
These demos are in the package `bftsmart.demo`.

BFT-SMaRt has a configuration file with options to run the protocol. The configuration file is in config/system.config. A short description is provided before each parameter, and values are set for the most common operations.

Before running the protocol, the configuration file config/hosts.config must be updated with the information about the servers where the protocol is being executed. The file is in the format:

    #server id, address and port (the ids from 0 to n-1 are the service replicas)
    0 127.0.0.1 10000
    1 127.0.0.1 11000
    2 127.0.0.1 12000
    3 127.0.0.1 13000

There is a script created to setup the packages and required libraries. This script is "runsmart.bat" in Windows and "runsmart.sh" script em UNIX-like systems (Linux, MacOS, etc.). These scripts can easily be adapted to run other demos or use BFT-SMaRt in other operating systems. It is important to run the scripts from the BFT-SMaRt root folder, as it is considered the base do find the libraries.

The client_id parameter accepted in BFT-SMaRt clients is used as an unique identifier of the client. It is essential for the protocol to order the messages consistently across the replicas. If the protocol is using client signatures, a key with the clients and servers keys must be provided in the config/keys. For testing purposes, several keys are delivered with the source code.
The parameter system.communication.useSignatures in system.config defines if signatures will be considered or not.

## CounterServer

!CounterServer is an application where clients submits messages to replica, messages are ordered and the throughput is displayed to the user. It has no real application but is useful to verify the system functioning and performance.

#### Start the servers (4 replicas, to tolerate 1 fault)

    runscripts/smartrun.sh bftsmart.demo.counter.CounterServer 0
    runscripts/smartrun.sh bftsmart.demo.counter.CounterServer 1
    runscripts/smartrun.sh bftsmart.demo.counter.CounterServer 2
    runscripts/smartrun.sh bftsmart.demo.counter.CounterServer 3

The only parameter is the replica id that must be assigned sequentially starting on 0.

#### Start a client

if `<increment>` equals 0 the request will be read-only. Default `<number of operations>` equals 1000

    runscripts/smartrun.sh bftsmart.demo.counter.CounterClient <client_id> <increment> [<number of operations>]

## Random

This demo consists of random generation of arguments and an operator that is applied to them. It can be executed similarly to the Counter demo, but using the 'RandomServer' and 'RandomClient' classes located in the package 'bftsmart.demo.random'.

## BFTMap

BFTMap is a table of tables simulating a database.
It creates a !HashMap in the server and the replicas maintain the state of the table with the operations executed by the clients.

#### Start the servers (4 replicas, to tolerate 1 fault)

    runscripts/smartrun.sh bftsmart.demo.bftmap.BFTMapServer 0
    runscripts/smartrun.sh bftsmart.demo.bftmap.BFTMapServer 1
    runscripts/smartrun.sh bftsmart.demo.bftmap.BFTMapServer 2
    runscripts/smartrun.sh bftsmart.demo.bftmap.BFTMapServer 3

The only parameter is the replica id that must be assigned sequentially starting on 0.

#### Start a client

    runscripts/smartrun.sh bftsmart.demo.bftmap.BFTMapClient <client_id>

This client will send repeated keys to the server until the process is killed.
It is useful when several different clients are created, so it is possible to verify the ordering and concurrent execution of the messages.

Another client for the BFTMap demo is BFTMapInteractiveClient. That client works accepting inputs from the user to create tables and insert values in the server.

The command line to start the client is:

    runscripts/smartrun.sh bftsmart.demo.bftmap.BFTMapInteractiveClient <client_id>

After start the client, instructions will be displayed on how to input values.

## Yahoo! Cloud Serving Benchmark

You can run a Yahoo! Cloud Serving Benchmark (YCSB) with BFT-SMaRt by executing the scripts './runscripts/startReplicaYCSB.sh' and './runscripts/ycsbClient.sh'.