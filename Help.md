Detailed Help
=============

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
 --disk) 
   VM disk file
 --dns) 
   VM DNS server
 --domain*) 
   VM domainname
 --dryrun) 
   Run in dryrun mode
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
 --hostdevice) 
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
 --shell) 
   User shell in VM image
 --size) 
   Size of VM disk
 --shellcheck) 
   Run shellcheck on script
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

Options help:

```
./chausie.sh --help options

Options:
-------
 debug) 
   Enable debug mode
 dryrun) 
   Enable dryrun mode (don't execute commands)
 dhcp) 
   Use DHCP
 force) 
   Force action
 nohwe*) 
   Disable HWE kernel
 hwe*) 
   Enable HWE kernel
 noautoconsole) 
   Disable autoconsole
 autoconsole) 
   Enable autoconsole
 noautostart) 
   Disable autostart
 autostart) 
   Enable autostart
 nolocalds) 
   Don't use cloud-localds
 localds) 
   Use cloud-localds
 nolock*) 
   Lock password
 lock*) 
   Lock password
 nobacking) 
   Don't use backing (creates a full copy of image)
 options|help) 
   Print options help
 nomask) 
   Disable masking of password and ssh keys
 mask) 
   Enable masking of password and ssh keys
 nopassthrough) 
   Enable passthrough
 passthrough) 
   Enable passthrough
 noreboot) 
   Disable reboot
 reboot) 
   Enable reboot
 strict) 
   Enable strict mode
 verbose) 
   Enable verbose mode
 version) 
   Print version
```

Actions help:

```
./chausie.sh --help actions

Actions:
-------
 action|help) 
   Print actions help
 *config) 
   Check config
 connect|console) 
   Connect to VM console
 copy|upload) 
   Copy file into VM image
 createpool) 
   Create pool
 createvm) 
   Create VM
 *network*) 
   Configure network
 customize|post*) 
   Do postinstall config
 deletepool) 
   Delete pool
 deletevm) 
   Delete VM
 getimage) 
   Get image
 *group*) 
   Add group to to VM image
 *inject*) 
   Inject SSH key into VM image
 install*) 
   Install packages in VM image
 listvm*) 
   List VMs
 listpool*) 
   List pools
 listnet*) 
   List nets
 *password*) 
   Set password for user in VM image
 run*) 
   Run command in VM image
 ssh) 
   SSH to VM
 shellcheck) 
   Check script with shellcheck
 shutdown*|stop*) 
   Stop VM
 start*|boot*) 
   Start VM
 sudo*) 
   Add sudoers entry to VM image
 *user*) 
   Add user to VM
 version) 
   Print version
```
