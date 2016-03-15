After [install and set up](https://github.com/telefonicaid/netphony-abno/wiki/1.-Set-up-and-installation) both VM (PCEServer and TransportNode) we can follow the execution instructions:

#Execution 
In PCEServer we can execute the command below to run scenario. We should be stay in /home/tid/ABNO location. 

```./restart_abno.sh “Orchestrator_scenario” “Domain_scenario” ```

* “Orchestrator_scenario” should be stay locate in /home/tid/ABNO/scenarios/“Orchestrator_scenario” 
* “Domain_scenario” should be stay locate in /home/tid/scenarios/“Domain_scenario” 

For example the VM includes some scenarios to test.
```./restart_abno.sh IdealistAudit TriangleSSON ```

Via these scripts the processes in TN nodes are launched, although you should be specify its IP Addresses in xml file configuration like we explain below.  

##Scenarios 

###Orchestrator_scenario 
This folder contains the configuration .xml file of ABNO, as it shows in the next figure:
<!--img src="https://cloud.githubusercontent.com/assets/4171978/11126970/e6b1ebb2-8971-11e5-8379-585a19c5d12f.png" width="500"-->
```xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
    <TMAddress>localhost</TMAddress>
	<TMPort>1239</TMPort>
	<ABNOPort>4445</ABNOPort>
	<PCEPPortPM>4444</PCEPPortPM>
	<PMAddress>localhost</PMAddress>
	<ABNOMode>4</ABNOMode>
	<VNTMPort>4190</VNTMPort>
	<VNTMParameters>localhost</VNTMParameters>
	<VNTMAddress>localhost</VNTMAddress>
	<PCEParameterslist>
		<PCEParameters>
			<PCEMode>2</PCEMode>
			<PCEPort>4189</PCEPort>
			<PCEAddress>192.168.1.200</PCEAddress>
			<Policy>
			    <WFName>L0ProvisioningWF</WFName>
				<MediaChannel>	
					<OFCode>60000</OFCode>
				</MediaChannel>
				<L0PCECapabilities>
					<Instantiation>true</Instantiation>
				</L0PCECapabilities>
			</Policy>
		</PCEParameters>
	</PCEParameterslist>	
</config>
```

###Domain_scenario 
This scenario should have three subfolders, gui, nodeConfig and pce. 

* **gui**: This folder contains configurations to web gui 
* **nodeConfig**: This folder contains configurations to web gui about its topology. In *.xml file should be contains nodes and links information. Node list is obtained from this file is used to run TN virtual machines. 
* **pce**: This folder contains configuration files about ABNO, PCE, TM, (PCE architecture elements) etc. if it is required to execute in the domain. 
 
See [Emulator wiki page]() for more details about the configuration files present in this folder.

##Execution without scripts
In order to run the ABNOController implementation, there are a set of pre-requites:
* A PCE has to be running and listening before the ABNO Controller is started. Otherwise, if there isn't a PCE listening for new sessions, the controller will shut down. Please read the [netphony-pce](https://github.com/telefonicaid/netphony-pce) project to see how to configure it.
* To start ABNOController it is required to configure an .xml file with the ABNO parameters.

To start the ABNOController run next command (assuming ABNO.jar packages the library classes):
``` haxe
java -cp ABNO.jar:rest_of_libraries_jars es.tid.abno.modules.ABNOController ABNOConfiguration.xml -Dname=ABNOController
```

#Create an LSP throw ABNO Controller

<!--comment
curl localhost:4445?Operation_Type=L0ProvisioningWF&Source_Node=192.168.1.1&Destination_Node=192.168.1.3&Operation=add&ID_Operation=1234&Bandwidth=30000'
-->
```
curl -X POST -H "Content-type:application/json" -u admin:pswd1 http://127.0.0.1:4445/restconf/config/calls/call/1/ -d '{"callId":"1","aEnd":{"routerId":"192.168.1.1","interfaceId":"1","endpointId":"TN1_1"},"zEnd":{"routerId":"192.168.1.3","interfaceId":"2","endpointId":"TN2_2"},"trafficParams":{"latency":100,"reservedBandwidth":107.1},"transportLayer":{"layer":"ethernet", "direction":"bidir"}}'
```
See [COP examples page](https://github.com/ict-strauss/COP/tree/master/examples) for more details.