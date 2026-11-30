# Planfluss. – offizieller GitHub-Updatekanal

Dieses öffentliche Repository verteilt fertige Planfluss.-Pakete und Updateinformationen. Quellcode, private Schlüssel, Kundenlizenzen und Bürodaten werden hier nicht abgelegt. Der Microsoft Store ist vorerst nicht vorgesehen.

## Programmcode-Updates

`planfluss-update.json` und seine ZIP-Pakete aktualisieren den Programmcode innerhalb einer vorhandenen Installation. Signatur und Dateiinventar werden vor der Aktivierung geprüft. Die vorhandene Mac-Testapp nutzt diesen Weg.

## Komplettpakete und automatische Updates

Komplettpakete enthalten auch Electron und Node. Der Katalog `planfluss-complete-update.json` bindet Plattform, Version, Paketgröße und Prüfsummen an den Planfluss-Updateschlüssel. Änderungen werden dadurch vor der Installation erkannt. Der öffentliche Prüfschlüssel liegt in der App; der private Schlüssel bleibt beim Herausgeber.

Der gesonderte Windows-Testkanal ist ohne Windows-Herausgeberzertifikat vorbereitet. Automatische NSIS-Komplettupdates benötigen neben dem gültigen Updatekatalog einen erfolgreichen nativen Versionswechseltest mit erhaltenen Büro- und MCP-Daten. Windows kann bei unsignierten Installern Sicherheitswarnungen anzeigen. Die Vorbereitung ist keine bestandene Windows-Abnahme oder Verkaufsfreigabe.

Auf macOS ist die automatische vollständige Installation über den nativen Updater erst mit Apple-Signierung möglich. Ad hoc signierte Testpakete dürfen über GitHub verteilt werden, sind aber kein freigegebener automatischer Mac-Komplettupdateweg. Bis dahin bleiben Programmcode-Updates und manuell installierbare Komplettpakete getrennt.

Neue freigegebene Versionen verwenden stabile Tags `vX.Y.Z`. Entwicklungsartefakte und Buildberichte gelten nicht als Freigabe. Ohne Netz bleibt die vorhandene Version nutzbar; neue Downloads benötigen Internet. Bürodaten gehören nicht in Installationspakete.
