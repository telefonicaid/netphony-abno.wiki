This page shows how to ask the ABNO controller for different workflows using the North Bound Interface. For every provisioning use case are shown all the demo steps and the parameters for the GET or POST requests. This document is focused in only in the Layer Zero provisioning.

# Layer Zero Provisioning
The parameters in the NBI for the Layer Zero provisioning request are the following:
* ID_Operation (mandatory). This parameter is a unique number to identify the operation from each user. This value is used to correlate different operations with the ABNO controller like deletion, re-optimization. 
* Operation Type (mandatory). This string is mapped to the workflow that the ABNO controller has to execute. For this workflow the value is: “L0ProvisioningWF”.
* Source and Destination Node (mandatory). These variables contain the management IPs used to identify (and configure) the routers. 
* Source and Destination Interface (optional). These variables contain the management IPs used to identify (and configure) the routers. 
* Suggested Route (optional). These variables contain the management IPs used to identify (and configure) the routers. 
    - Record Route Object (mandatory). This is a list of unnumbered interfaces (IP:Label) or numbered interface.
    - n, m. This are the parameters to defined the flexgrid channel.
    - mod_format. This is the modulation format for the transponder (QPSK, 8QAM, 16QAM).
* Operation (mandatory). This parameter can take two values: add, to create a new L0 service, and delete, to turn off an existing service.

Example:
```
{
“ID_Operation”:”3456”
"Operation Type": “L0ProvisioningWF",
"Source Node": “172.16.2.1",
"Source Interface": “3",
"Destination Node": “172.16.2.3",
"Destination Interface": “2",
"Operation": "add"
“Suggested Route”: {“RRO”:“172.16.2.1:3, 172.16.2.2:2, 172.16.2.3:2”, “n”:”3”, “m”:”3”, ”mod_format”:”QPSK”}
}
```
