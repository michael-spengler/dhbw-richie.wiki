# Dokumentation

Hier findet sich die Dokumentation für den DHBW-Richie. In den entsprechenden Seiten sind Details zu den einzelnen Gruppen abgelegt, sodass jeder immer Zugriff auf Informationen besitzt

# FAQ

**Q: Mein Backend verbindet sich nicht mit der Datenbank?**<br/>
A: Ist eine `.env`-Datei im backend-Ordner enthalten? Wenn nicht, muss diese erstellt werden. Außerdem muss in dieser Datei der Eintrag `MONGO_URL=<Unsere Mongo-URL>` enthalten sein. **Denke daran**, dass du nicht über eduroam auf die Datenbank connecten kannst!

**Q: Mein Frontend / Backend startet nicht local?**<br />
A: Möglicherweise wurden seit deinem letzten Pull weitere node packages installiert. Führe deshalb zunächst den Befehl `$ npm i` aus. Sollte es zu **Fehlern** kommen steht in der Fehlermeldung meistens noch folgender Befehl `$ npm audit fix`. Einfach ausführen und dann sollte sich der Server starten lassen.