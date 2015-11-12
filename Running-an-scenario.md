## Running an scenario

In order to run the ABNOController implementation, there are a set of pre-requites:
* A PCE has to be running and listening before the ABNO Controller is started. Otherwise, if there isn't a PCE listening for new sessions, the controller will shut down. Please read the [netphony-pce](https://github.com/telefonicaid/netphony-pce) project to see how to configure it.
* To start ABNOController it is required to configure an .xml file with the ABNO parameters, as it shows in the next figure:
![ABNO XML](https://cloud.githubusercontent.com/assets/4171978/11126970/e6b1ebb2-8971-11e5-8379-585a19c5d12f.png)

To start the ABNOController run next command (assuming ABNO.jar packages the library classes):
``` haxe
java -cp ABNO.jar:rest_of_libraries_jars es.tid.abno.modules.ABNOController ABNOConfiguration.xml -Dname=ABNOController
```

Create an LSP throw ABNO Controller:

```
curl localhost:4445?Operation_Type=L0ProvisioningWF&Source_Node=192.168.1.1&Destination_Node=192.168.1.3&Operation=add&ID_Operation=1234&Bandwidth=30000'
```