## Arguments

```sh
3kjS@htb[/htb]$ ./script.sh ARG1 ARG2 ARG3 ... ARG9
       ASSIGNMENTS:       $0      $1   $2   $3 ...   $9
```
#### CIDR.sh

```sh
#!/bin/bash

# Check for given argument
if [ $# -eq 0 ]
then
    echo -e "You need to specify the target domain.\n"
    echo -e "Usage:"
    echo -e "\t$0 <domain>"
    exit 1
else
    domain=$1
fi

<SNIP>
```
#### CIDR.sh - Set Execution Privileges

```sh
3kjS@htb[/htb]$ chmod +x cidr.sh
```
#### CIDR.sh - Execution without Arguments

```sh
3kjS@htb[/htb]$ ./cidr.sh

You need to specify the target domain.

Usage:
    cidr.sh <domain>
```
#### CIDR.sh - Execution without Execution Permissions

```sh
3kjS@htb[/htb]$ bash cidr.sh

You need to specify the target domain.

Usage:
    cidr.sh <domain>
```
## Special Variables

|**Special Variable**|**Description**|
|---|---|
|`$#`|This variable holds the number of arguments passed to the script.|
|`$@`|This variable can be used to retrieve the list of command-line arguments.|
|`$n`|Each command-line argument can be selectively retrieved using its position. For example, the first argument is found at `$1`.|
|`$$`|The process ID of the currently executing process.|
|`$?`|The exit status of the script. This variable is useful to determine a command's success. The value 0 represents successful execution, while 1 is a result of a failure.|

|**Special Variable**|**Description**|
|---|---|
|`$#`|In this case, we need just one variable that needs to be assigned to the `domain` variable. This variable is used to specify the target we want to work with. If we provide just an FQDN as the argument, the `$#` variable will have a value of `1`.|
|`$0`|This special variable is assigned the name of the executed script, which is then shown in the "`Usage:`" example.|
|`$1`|Separated by a space, the first argument is assigned to that special variable.|
## Variables

```sh
<SNIP>
else
    domain=$1
fi
<SNIP>
```
#### Declaring a Variable - Error

```sh
3kjS@htb[/htb]$ variable = "this will result with an error."

command not found: variable
```
#### Declaring a Variable - Without an Error

```sh
3kjS@htb[/htb]$ variable="Declared without an error."
3kjS@htb[/htb]$ echo $variable

Declared without an error.
```
## Arrays
#### Arrays.sh

```sh
#!/bin/bash

domains=(www.inlanefreight.com ftp.inlanefreight.com vpn.inlanefreight.com www2.inlanefreight.com)

echo ${domains[0]}
```

```sh
3kjS@htb[/htb]$ ./Arrays.sh

www.inlanefreight.com
```
#### Arrays.sh

```sh
#!/bin/bash

domains=("www.inlanefreight.com ftp.inlanefreight.com vpn.inlanefreight.com" www2.inlanefreight.com)
echo ${domains[0]}
```

```sh
3kjS@htb[/htb]$ ./Arrays.sh

www.inlanefreight.com ftp.inlanefreight.com vpn.inlanefreight.com
```
