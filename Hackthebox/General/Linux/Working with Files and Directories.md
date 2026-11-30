## Create, Move, and Copy
#### Syntax - touch

```sh
3kjS@htb[/htb]$ touch <name>
```
#### Syntax - mkdir

```sh
3kjS@htb[/htb]$ mkdir <name>
```
#### Create an Empty File

```sh
3kjS@htb[/htb]$ touch info.txt
```
#### Create a Directory

```sh
3kjS@htb[/htb]$ mkdir Storage
```

```sh
3kjS@htb[/htb]$ mkdir -p Storage/local/user/documents
```

We can look at the whole structure after creating the parent directories with the tool `tree`.

```sh
3kjS@htb[/htb]$ tree .

.
├── info.txt
└── Storage
    └── local
        └── user
            └── documents

4 directories, 1 file
```
#### Create userinfo.txt

```sh
3kjS@htb[/htb]$ touch ./Storage/local/user/userinfo.txt
```

```sh
3kjS@htb[/htb]$ tree .

.
├── info.txt
└── Storage
    └── local
        └── user
            ├── documents
            └── userinfo.txt

4 directories, 2 files
```
#### Syntax - mv

```sh
3kjS@htb[/htb]$ mv <file/directory> <renamed file/directory>
```
#### Rename File

```sh
3kjS@htb[/htb]$ mv info.txt information.txt
```
#### Create readme.txt

```sh
3kjS@htb[/htb]$ touch readme.txt
```
#### Move Files to Specific Directory

```sh
3kjS@htb[/htb]$ mv information.txt readme.txt Storage/
```

```sh
3kjS@htb[/htb]$ tree .

.
└── Storage
    ├── information.txt
    ├── local
    │   └── user
    │       ├── documents
    │       └── userinfo.txt
    └── readme.txt

4 directories, 3 files
```
#### Copy readme.txt

```sh
3kjS@htb[/htb]$ cp Storage/readme.txt Storage/local/
```

```sh
3kjS@htb[/htb]$ tree .

.
└── Storage
    ├── information.txt
    ├── local
    │   ├── readme.txt
    │   └── user
    │       ├── documents
    │       └── userinfo.txt
    └── readme.txt

4 directories, 4 files
```