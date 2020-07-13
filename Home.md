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

## Start with custom screen resolution for VNC Viewer:
add the following parameter to the docker call:
```
-e RESOLUTION=1920x980
open in VNC viewer:  http://localhost:5900
```
## List of available software in the Desktop
* Datalad 0.13.0 (great interface for version control of data using git-annex)
* Fish Shell 3.1.0 (shell with autocomplete)
* Git 2.25.1 (version control)
* Git-Annex 8.20200226 (version control of data)
* Julia 1.4.1 (programming language)
* Lmod 6.6 (for handling different versions of software)
* Nipype 1.5.0 (workflow system for neuro-imaging)
* Python 3.8.2 (programming language)
* Rclone v1.50.2 (rsync for cloud storage providers)
* Rsync 3.1.3 (synchronization of data)
* Singularity 3.5.3 (container runtime)
* Visual Studio Code 1.46.1 (code editor and development environment)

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

## Desktop modifications
* window tiling is set to: SHIFT-ALT-CTRL-{left,right,up,down}

