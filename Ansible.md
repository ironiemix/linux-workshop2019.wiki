# Ansible für Amateure

## Links

* [[Ansible Dokumentation|https://docs.ansible.com/]]
* [[Beispiel Vorlagen|https://github.com/ironiemix/linux-workshop2019/tree/master/ansible/examples]] 

## AdHoc: Playbnook ohne Inventory für einen Host

```ansible-playbook -i '95.216.213.222,' playbook.yml```

Wichtig: Das Komma am Ende der Hostlist.

## Übung

Passe die Beispielvorlage für das Update so an, dass du einen Server der Schulungsumgebung remote aktualisieren kannst.

