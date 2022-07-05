---
Two installation methods are provided: Docker and an installer script. The two installation options can be downloaded [on the project releases page](https://github.com/nyph-infosec/daggerboard/releases). For manual installation steps, see the section **Manual Install**.

##### Installer Script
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


##### Docker
1. Load the package into Docker


```
sudo docker load --input daggerboard_docker_image.tar
```

2. Run the container
```
sudo docker run -p443:443 -d -v dagger-vol:/var/lib/mysql daggerboard:version1
```

#### Manual Install Steps
---
To install DaggerBoard on an OS that is not supported, you must ensure that you have the necessary OS dependencies prior to running steps outlined in the installer script.

Install the OS equivalent of the following on your system:
   ```
    python3-pip
    python3-django
    apache2-bin
    apache2-data
    apache2-utils
    apache2
    libapache2-mod-wsgi-py3
    wget
    vim
    cron
    mariadb-server
    libmariadb-dev
    libmariadb3
    libmariadbclient-dev
    libsasl2-dev
    redis
    curl
    libsasl2-dev
    libldap2-dev
   ```
