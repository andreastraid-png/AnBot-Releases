# AnBot – öffentlicher Update-Kanal

Dies ist das **öffentliche Veröffentlichungsrepository** für zukünftige AnBot-Windows-Updates.

**Status: Einrichtung läuft. Es sind derzeit keine Update-Versionen veröffentlicht.**

## Sicherheit

- Entwicklungsarbeiten bleiben im **privaten** Repository `andreastraid-png/AnBot`.
- Hier dürfen später nur ausdrücklich freigegebene **signierte Update-Manifeste und geprüfte Update-Archive** veröffentlicht werden.
- Vor jeder Installation muss der Windows-Client eine gültige RSA-Signatur gegen seinen **lokal vertrauenswürdig installierten öffentlichen Schlüssel** sowie den SHA-256-Dateihash überprüfen.
- GitHub/HTTPS allein bestätigt nicht die Echtheit einer Update-Version.
- Niemals API-Schlüssel, Trading-Zugänge, Passwörter, private Signaturschlüssel, `.env`, Datenbanken, Portfolioinformationen oder Backups veröffentlichen.
- Keine automatischen Orders. Die Einrichtung dieses Update-Kanals verändert den installierten Windows-BOT nicht.

## Veröffentlichung derzeit gesperrt

Der vorhandene Windows-Updater besitzt noch den bisherigen öffentlichen Prüfschlüssel. Der neue Veröffentlichungsschlüssel ist auf dem Windows-PC noch nicht eingerichtet bzw. im installierten Updater vertrauenswürdig übernommen worden.

Bis zur abgeschlossenen Schlüsselübernahme, Windows-Prüfung und End-to-End-Prüfung wird **kein angeblich einsatzbereiter Update-Feed** angegeben.

## Nächste Schritte

1. Öffentlichen Kanal vorbereiten – erfolgt mit diesem README.
2. Signierung auf einem Windows-Testsystem durchlaufen lassen.
3. Vertrauenswürdigen einmaligen Schlüsseltausch für den installierten Client mit Backup und Rücksetzung testen.
4. Signiertes Test-Release verifizieren, ohne den bestehenden BOT zu beschädigen.
5. Erst nach Freigabe Online-Feed aktivieren und `BOT_UPDATE.cmd` end-to-end testen.
