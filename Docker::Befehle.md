# Praktische Docker Befehle

* ``docker run image_name`` Erzeugt einen Container aus einem Image und startet diesen
* ``docker run -i image_name`` Interaktiver Modus (Container wird nicht beendet)
* ``docker image ls`` Listet die lokalen Images auf
* ``docker container ls -a`` Listet alle (auch gestoppte) Container auf den Host auf
* ``docker start container_name`` Startet einen gestoppten container
* ``docker exec -i -t container_name /bin/bash`` Öffnet eine Shell im laufenden Container mit Namen container_name

## Aufräumen

* ``docker container prune`` Löscht gestoppte Container
* ``docker image prune`` Löscht ungenutzte Images