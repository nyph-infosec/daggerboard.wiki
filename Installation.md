---
Two installation methods are provided: Docker and an installer script. The two installation options can be downloaded [on the project releases page](https://github.com/nyph-infosec/daggerboard/releases). For manual installation steps, see the section **Manual Install**.

##### Option 1 - Installer Script
1. Make the .bin executable
```
chmod +x DaggerBoard_Installer.bin
```

2. Run the binary to install the application
```
sudo ./DaggerBoard_Installer.bin
```
Note: You will be prompted to enter an admin password and IP address of the server.

3. Reboot the server


##### Option 2 - Docker
1. Load the package into Docker


```
sudo docker load --input daggerboard_docker_image.tar
```

2. Run the container
```
sudo docker run -p443:443 -d -v dagger-vol:/var/lib/mysql daggerboard:version1
```
