```sh
3kjS@htb[/htb]$ sudo apt install apache2 -y
```

```sh
3kjS@htb[/htb]$ sudo systemctl start apache2
```

![](Working%20with%20Web%20Services-20261008-111050.png)

```sh
3kjS@htb[/htb]$ curl -I http://localhost:8080
```
## CURL

```sh
3kjS@htb[/htb]$ curl http://localhost

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
  <!--
    Modified from the Debian original for Ubuntu
    Last updated: 2016-11-16
    See: https://launchpad.net/bugs/1288690
  -->
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
    <title>Apache2 Ubuntu Default Page: It works</title>
    <style type="text/css" media="screen">
...SNIP...
```
## Wget

```sh
3kjS@htb[/htb]$ wget http://localhost
```
## Python 3

```sh
3kjS@htb[/htb]$ python3 -m http.server

Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
```

