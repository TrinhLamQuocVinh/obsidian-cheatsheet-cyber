![](VPS%20Setup-20261006-112855.png)

![](VPS%20Setup-20261006-112858.png)

![](VPS%20Setup-20261006-112901.png)
#### Generate SSH Keys

```sh
┌─[cry0l1t3@parrot]─[~] 
└──╼ $ ssh-keygen -t ed25519 -f vps-ssh
```
#### SSH Keys

```sh
┌─[cry0l1t3@parrot]─[~]
└──╼ $ ls -l vps*-rw------- 1 cry0l1t3 cry0l1t3 3434 Mar 30 12:23 vps-ssh
-rw-r--r-- 1 cry0l1t3 cry0l1t3  741 Mar 30 12:23 vps-ssh.pub

┌─[cry0l1t3@parrot]─[~]
└──╼ $ cat vps-ssh.pub
```

![](VPS%20Setup-20261006-112928.png)
#### SSH Using Password

```sh
cry0l1t3@htb[/htb]$ ssh root@<vps-ip-address>

root@VPS's password:

[root@VPS ~]#
```
#### Adding a New Sudo User

```sh
[root@VPS ~]# adduser cry0l1t3
[root@VPS ~]# usermod -aG sudo cry0l1t3
[root@VPS ~]# su - cry0l1t3
Password: ********

[cry0l1t3@VPS ~]$
```
#### Adding Public SSH Key to VPS

```sh
[cry0l1t3@VPS ~]$ mkdir ~/.ssh
[cry0l1t3@VPS ~]$ echo '<vps-ssh.pub>' > ~/.ssh/authorized_keys
[cry0l1t3@VPS ~]$ chmod 600 ~/.ssh/authorized_keys
```
#### Using SSH Keys

```sh
Cry0l1t3@htb[/htb]$ ssh cry0l1t3@<vps-ip-address> -i vps-ssh

[cry0l1t3@VPS ~]$
```
