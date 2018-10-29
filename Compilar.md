**NOTA:** Para cambiar tipo de procesador (64 o 32) basta con cambiar/añadir el parámetro `-m64` o `-m32`

* Compilar exploit de windows en Linux:
```
i686-w64-mingw32-gcc exploit.c -lws2_32 -o exploit.exe
```

* Para linkear todas las libs: 
```
gcc -m32 -Wl,--hash-style=both exploit.c -o exploit
```

