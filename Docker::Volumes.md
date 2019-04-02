# Daten merken: Volumes

Erzeuge einen Container mit Webserver.

```
docker run -it --name volumetest -v /data debian:stretch /bin/bash
```
Mit diesem Befehl landest du nach dem Containerstart direkt auf der Kommandozeile des Containers. Wechsle im Container ins Verzeichnis ``/data``.

Lege eine Datei an: ``echo "Hallo" >> testdatei.txt``

Öffne auf den Docker Host eine zweite Kommandozeile und finde heraus, wo der Speicherplatz des Volumes ist: ``docker inspect -f {{.Mounts}} volumetest``

Wechsle auf dem Docker Host in das gefundene Verzeichnis und schau dir den Verzeichnisinhalt an. Du soltest die Datei sehen, die du zuvor im Container erzeugt hast. Lege vom Host aus auch eine Datei an und überprüfe, dass du diese im Container ebenfalls siehst.

Verlasse den Container mit ``exit`` und halte ihn an: ``docker stop volumetest``. Lösche den Container ``docker container rm volumetest``.

Erzeuge den Container neu.





