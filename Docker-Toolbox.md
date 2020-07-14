## Quickstart Guide for Docker Toolbox for Windows/Mac
1. Install Docker from here: https://docs.docker.com/toolbox/toolbox_install_windows/ (for Windows) or https://docs.docker.com/toolbox/toolbox_install_mac/ (for Mac).

2. Create a local folder where the downloaded software packages will be stored, e.g. ~/vnm in Mac, or C:\vnm in Windows 

3. Open a Docker QuickStart terminal. 
> If the terminal opens successfully, then type the following command to automatically download the vnm container and run it:
```
for Windows:
docker run --privileged --name vnm -v /c/vnm:/vnm -p 6080:80 vnmd/vnm:latest
```
```
for Mac:
docker run --privileged --name vnm -v ~/vnm:/vnm -p 6080:80 vnmd/vnm:latest
```
> If there is an error message like this: "xx:xx:xx.xxxxxx power up failed vrc=verr_supdrv_no_raw_mode_Hyper_v_root, rc=E-Fail (xxxxxxxxx)", then do the following:
```
Uninstall Docker Toolbox and the Oracle VM VirtualBox.  
```
```
Go to Turn Windows features on or off from the Start menu and disable these 3 features:  
* Virtual machine platform 
* Windows hypervisor platform
* Windows subsystem for Linux
```
```
Run the following in PowerShell: 
DISM /Online /Disable-Feature:HypervisorPlatform. 
```
```
Reboot.  
```
```
Run the following command: 
bcdedit /set hypervisorlaunchtype off.  
```
```
Repeat Step 1 to reinstall the Docker Toolbox and the Oracle VM VirtualBox.  
```
4. Once VNM is downloaded i.e. "Listening on http://localhost:6079 (run.py:87)" is displayed in terminal, open a browser and go to:
```
http://localhost:6080 
```
```
If this results in the error message: "This site can't be reached", then go to:  
http://192.168.99.100:6080/
```
```
If this works successfully, then the vnm container opens.  
```
## List of available neuroimaging packages:
[list all available neuroimaging containers](https://github.com/NeuroDesk/caid/blob/master/Containerlist.md) 

5. Stop the vnm container by pressing control-C then by running the following command:
```
docker stop vnm
```
6. Delete the vnm container by running the following command:
```
docker rm vnm
```
7. Shut down the Virtual Machine by running the following command:
```
docker-machine stop
```