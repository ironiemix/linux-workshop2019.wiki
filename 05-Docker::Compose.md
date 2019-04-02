# Apps mit docker-compose

Eine einfache, handkonfigurierte MRBS App für linuxmuster.net 6.2. Diese App ist funktional, wenn ein linuxmuster 6.2 Server erreichbar ist. Ohne Server kann man in der Datei ``raumbuchung.inc.php`` irgendetwas eintragen, MRBS sollte dann erreichbar sein, lediglich ein Login ist nicht möglich.

Zum knobeln kann man versuchen, die Parameter entsprechend anzupassen, dass auch gegen den lmn7 Server eine Anmeldung möglich ist. Dann muss man allerdings die MRBS Doku konsultieren und auch die Anmeldemethode ändern.

* Erstelle ein Verzeichnis ``/srv/docker/mrbs``
* Lade die Dateien [[aus diesem Verzeichnis|https://github.com/ironiemix/linux-workshop2019/tree/master/docker/examples/docker-compose/mrbs-example]] dorthin herunter.
  * ``wget https://raw.githubusercontent.com/ironiemix/linux-workshop2019/master/docker/examples/docker-compose/mrbs-example/docker-compose.yml``
  * ``wget https://raw.githubusercontent.com/ironiemix/linux-workshop2019/master/docker/examples/docker-compose/mrbs-example/raumbuchung.inc.php``
* Editiere alle Stellen in der Datei ``raumbuchung.inc.php`` die mit einem "FIXME" versehen sind.
* Starte die App mit dem Befehl ``docker-compose up -d``.
* Öffne von Desktop aus im Browser die Adresse http://dockerhost:8080. Du solltest das MRBS sehen.
* Stoppe die App mit dem Befehl ``dockert-compose down``
* Teste, was sich ändert, wenn du beim Starten die Option ``-d`` weglässt. 
