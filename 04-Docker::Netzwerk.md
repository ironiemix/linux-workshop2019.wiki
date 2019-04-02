# Netzwerk 1x1

Erstelle einen Webserver mit PHP im Container:


```
mkdir /root/docroot
docker run php:7.3.3-apache -d --name webserver -v /root/docroot:/var/www/html
```

* Erstelle im Verzeichnis ``/root/docroot`` eine Datei ``index.html`` mit einem Kurzen Gruß an die Welt.
* Ermittle mit ``docker inspect webserver`` die IP Adresse des Containers
* Pinge vom Dockerhost aus diese IP-Adresse an
* Verbinde dich von deinem Desktoprechner (mit Browser) per SSH mit dem Docker Host und leite den Port 80 der Container-IP auf den Desktoprechner um: ``ssh root@dockerhost -L 8080:<IP-des-Containers>:80``. 
* Öffne dann auf deinem Desktop Rechner die Adresse ``http://localhost:8080`` im Browser 
* Du solltest den Inhalt deiner ``index.html`` Datei angezeigt bekommen.

![SSh Tunnel Schema](https://github.com/ironiemix/linux-workshop2019/blob/master/asset/webserver_ssh_tunnel.png)

## Ports über den Host freigeben ("expose")

Halte alle Contaner an und lösche die gestoppten container (``docker container prune``)

Erstelle einen Webserver mit PHP im Container und geben den Port 80 des Containers an Port 8080 des Hosts weiter:


```
mkdir /root/docroot
docker run php:7.3.3-apache -d -p 8080:80 --name webserver -v /root/docroot:/var/www/html
```

Verbinde dich dann mit dem Browser vom Desktop aus auf den Dockerhost Port 8080: ``http://dockerhost-ip:8080/``. Du solltest den Inhalt deiner ``index.html`` Datei sehen.
