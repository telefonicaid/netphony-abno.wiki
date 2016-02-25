## Compilation

The Netphony orchestration suite is build from a set of repositories. Maven tool can be used to make the compilation easier.

The first module needes is the **netphony-network-protocols** (the upload process to maven central is in progress). This module is the protocol library.
 ```bash
    git clone https://github.com/telefonicaid/netphony-network-protocols.git
    cd netphony-network-protocols
    git checkout tags/v1.2.1
    mvn package
    mvn install
 ```

The second module is the **netphony-topology**, which contains the Traffic Engineering Database and BGP-LS Speaker.
  ```bash
    cd ..
    git clone https://github.com/telefonicaid/netphony-topology.git
    cd netphony-topology
    mvn package
    mvn install
 ```




## ABNO installation

This repository contains a reference implementation of the ABNO controller. ABNO uses the following folder structure:
![ABNO Folders](https://cloud.githubusercontent.com/assets/4171978/11126894/8d76c2a2-8971-11e5-8337-9756aba6c2b9.png)

To be done...