Resources
=========

Further documentation/resources:

- [Detailed Help](Help)
- [General Examples](Examples)
- [Detailed Examples](Detailed)
- [Imagecraft Examples](Imagecraft)
- [Check Config](Config)
- [Dryrun Examples](Dryrun)

Standard help:

```
./chausie.sh --help

Usage: chausie.sh [OPTIONS...]
-----
 --action*) 
   Action to perform (e.g. createvm,deletevm)
 --arch) 
   Specify architecture
 --boot*) 
   VM boot type (e.g. UEFI)
 --bridge) 
   VM network bridge
 --cdrom) 
   VM localds cdrom
 --cidr) 
   VM CIDR
 --config) 
   VM Config file to disply
 --cloud*) 
   VM cloud-init config
 --*codename) 
   VM cloud-init config
 --cpus) 
   Number of VM CPUs
 --cputype) 
   Type of CPU within VM
 --crypt) 
   VM password crypt
 --debug) 
   Run in debug mode
 --dest*) 
   Destination of file to copy into VM disk
 --desc*) 
   description of snapshot
 --disk) 
   VM disk file
 --dns) 
   VM DNS server
 --domain*) 
   VM domainname
 --dryrun) 
   Run in dryrun mode
 --exec) 
   Command to run in VM image
 --features) 
   VM features
 --filegroup) 
   Set group of a file within VM image
 --fileowner) 
   Set owner of a file within VM image
 --fileperms) 
   Set permissions of a file within VM image
 --force) 
   Force mode
 --fqdn) 
   VM FQDN
 --getimage) 
   Get Image
 --gateway|--router) 
   VM gateway address
 --graphics) 
   VM Graphics type
 --gecos) 
   GECOS field for user
 --groupid|--gid) 
   Group ID
 --group|--groupname) 
   Primary Group a user is member of in VM image
 --groups) 
   Additional groups a user is a member of in VM image
 --help|--usage|-h) 
   Print help
 --home*) 
   Home directory
 --hostdevice|--device) 
   VM host device pass-through
 --hostname) 
   VM hostname
 --imagedir) 
   Image directory
 --imagefile) 
   Image file
 --imageurl) 
   Image URL
 --ip*) 
   VM IP address
 --kernel*) 
   VM kernel
 --mask) 
   Enable masking of password and ssh keys
 --name|--vmname) 
   Name of VM
 --nettype) 
   Net type (e.g. bridge)
 --netbus|netdriver) 
   Net bus/driver (e.g. virtio)
 --netc*|--networkc*) 
   VM network config file
 --netdev|--nic) 
   VM network device (e.g. enp1s0)
 --option*) 
   Option(s) (e.g. verbose,dryrun)
 --osvariant) 
   Os variant
 --osvers|--release) 
   OS version of image
 --packages) 
   Packages to install in VM
 --password) 
   Password for user (e.g. root)
 --poolname) 
   Pool name
 --pooldir) 
   Pool directory
 --post*) 
   Post install script
 --power*) 
   VM power state
 --ram) 
   Amount of VM RAM
 --runcmd) 
   Run command during install
 --shell) 
   User shell in VM image
 --size) 
   Size of VM disk
 --shellcheck) 
   Run shellcheck on script
 --snap*) 
   Name of snapshot
 --source*|--input*) 
   Source file to copy into VM disk
 --sshkey) 
   SSH key
 --sshkeyfile) 
   SSH key file
 --strict) 
   Run in strict mode
 --sudoers) 
   Sudoers entry
 --devicetype|--type) 
   Device Type
 --userid|--uid) 
   User ID
 --user|--username) 
   Username
 --verbose) 
   Run in verbose mode
 --version|-V) 
   Print version
 --virtdir) 
   VM/libvirt base directory

```