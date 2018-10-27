# Reverse shells
## Shells más estables e interactivas:
* Opción 1:

`python -c 'import pty; pty.spawn("/bin/bash")'`

`(Ctrl-Z)`

* Opción 2:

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