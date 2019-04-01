# Docker

## Ein erstes Image selbst bauen

* Arbeite als root
* Erstelle ein Verzeichnis: ``mkdir first-image``, ``cd first-image``
* Erstelle ein Dockerfile: ``vi Dockerfile`` mit einer einzigen Zeile

```
From debian:stretch
```
* Erzeuge das Image mit dem Befehl ``docker build -t meintest/helloworld .``