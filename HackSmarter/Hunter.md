### Objective / Scope

You are an operator for the **Hack Smarter Red Team**, currently conducting a black-box assessment on a client's external login portal. As part of the initial reconnaissance phase, our OSINT analysts have compiled a list of potential usernames.

You need to identify which one is a valid username for the web application.

### Take Action

Scanning ports by using nmap

```sh
nmap -sC -sV -oA nmap_output 10.0.27.66
```

![](Screenshot%202026-12-09%20at%2022.09.00.png)

The question is "What is the valid username?", and the lab provided me a users.txt

![](Screenshot%202026-12-09%20at%2022.17.13.png)

I need to fuzzing the username that really exist

![](Screenshot%202026-12-09%20at%2022.19.37.png)

I dont know why its give me 2 users, but its okay LMAO

```sh
ffuf -w usernames.txt:FUZZ -u http://10.0.27.66/reset -X POST -H 'Content-Type: application/x-www-form-urlencoded' -d 'username=FUZZ' -ft '<500'
```

![](Screenshot%202026-12-09%20at%2022.24.44.png)