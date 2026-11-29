# Planfluss. – offizieller Updatekanal

Dieses öffentliche Repository dient ausschließlich der Verteilung freigegebener Planfluss.-Updates. Quellcode, private Schlüssel, Kundenlizenzen und Bürodaten werden hier nicht abgelegt.

Neue Versionen werden als GitHub Release mit einem stabilen Versionskennzeichen `vX.Y.Z` veröffentlicht. Zum Release gehören `planfluss-update.json` und die darin referenzierten ZIP-Pakete für macOS und Windows. Das Manifest wird vor dem Hochladen mit dem privaten Planfluss-Update-Schlüssel signiert; dieser Schlüssel bleibt beim Herausgeber. Die Anwendung enthält ausschließlich den öffentlichen Prüfschlüssel.

Planfluss prüft den Kanal automatisch, lädt ein passendes, gültig signiertes Paket im Hintergrund und aktiviert geprüften Programmcode beim nächsten Start. Laufende Bürodaten werden nicht durch das Updatepaket ersetzt. Ohne Internet bleibt der vorhandene Programmstand nutzbar.

Es ist noch kein freigegebenes Release veröffentlicht. Entwicklungsstände sind keine bestätigte Verkaufsfreigabe. Änderungen an der mitgelieferten Electron-/Node-Laufzeit benötigen weiterhin ein vollständiges Plattformpaket und dessen eigene Abnahme.
