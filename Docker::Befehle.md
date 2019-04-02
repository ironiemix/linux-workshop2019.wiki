# Praktische Docker Befehle

## Allgemeines

* ``docker run image_name`` Erzeugt einen Container aus einem Image und startet diesen
* ``docker run -i image_name`` Interaktiver Modus (Container wird nicht beendet)
* ``docker ps`` Zeigt die laufenden Container
* ``docker image ls`` Listet die lokalen Images auf
* ``docker container ls -a`` Listet alle (auch gestoppte) Container auf den Host auf
* ``docker start container_name`` Startet einen gestoppten container
* ``docker exec -i -t container_name /bin/bash`` Öffnet eine Shell im laufenden Container mit Namen container_name

## Infos zu Containern/Images

* ``docker inspect container_name`` Zeigt die Container Konfiguration an (json)
* ``docker inspect -f {{.Mounts }} container_name`` Zeigt die Volume Infos an
* ``docker history image_name`` Zeigt die Layers der Entstehung eines Images an 

## Aufräumen

* ``docker container prune`` Löscht gestoppte Container
* ``docker image prune`` Löscht ungenutzte Images