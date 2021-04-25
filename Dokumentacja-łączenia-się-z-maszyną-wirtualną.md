# SZYBKI OPIS KATALOGÓW NA MASZYNIE

`_/home/ubuntu/zip-app`     -> root

`_~/zip-app/frontend`        -> root fronta

_~/zip-app/frontend/nginx_   -> konfiguracja nginxa

_~/zip-app/backend_          -> root backendu

_~/zip-app/neo4j_            -> backup danych z neo, lepiej nie usuwać ale mam też lokalnie, całość aktualizuje
                              się automatycznie, bo jest ustawiony wolumen 
                              (będę kopiował do siebie co pare dni, Ty też sobie skopiuj to Ci pokażę,
                              jak tego z dockerem używać jak sie złapiemy, pewnie masz też jakąś opcję na
                              import tego u siebie)


## Operacje na maszynie

1. Łączenie z maszyną

`ssh -i /path/to/zip-app.pem ubuntu@13.59.237.105`

2. Kopiowanie plików na maszynę

`scp -i /path/to/zip-app.pem -r path ubuntu@13.59.237.105:/remote/path`

3. Kopiowanie plików z maszyny

`scp -i /path/to/zip-app.pem -r ubuntu@13.59.237.105:/remote/path path`

> ^^^ flaga -r jets potrzebna do rekurencyjnego kopiowania katalogów,
> 	nie jest wymagana przy plikach, ale też nie szkodzi






### DEPLOY FRONTA MINI TUTORIAL

Na maszynie:

`cd zip-app/frontend/`

`rm -rf dist`

Lokalnie:

`cd zip-app/frontend/`

`yarn install`

`yarn build`

`scp -i /path/to/zip-app.pem -r dist ubuntu@13.59.237.105:/home/ubuntu/zip-app/frontend`

Znów na maszynie z katalogu /home/ubuntu/zip-app:

`docker-compose down`

> ...chwilka

`docker-compose up --build -d`

> ...chwilka

> Żeby sprawdzić czy wszystko sie zbudowało:
`docker-compose logs -f`

> ^c żeby z tego wyjść

### DEPLOY BACKENDU MINI TUTORIAL

Na maszynie:
`rm -rf zip-app/backend/`

Lokalnie:
`scp -i /path/to/zip-app.pem -r backend ubuntu@13.59.237.105:/home/ubuntu/zip-app/backend`

> ^^^ pamiętaj żeby zawsze wyjebać cały syf typu node_modules/ i zostawić 
>     tylko source code potrzebny do yarn install, dopóki nie ogarnę skrypty nie ma 
>     opcji na coś w stylu .sshignore :(

Znów na maszynie w katalogu _/home/ubuntu/zip-app_:
`docker-compose down`

> ...chwilka

`docker-compose up --build -d`

> ..chwilka

`docker-compose logs -f `

> ^C żeby z tego wyjść

**I śmiga**


***


### KILKA PRZYDATNYCH KOMEND:

`docker ps -a`                    -> wyświetla wszystkie uruchomione kontenery (docker-compose down domyślnie
                                   je usuwa, gdybyś się zajebał i zastopował composa np ^C to pojawią się
                                   zatrzymane)

`docker system prune -a`          -> usuwa cały cache, wiszące kontenery, generalnie sprzątanie, czasem
                                   warto jebnąć tak o dla sportu

`docker stop <id>`                -> stopuje konkretny kontener (id sprawdzasz za pomocą docker ps)

`docker remove <id>`              -> usuwa kontener

`docker exec -it <id> /bin/bash`  -> uruchamia basha w kontenerze, szczególnie przydatne w przypadku neo4j,
                                   kontenery fronta i backendu są lekkie i nie mają basha, więc zamiast /bin/bash
                                   dajesz /bin/sh, żeby wyjść z kontenera używasz komendy exit

`docker cp <id>:/file/in/container/path /local/path` -> kopiuje plik/katalog z kontenera na zewnątrz 

## MINI TUTORIAL JAK WEJŚĆ DO NEO4J

Na maszynie:
`docker ps -a`
`docker exec -it neo4j_id /bin/bash`
cypher-shell (uruchamia powłokę neo4j)
> ...tera pewnie spyta o login i hasło, możesz podejrzeć w pliku /home/ubuntu/zip-app/docker-compose.yml
> i tutaj sobie świrujesz, natomiast **każde query musisz zakończyć ';'**

Wyjście:
`exit`
z kontenera ponownie `exit` 

Created by: [@oopjot](https://github.com/oopjot)