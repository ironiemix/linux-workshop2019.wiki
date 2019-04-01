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

## Container erzeugen

Der Befehl ``docker run meintest/helloworld echo "Hallo Welt"`` erzeugt einen Container, führt den übergebenen Befehl aus und zerstört den Container wieder. Das ursprüngliche Image und ein Abbild des Containers bleibt dabei erhalten.


* Lasse dir die Images auf deinem System anzeigen: ``docker image ls``
* Lasse dir alle (auch die gestoppten) Container auf deinem System anzeigen: ``docker container ls -a`` 