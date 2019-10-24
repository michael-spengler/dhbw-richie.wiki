## Allgemein

Auf dem Server wurde ein Kubernetes-Cluster initialisiert. Das bietet den Vorteil, sehr flexibel einzelne Services Skalieren zu können, sollten mehr Ressourcen innerhalb eines Bereiches benötigt werden.
Aktuell befinden sich jeweils eine Instanz von jedem Systembestandteil:
- Elasticsearch
- MongoDb
- Richie-Backend
- Richie-Frontend
online.

Die Versionen des Frontend und des Backends werden über Dockerimages und deren Versionsnummern gesteuert. Um die Docker-Images zu bauen und zu versionieren wird das Autobuild-Feature von Docker genutzt. Um eine neue Version zu veröffnentlichen muss mithilfe eines git-tags ein Tag in folgendem Format veröffentlicht werden:
- Neue Frontend-Version: frontend-vx.x.x
- Neue Backend-Version: backend-v.x.x.x

Sobald dieser Tag ins Repository gepusht wurde, wird ein neues Image erstellt, was danach unserem Kubernetes-Cluster mitgeteilt werden muss, damit es sich aktualisiert