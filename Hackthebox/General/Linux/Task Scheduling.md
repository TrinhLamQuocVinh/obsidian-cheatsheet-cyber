## Systemd
#### Create a Timer

```sh
3kjS@htb[/htb]$ sudo mkdir /etc/systemd/system/mytimer.timer.d
3kjS@htb[/htb]$ sudo vim /etc/systemd/system/mytimer.timer
```
#### Mytimer.timer

```txt
[Unit]
Description=My Timer

[Timer]
OnBootSec=3min
OnUnitActiveSec=1hour

[Install]
WantedBy=timers.target
```
#### Create a Service

```sh
3kjS@htb[/htb]$ sudo vim /etc/systemd/system/mytimer.service
```

```txt
[Unit]
Description=My Service

[Service]
ExecStart=/full/path/to/my/script.sh

[Install]
WantedBy=multi-user.target
```
#### Reload Systemd

```sh
3kjS@htb[/htb]$ sudo systemctl daemon-reload
```
#### Start the Timer & Service

```sh
3kjS@htb[/htb]$ sudo systemctl start mytimer.timer
3kjS@htb[/htb]$ sudo systemctl enable mytimer.timer
```

|**Time Frame**|**Description**|
|---|---|
|Minutes (0-59)|This specifies in which minute the task should be executed.|
|Hours (0-23)|This specifies in which hour the task should be executed.|
|Days of month (1-31)|This specifies on which day of the month the task should be executed.|
|Months (1-12)|This specifies in which month the task should be executed.|
|Days of the week (0-7)|This specifies on which day of the week the task should be executed.|

```txt
# System Update
0 */6 * * * /path/to/update_software.sh

# Execute Scripts
0 0 1 * * /path/to/scripts/run_scripts.sh

# Cleanup DB
0 0 * * 0 /path/to/scripts/clean_database.sh

# Backups
0 0 * * 7 /path/to/scripts/backup.sh
```
