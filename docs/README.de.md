<p align="center"><img src="icon.png" width="100" alt="Telemet"></p>

<h1 align="center">Telemet</h1>

<p align="center"><b>Kostenlose GPS-Telemetrie für DJI Osmo Action Kameras. Nutze dein Android-Handy statt der DJI GPS-Bluetooth-Fernbedienung.</b></p>

<p align="center"><a href="README.en.md">English</a> · <a href="../README.md">Türkçe</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <b>Deutsch</b> · <a href="README.pt-BR.md">Português</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.ar.md">العربية</a></p>

---

DJI Osmo Action Kameras speichern Geschwindigkeit, Route und Höhe nur dann im Video, wenn die **GPS-Bluetooth-Fernbedienung** von DJI verbunden ist. Telemet macht dein Handy zu dieser Fernbedienung: Es verbindet sich per Bluetooth, sendet das GPS des Handys 10-mal pro Sekunde, und die Kamera schreibt es direkt in die Videodatei. Öffne das Video in **DJI Mimo** oder **DJI Studio** und füge das Dashboard für Geschwindigkeit, Route und Höhe hinzu. Keine FIT-Umwandlung, keine zusätzliche Hardware. Für Motorradfahrer gebaut, funktioniert genauso auf dem Fahrrad, im Auto oder zu Fuß.

## Funktionen

- 📍 **Emuliert die DJI GPS-Fernbedienung**: Daten werden ins Video eingebettet
- 🎬 **Kamerasteuerung**: Aufnahme in der App oder Benachrichtigung starten/stoppen; Modus, Status und Akku
- 🗂️ **Jede Fahrt einzeln**: „Meine Fahrten“ nach Tagen gruppiert mit Strecke, Dauer, Max./Ø-Geschwindigkeit und Anstieg
- 💾 **FIT + GPX-Sicherung jeder Fahrt**: FIT in DJI Studio importieren, falls die Kamera Daten verpasst hat
- 🏍️ **Schräglage und G-Kräfte** aus Gyroskop und GPS, unabhängig davon, wie das Handy montiert ist
- 🎞️ **Abgleich mit Videos**: Die Kamera teilt lange Aufnahmen in Teile; wähle die Teile (oder teile sie aus der Galerie mit Telemet) und erhalte pro Teil eine FIT + GPX oder eine zusammengefasste Datei
- 🟩 **Anzeige-Video**: Tempo, Schräglage, G, Höhe, Strecke und Mini-Karte auf grünem Hintergrund, in Größe und Länge jedes Videoteils; per Chroma Key über dein Video legen
- 🎛️ **Schräglage und G in DJI Mimo** (optional): zusätzlich in die Felder Trittfrequenz und Leistung geschrieben
- 🤖 **Automatische Aufnahme** (optional): Die Kamera startet beim Losfahren und stoppt nach 3 Minuten Stillstand
- 📈 **Barometrische Höhe** auf Handys mit Barometer
- 🔋 **Läuft wie eine Navi-App**: zeichnet auch bei ausgeschaltetem Bildschirm oder anderer App im Vordergrund weiter auf
- ⚡ **Schneller erster Fix**: GPS wärmt beim Öffnen der App vor; Lücken vor dem Fix und in Tunneln werden gefüllt
- 🌍 **12 Sprachen** · 🔓 **Kostenlos und Open Source**: keine Werbung, kein Konto, kein Internet nötig

## Download und Installation

1. Öffne auf dem Handy die **[neueste Version](https://github.com/avsessisozx/Telemet/releases/latest)**.
2. Tippe auf **Telemet-x.y.z.apk**, lade sie herunter und öffne sie.
3. Warnt Android vor unbekannten Quellen, erlaube die Installation über den Browser oder Dateimanager.
4. Neue Versionen werden über die alte installiert; deine Fahrten bleiben erhalten.

> **Laden Sie die App nur von dieser Seite herunter.** Der Signaturschlüssel ist öffentlich (Open Source); eine APK von anderswo könnte eine manipulierte Kopie sein, die sich über die echte App installiert.

## Schnellstart

1. Aktiviere an der **Kamera** die Drahtlosverbindung. **Schließe DJI Mimo**: Die Kamera spricht immer nur mit einer Fernbedienung.
2. Öffne Telemet. Die Karte **Einrichtung** fragt die nötigen Berechtigungen ab (Standort „Immer zulassen“, Bluetooth, Benachrichtigungen, Akku; bei Xiaomi auch Autostart und Energiesparen).
3. Tippe auf **Starten**. Beim ersten Mal die Verbindung am Kamerabildschirm bestätigen (der Code muss übereinstimmen).
4. Sobald der GPS-Punkt grün ist, die Aufnahme an der Kamera oder in Telemet starten.
5. Am Ende **Stoppen** tippen. Die Fahrt erscheint unter **Meine Fahrten**, die FIT/GPX-Dateien liegen in `Downloads/Telemet`.

## FIT-Sicherung in DJI Studio nutzen

Fahrt aus **Meine Fahrten** auf den Computer teilen → Video in DJI Studio öffnen → **Dashboard** → **Datenquelle** → **FIT-Datei importieren** → bei Bedarf **Zeitabgleich**.

---

Unterstützte Kameras, Sensoren, FAQ und technische Details: [englische Hauptseite](README.en.md).

MIT-Lizenz. Dieses Projekt steht in keiner Verbindung zu DJI. DJI, Osmo und Osmo Action sind Marken von SZ DJI Technology Co., Ltd.
