## Pika Backup

```bash
# Update
cry0l1t3@hbt[/htb]$ sudo apt update -y 

# Install Pika Backup
cry0l1t3@hbt[/htb]$ sudo apt install flatpak -y
cry0l1t3@hbt[/htb]$ flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
cry0l1t3@hbt[/htb]$ flatpak install flathub org.gnome.World.PikaBackup

# Run Pika Backup
cry0l1t3@hbt[/htb]$ flatpak run org.gnome.World.PikaBackup
```

![](Backups%20and%20Recovery-20261006-112627.png)

![](Backups%20and%20Recovery-20261006-112630.png)

![](Backups%20and%20Recovery-20261006-112633.png)

![](Backups%20and%20Recovery-20261006-112637.png)

![](Backups%20and%20Recovery-20261006-112640.png)

![](Backups%20and%20Recovery-20261006-112643.png)

![](Backups%20and%20Recovery-20261006-112646.png)

![](Backups%20and%20Recovery-20261006-112649.png)
## Duplicati

[Duplicati](https://duplicati.com/download) is a cross-platform backup solution also with strong capabilities. It also supports AES-256 for encryption, with optional asymmetric encryption using GPG (RSA or similar for key exchange). Data is encrypted client-side and it supports strong password-based key derivation. A great advantage for many people is the number of remote destinations Duplicati supports:

```sh
cry0l1t3@hbt[/htb]$ cd ~/Downloads
cry0l1t3@hbt[/htb]$ sudo apt install ./duplicati-2.1.0.5_stable_2025-03-04-linux-x64-gui.deb
cry0l1t3@hbt[/htb]$ duplicati
```

Once installed, we can navigate to [http://localhost:8200](http://localhost:8200/) and will see a webpage similar to this:

![](Backups%20and%20Recovery-20261006-112707.png)

![](Backups%20and%20Recovery-20261006-112716.png)

```sh
cry0l1t3@hbt[/htb]$ ssh-keygen -t ed25519
```

![](Backups%20and%20Recovery-20261006-112727.png)

![](Backups%20and%20Recovery-20261006-112730.png)

![](Backups%20and%20Recovery-20261006-112733.png)
