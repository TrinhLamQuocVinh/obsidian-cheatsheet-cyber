#### Script.sh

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

In summary, this code section works with the following components:

- `#!/bin/bash` - Shebang.
- `if-else-fi` - Conditional execution.
- `echo` - Prints specific output.
- `$#` / `$0` / `$1` - Special variables.
- `domain` - Variables.
## Shebang

```python
#!/usr/bin/env python
```

```perl
#!/usr/bin/env perl
```
## If-Else-Fi
#### Pseudo-Code

```sh
if [ the number of given arguments equals 0 ]
then
    Print: "You need to specify the target domain."
    Print: "<empty line>"
    Print: "Usage:"
    Print: "   <name of the script> <domain>"
    Exit the script with an error
else
    The "domain" variable serves as the alias for the given argument 
finish the if-condition
```
#### If-Only.sh

```sh
#!/bin/bash

value=$1

if [ $value -gt "10" ]
then
        echo "Given argument is greater than 10."
fi
```

#### If-Only.sh - Execution

```sh
3kjS@htb[/htb]$ bash if-only.sh 5
```

```sh
3kjS@htb[/htb]$ bash if-only.sh 12

Given argument is greater than 10.
```
#### If-Elif-Else.sh

```sh
#!/bin/bash

value=$1

if [ $value -gt "10" ]
then
    echo "Given argument is greater than 10."
elif [ $value -lt "10" ]
then
    echo "Given argument is less than 10."
else
    echo "Given argument is not a number."
fi
```
#### If-Elif-Else.sh - Execution

```sh
3kjS@htb[/htb]$ bash if-elif-else.sh 5

Given argument is less than 10.
```

```sh
3kjS@htb[/htb]$ bash if-elif-else.sh 12

Given argument is greater than 10.
```

```sh
3kjS@htb[/htb]$ bash if-elif-else.sh HTB

if-elif-else.sh: line 5: [: HTB: integer expression expected
if-elif-else.sh: line 8: [: HTB: integer expression expected
Given argument is not a number.
```
#### Several Conditions - Script.sh

```sh
#!/bin/bash

# Check for given argument
if [ $# -eq 0 ]
then
    echo -e "You need to specify the target domain.\n"
    echo -e "Usage:"
    echo -e "\t$0 <domain>"
    exit 1
elif [ $# -eq 1 ]
then
    domain=$1
else
    echo -e "Too many arguments given."
    exit 1
fi

<SNIP>
```
