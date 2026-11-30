#### STDIN and STDOUT

![](File%20Descriptors%20and%20Redirections-20261008-092719.png)
#### STDOUT and STDERR

```sh
3kjS@htb[/htb]$ find /etc/ -name shadow
```

![](File%20Descriptors%20and%20Redirections-20261008-092732.png)

```sh
3kjS@htb[/htb]$ find /etc/ -name shadow 2>/dev/null
```
#### Redirect STDOUT to a File

```sh
3kjS@htb[/htb]$ find /etc/ -name shadow 2>/dev/null > results.txt
```
#### Redirect STDOUT to a File

```sh
3kjS@htb[/htb]$ find /etc/ -name shadow 2>/dev/null > results.txt
```

![Terminal window with user 'htb-student@nixfund' executing 'find /etc/ -name shadow 2>/dev/null > results.txt' and 'cat results.txt'. Output shows '/etc/shadow'.](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/18/find3.png)
#### Redirect STDOUT and STDERR to Separate Files

```sh
3kjS@htb[/htb]$ find /etc/ -name shadow 2> stderr.txt 1> stdout.txt
```

![](Screenshot%202026-10-08%20at%2009.30.03.png)
#### Redirect STDIN

```sh
3kjS@htb[/htb]$ cat < stdout.txt
```

![](Screenshot%202026-10-08%20at%2009.30.21.png)
#### Redirect STDOUT and Append to a File

```sh
3kjS@htb[/htb]$ find /etc/ -name passwd >> stdout.txt 2>/dev/null
```

![](Screenshot%202026-10-08%20at%2009.30.44.png)
#### Redirect STDIN Stream to a File

```sh
3kjS@htb[/htb]$ cat << EOF > stream.txt
```

![](Screenshot%202026-10-08%20at%2009.31.50.png)
#### Pipes

```sh
3kjS@htb[/htb]$ find /etc/ -name *.conf 2>/dev/null | grep systemd
```

![](Screenshot%202026-10-08%20at%2009.32.32.png)

```sh
3kjS@htb[/htb]$ find /etc/ -name *.conf 2>/dev/null | grep systemd | wc -l
```

![](Screenshot%202026-10-08%20at%2009.32.47.png)