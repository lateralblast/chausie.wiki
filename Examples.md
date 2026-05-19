General Examples
================

Create a VM with minimal intervention (uses all defaults):

```
./chausie.sh --action createvm
```

Create a VM and set IP, Hostname, and OS Version:

```
./chausie.sh --action createvm --vmname test --ip [IP_ADDRESS] --hostname test --release 23.10
```

Create a VM with Cloud-init and set SSH Key:

```
./chausie.sh --action createvm --vmname test --ip [IP_ADDRESS] --hostname test --release 23.10 --sshkeyfile ~/.ssh/id_rsa.pub
```
