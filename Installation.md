## Set-up and installation

### Virtualization environment installation

Two VMs are required to run the scenario: ABNOP/pceserver and tn1. The pceserver is an Ubuntu VM, which not only acts as a PCE, but also as a manager to start, stop GMPLS scenarios as well as sync new versions of the code or scenarios.
The two VMs must be installed on a virtualization environment. The number of transport nodes (tnX) depends on the size of the scenario that we want to emulate, but the minimum set-up would have three nodes. Once tn1 is installed in the host, we can clone this image to have more nodes. The pceserver and the tnX must share the same LAN in the installation to have network connectivity.

The VMs can be downloaded from [this page](https://github.com/telefonicaid/netphony-abno/wiki/Downloads).

### Creating multiple tnX nodes on a VMWare environment

Once the installation is done for the two VMs, we have to clone tn1 image. 

![emulator-vm copy](https://cloud.githubusercontent.com/assets/4171978/13671365/d7b78a3e-e6cf-11e5-83bf-2fffe5094b71.png)

Once the clone is done, we log in in the new VM. The user pass combination is tid/usertn1. We have to perform the following modifications in the configuration:
* Hostname. This must be updated to tnX (f.i. tn2) in /etc/hostname. After reboot the hostname is updated, but this can be done using the command sudo hostname tnX.
* IP address. tn1 has the IP address 192.168.1.1, so the tnX should have 192.168.1.X. This must be done in /etc/networking/interfaces. 
* Hosts. The name solving is done in /etc/hosts. This file contains a line 127.0.0.1 tn1 that should contain tnX.

### Add or Modify files

If it’s necessary modify one or some files, we can use some programs as filezilla or WinSCP to do it.
We select New Site
```File protocol: SFTP
    Host name: pceserver		Port number: 22
    User name: tid		Password: tid
    Login
 ```

 As we see in the picture below, we can access any file from the virtual machine and therefore modify, delete or create a new one. 
![emulator-sftp](https://cloud.githubusercontent.com/assets/4171978/13671430/359327f8-e6d0-11e5-98ac-ab9fb4384466.png)

To be able to check the modifications we do, updating or including new code or files, we must restart the scenario with PCE. For this we have to create a new PCE.jar file with the code updates (we export the new code in a PCE.jar file).
The PCE.jar file is located in: /usr/local/pce/lib/PCE.jar.

![emulator-sftp2](https://cloud.githubusercontent.com/assets/4171978/13671458/60c29706-e6d0-11e5-8791-8132fd7f286d.png)

To test the modifications, we must replace, using filezilla or WinSCP, the old PCE.jar file (located in vm) by the new PCE.jar (located in our pc) and then restart the scenario
tid@pceserver:~/execution$ ./restart_emulation.sh TriangleSSON

