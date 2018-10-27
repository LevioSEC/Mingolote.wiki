# Reverse shells
## Shells más estables e interactivas:
**En Reverse Shell (a veces basta con únicamente este primer paso)**

`python -c 'import pty; pty.spawn("/bin/bash")'`

`(Ctrl-Z)`

**En Kali**

`stty -a`

`stty raw -echo`

`fg`

**En reverse shell**

`reset`

`export SHELL=bash`

`export TERM=xterm-256color`

`stty rows <num> columns <cols>`

`alias ll='ls -lAh --color=auto'`