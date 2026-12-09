NEUSTART 2027 – iPhone-Web-App
Vorbereitung ab 01.01.2027; die 12 Trainingswochen laufen vom 04.01. bis 28.03.2027.

INHALT
- index.html: Dashboard
- manifest.json: Web-App-Metadaten
- service-worker.js: Offline-Cache (nach erstem Laden)

SO NUTZT DU ES AUF DEM IPHONE
1. Die Dateien müssen gemeinsam auf einer HTTPS-Webseite liegen (z. B. eigener Webspace oder ein statischer Hosting-Dienst).
2. Öffne die HTTPS-Adresse in Safari.
3. Tippe auf Teilen > Zum Home-Bildschirm.
4. Aktiviere „Als Web-App öffnen“, falls diese Option angezeigt wird, und tippe auf Hinzufügen.

WICHTIG
- Eine lokale HTML-Datei kann in Safari geöffnet werden, aber für eine installierbare PWA mit Offline-Cache ist HTTPS-Hosting erforderlich.
- Einträge werden nur lokal im Browser auf diesem Gerät gespeichert (localStorage). Es gibt keine Cloud-Synchronisierung und keinen automatischen Datenexport.
- Vor Browserdaten-Löschung wichtige Einträge sichern; die App enthält derzeit keinen Export/Import.
- Das Dashboard ist ein persönlicher Tracker, keine medizinische Behandlung oder Suchtberatung.
