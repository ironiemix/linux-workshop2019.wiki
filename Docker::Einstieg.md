# Docker

## Ein erstes Image selbst bauen

* Arbeite als root
* Erstelle ein Verzeichnis: ``mkdir first-image``, ``cd first-image``
* Erstelle ein Dockerfile: ``vi Dockerfile`` mit einer einzigen Zeile

```
From debian:stretch
Run apt-get -y update
Run apt-get -y dist-upgrade
Run apt-get install fortune cowsay
```
* Erzeuge das Image mit dem Befehl ``docker build -t meintest/helloworld .``

Mit dem Befehl ``docker image ls`` kann man sich versichern, dass das Image auf dem lokalten Host vorhanden ist.

Mit dem Befehl ``docker history image_name`` kann man sich die Dateisystemlayer des Images anzeigen lassen. Schau dir an, wie dein Image enstanden ist.

## Container erzeugen

Der Befehl ``docker run meintest/helloworld echo "Hallo Welt"`` erzeugt einen Container, führt den übergebenen Befehl aus und zerstört den Container wieder. Das ursprüngliche Image und ein Abbild des Containers bleibt dabei erhalten.

* Lasse dir die Images auf deinem System anzeigen: ``docker image ls``
* Lasse dir alle (auch die gestoppten) Container auf deinem System anzeigen: ``docker container ls -a`` 

## Container Lebenszyklus

Der gestoppte Container hat automatisch einen Namen bekommen, z.B. crazy_goldfish. 

* Starte den gestoppten Container wieder mit ``docker start crazy_goldfish``
* Öffne eine Shell in den Container hinein: ``docker exec -i -t crazy_goldfish /bin/bash``
* Führe im Container den Befehl ``/usr/games/fortune | /usr/games/cowsay`` aus
* Verlasse die Shell mit ``exit`` und halte den Container an ``docker stop crazy_doldfish`` 
* Starte den Container wieder, öffne eine Shell in den Container und verifiziere, dass er die Daten "behalten" hat, indem du mit der Pfeitaste nach oben überprüfst, dass die bash-History noch vorhanden ist.
* Verlasse die Shell, stoppe den Container und lösche ihn mit `` docker container rm crazy_goldfish``.
* Erzeuge aus deinem Image einen neuen Container (Achtung, neuer Name!), öffne eine Shell in den Container und verifiziere, dass dieser neue Container nichts von den im letzten Container ausgeführten Befehlen weiß.

## Cowsay

Erweitere dein Image wie in den [[Docker Folien dargestellt|https://github.com/ironiemix/linux-workshop2019/blob/master/docker/linux_workshop_docker.pdf]] um die Funktionalität eines Entrypoint Skripts zum vollwertigen "cowsay" Programm.

## Videos

Zu diesem Thema und noch etwas mehr gibt es hier ein paar Videos:

* [[Videos verlinkt mit den behandelten Befehlen im linuxmuster-Wiki|http://www.linuxmuster.net/wiki/anwenderwiki:webapps:docker:grundlagen:start]]
* [[Vimeo Channel: "Docker zum Kennenlernen"|https://vimeo.com/channels/1331836