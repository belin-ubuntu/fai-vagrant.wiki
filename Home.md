# Welcome to the fai-vagrant wiki!
## Generate Vagrant Libvirt compatible image, based with Debian Bullseye
This repository containing the Basic Debian Bullseye system package lists to generate a Vagrant Libvirt compatible qcow2 disk image.
You need use following commands to generate a disk image an Ubuntu 20.04 or a Debian Bullseye system:
```
sudo apt-get install --no-install-recommends fai-server git
sudo apt-get install fai-client fai-setup-storage git fai-client
mkdir -p /srv/fai/config
git clone https://github.com/belin-ubuntu/fai-vagrant.git /srv/fai/config
fai-diskimage -v -S300G -u live-build -cDEBIAN,DHCPC,DEMO,FAIBASE,CLOUD,BULLSEYE,DEBIAN_DEVEL,SSH_SERVER,STANDARD,NONFREE,FAIME,GRUB_PC,AMD64 your_destination_directory/box.qcow2
```
## Packaging with final Vagrant box
Based with previous example, with the your_destination_directory you need creating a metadata.json file with following content:
```
            {
              "provider": "libvirt",
              "format": "qcow2",
              "virtual_size": 300
            }
```

Final, you need creating a Vagrant file in the destination_directory, and packaging the custom box with box.img file:
```
cd your_destination_directory
tar -cz -f custom.box metadata.json Vagrantfile box.img
```
