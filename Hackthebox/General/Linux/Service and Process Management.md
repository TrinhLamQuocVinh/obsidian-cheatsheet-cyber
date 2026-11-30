## Systemctl

```sh
3kjS@htb[/htb]$ systemctl start ssh
```

After we have started the service, we can now check if it runs without errors.

```sh
3kjS@htb[/htb]$ systemctl status ssh
```

To add OpenSSH to the SysV script to tell the system to run this service after startup, we can link it with the following command:

```sh
3kjS@htb[/htb]$ systemctl enable ssh

Synchronizing state of ssh.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable ssh
```

Once we reboot the system, the OpenSSH server will automatically run. We can check this with a tool called `ps`.

```sh
3kjS@htb[/htb]$ ps -aux | grep ssh
```

We can also use `systemctl` to list all services.

```sh
3kjS@htb[/htb]$ systemctl list-units --type=service
```

It is quite possible that the services do not start due to an error. To see the problem, we can use the tool `journalctl` to view the logs.

```sh
3kjS@htb[/htb]$ journalctl -u ssh.service --no-pager
```
## Kill a Process

```sh
3kjS@htb[/htb]$ kill -l
```
![](Screenshot%202026-10-08%20at%2010.28.06.png)

|**Signal**|**Description**|
|---|---|
|`1`|`SIGHUP` - This is sent to a process when the terminal that controls it is closed.|
|`2`|`SIGINT` - Sent when a user presses `[Ctrl] + C` in the controlling terminal to interrupt a process.|
|`3`|`SIGQUIT` - Sent when a user presses `[Ctrl] + D` to quit.|
|`9`|`SIGKILL` - Immediately kill a process with no clean-up operations.|
|`15`|`SIGTERM` - Program termination.|
|`19`|`SIGSTOP` - Stop the program. It cannot be handled anymore.|
|`20`|`SIGTSTP` - Sent when a user presses `[Ctrl] + Z` to request for a service to suspend. The user can handle it afterward.|
For example, if a program were to freeze, we could force to kill it with the following command:

```sh
3kjS@htb[/htb]$ kill 9 <PID> 
```
## Background a Process

```sh
3kjS@htb[/htb]$ ping -c 10 www.hackthebox.eu

PING www.hackthebox.eu (104.20.55.68) 56(84) bytes of data.
[Ctrl + Z]
[1]+  Stopped                 ping -c 10 www.hackthebox.eu

3kjS@htb[/htb]$ vim tmpfile
[Ctrl + Z]
[2]+  Stopped                 vim tmpfile
```

```sh
3kjS@htb[/htb]$ jobs

[1]+  Stopped                 ping -c 10 www.hackthebox.eu
[2]+  Stopped                 vim tmpfile
```

```sh
3kjS@htb[/htb]$ bg

[1]+ ping -c 10 www.hackthebox.eu &

3kjS@htb[/htb]$ 
--- www.hackthebox.eu ping statistics ---
10 packets transmitted, 0 received, 100% packet loss, time 113482ms

[ENTER]
[1]+  Exit 1                  ping -c 10 www.hackthebox.eu
```

```sh
3kjS@htb[/htb]$ ping -c 10 www.hackthebox.eu &

[1] 10825
PING www.hackthebox.eu (172.67.1.1) 56(84) bytes of data.
```

```sh
3kjS@htb[/htb]$ 

--- www.hackthebox.eu ping statistics ---
10 packets transmitted, 0 received, 100% packet loss, time 9210ms

[ENTER]
[1]+  Exit 1                  ping -c 10 www.hackthebox.eu
```
## Foreground a Process

```sh
3kjS@htb[/htb]$ jobs

[1]+  Running                 ping -c 10 www.hackthebox.eu &
```

```sh
3kjS@htb[/htb]$ fg 1 
ping -c 10 www.hackthebox.eu 

--- www.hackthebox.eu ping statistics --- 
10 packets transmitted, 0 received, 100% packet loss, time 9206ms
```
## Execute Multiple Commands

There are three possibilities to run several commands, one after the other. These are separated by:

- Semicolon (`;`)
- Double `ampersand` characters (`&&`)
- Pipes (`|`)

```sh
3kjS@htb[/htb]$ echo '1'; echo '2'; echo '3'

1
2
3
```

```sh
3kjS@htb[/htb]$ echo '1'; ls MISSING_FILE; echo '3'

1
ls: cannot access 'MISSING_FILE': No such file or directory
3
```

```sh
3kjS@htb[/htb]$ echo '1' && ls MISSING_FILE && echo '3'

1
ls: cannot access 'MISSING_FILE': No such file or directory
```
