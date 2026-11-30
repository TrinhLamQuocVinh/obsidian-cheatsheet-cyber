## Wave Terminal

![](The%20Multiplexer-20261006-134106.png)
## Ghostty

```sh
cry0l1t3@ubuntu:~$ snap install ghostty --classic

ghostty v1.1.3 from Ken VanDine✪ installed
```

![](The%20Multiplexer-20261006-134120.png)

![](The%20Multiplexer-20261006-134123.png)

![](The%20Multiplexer-20261006-134126.png)

```sh
cry0l1t3@ubuntu:~$ cd .config/ghostty
cry0l1t3@ubuntu:~/.config/ghostty$ mkdir themes
cry0l1t3@ubuntu:~/.config/ghostty$ vim HackTheBox
```

```sh
palette = 0=#41444d
palette = 1=#fc2f52
palette = 2=#25a45c
palette = 3=#ff936a
palette = 4=#3476ff
palette = 5=#7a82da
palette = 6=#4483aa
palette = 7=#cdd4e0
palette = 8=#8f9aae
palette = 9=#ff6480
palette = 10=#3fc56b
palette = 11=#f9c859
palette = 12=#10b1fe
palette = 13=#ff78f8
palette = 14=#5fb9bc
palette = 15=#ffffff
background = #282c34
foreground = #b9c0cb
cursor-color = #ffcc00
cursor-text = #282c34
selection-background = #b9c0ca
selection-foreground = #272b33
```

```sh
cry0l1t3@ubuntu:~/.config/ghostty/themes$ ghostty +list-themes
```

![](The%20Multiplexer-20261006-134157.png)
## Tmux

```sh
cry0l1t3@ubuntu:~$ sudo apt install tmux -y
cry0l1t3@ubuntu:~$ tmux
```

![](The%20Multiplexer-20261006-134218.png)

```sh
# Config Management
unbind r
bind r source-file ~/.tmux.conf \; display "Config reloaded."

# Control
set -g prefix C-space
set -g mouse on

# History
set-option -g history-limit 50000

# Numbering
set -g base-index 1
setw -g pane-base-index 1

# Panes
bind x split-window -v
bind y split-window -h

bind-key h select-pane -L
bind-key j select-pane -D
bind-key k select-pane -U
bind-key l select-pane -R
```

```sh
cry0l1t3@ubuntu:~$ tmux source .tmux.conf
```

```sh
cry0l1t3@ubuntu:~$ git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
cry0l1t3@ubuntu:~$ vim .tmux.conf
```

Once we've saved the changes, we need to press the prefix key (`CTROL + Space`) and tell Tmux to install the plugins by pressing `SHIFT + i`.

```sh
CTRL + Space
SHIFT + i
```

After the installation Tmux will ask you to press `ESCAPE` to continue with your session.

```sh
Already installed "tpm"
Installing "tmux-sensible"
  "tmux-sensible" download success
  
TMUX environment reloaded.

Done, press ESCAPE to continue.  
```
## Tmux Themes

```sh
'wfxr/tmux-power'
'jimeh/tmux-themepack'
'dracula/tmux'
'arcticicestudio/nord-tmux'
'catppuccin/tmux'
```
#### Wave Terminal

![](The%20Multiplexer-20261006-134357.png)
#### Ghostty

![](The%20Multiplexer-20261006-134403.png)