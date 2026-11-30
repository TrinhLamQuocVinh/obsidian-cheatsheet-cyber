# [Arguments, Variables, and Arrays](Arguments,%20Variables,%20and%20Arrays.md)
### Submit the echo statement that would print "www2.inlanefreight.com" when running the last "Arrays.sh" script.

```sh
#!/bin/bash

domains=("www.inlanefreight.com ftp.inlanefreight.com vpn.inlanefreight.com" www2.inlanefreight.com)
echo ${domains[0]}
```

Answer:

```sh
echo ${domains[1]}
```