# Daten merken: Volumes

## Ein kleiner Volumezyklus

Erzeuge einen Container mit Webserver.

```
docker run -it --name volumetest -v /data debian:stretch /bin/bash
```
Mit diesem Befehl landest du nach dem Containerstart direkt auf der Kommandozeile des Containers. Wechsle im Container ins Verzeichnis ``/data``.

* Lege im Container eine Datei an: ``echo "Hallo" >> testdatei.txt``
* Öffne auf den Docker Host eine zweite Kommandozeile und finde heraus, wo der Speicherplatz des Volumes ist: ``docker inspect -f {{.Mounts}} volumetest``
* Wechsle auf dem Docker Host in das gefundene Verzeichnis und schau dir den Verzeichnisinhalt an. Du soltest die Datei sehen, die du zuvor im Container erzeugt hast. Lege vom Host aus auch eine Datei an und überprüfe, dass du diese im Container ebenfalls siehst.
* Verlasse den Container mit ``exit`` und halte ihn an: ``docker stop volumetest``. 
* Starte den Container erneut (``docker start volumetest``), verbinde dich in den COntainer hinein (``docker exec -it volumetest /bin/bash``)  und überprüfe den Inhalt von ``/data``. 
* Verlasse den Container wieder und stoppe ihn.
* Lösche den Container ``docker container rm volumetest``.
* Erzeuge einen neuen Container mit dem Befehl von ganz oben neu, überprüfe den Inhalt von ``/data``.
* Lasse dir das Volumeverzeichnis des neuen "volumetest" container anzeigen und mache dir klar, was da geschehen ist. 
* Überprüfe den Inhalt des ersten Volumeverzeichnisses auf den Docker Host. Die Daten sollten noch da sein.  

#### Hinweise: 

* Wenn man einen Container mit dem Befehl ``docker container rm -v container_name`` löscht, werden seine automatisch erstellten Volumes ebenfalls entfernt.
* Mit dem Befehl ``docker volumes ls?? kann man sich alle Volumes anzeigen lassen
* ``docker volume rm ID`` löscht das Volume mit der angegebenen ID 

## Vorteile eines Datencontainers

Lösche alle Volumes in deinem Docker Host. Halte alle laufenden Container an, Lösche alle gestoppten Container.

* Erzeuge einen Datencontainer: ``docker run  --name mydata -v /data debian:stretch``
* der Container läuft anschließend nicht, weil er kein passendes Entrypoint Skript hat, das im eine Aufgabe gibt. 
  * Überprüfe dass der Container nicht läuft
  * Überprüfe, dass der Container existiert ("rumliegt")
  * Überprüfe, welche Volumes es nun in deinem System gibt
* Erzeuge einen weiteren Container mit ``docker run -it --name volumetest --volumes-from mydata debian:stretch /bin/bash``. Dieser erbt nun die Volumes vom Container "mydata".
  * Überprüfe in einer zweiten Shell auf deinem Dockerthost, welche Volumes es jetzt gibt, wo der neue Container läuft. 
  * Lege im Container in ``/data`` eine Datei an und verifiziere, dass Sie im Volume-Verzeichnis des Hosts auftaucht.
* Stoppe den Container ``volumetest``. Lösche den Container und lege einen neuen Container an ``docker run -it --name volumetest --volumes-from mydata debian:stretch /bin/bash``, der wieder die Volumes von ``mydata`` erbt. Mache dir klare, dass du mit Hilfe des Datencontainers Daten persistent -- auch über Updates und Neustarts von Containern -- vorhalten kannst, solange du den Datencontainer nicht löschst.

