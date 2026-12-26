# NonaHub

> **NonaHub:** Kein lautes Werkzeug, das dich herumkommandiert, sondern ein persönlicher Knotenpunkt, der die ganze Unruhe sammelt, sortiert und dir in einem ruhigen Satz zurückgibt, was gerade wirklich zählt. Und das Schönste daran: Der Raum gehört dir — egal ob das kleine Licht darin am Ende Nona heißt.

Nona ist ein persönlicher Assistent für den Mac. Dies ist eine erste Testfassung. Du bringst deine eigene KI über OpenRouter mit, Gespräche und Daten bleiben auf deinem Mac. Was du schreibst, geht zum Antworten an OpenRouter.

https://github.com/user-attachments/assets/1809a2ea-9288-40c0-8d59-6a1c5e999018

Szene mit KI erzeugt.

https://github.com/user-attachments/assets/71281b06-cf70-4e1d-a8c5-382aec84a3ce

Das Video zeigt die echte Oberfläche mit erfundenen Daten.

**[NonaHub herunterladen](https://github.com/nonahub-app/nonahub/releases/latest/download/NonaHub-App0.1.zip)** (42 MB)

Voraussetzung: ein Mac mit Apple-Chip (M1 oder neuer) und macOS 14 oder neuer.

## Neues Design

NonaHub hat ein neues Neumorphismus-Design (Soft UI) für den Mac, das Web und die native iPhone-App. Die Flächen sind matt, hell in `#e6e9ef` und dunkel in `#2c3038`. Licht kommt weich von links oben: Karten und Knöpfe liegen erhaben, Eingabefelder sind eingelassen.

Als Akzent bleibt das warme Kupfer von NonaHub (`#ff6b1a`). Auf den Hauptknöpfen liegt ein sanfter, hinterleuchteter Schein.

Zum Sprechen mit Nona gibt es ein neues Symbol mit fünf Wellen. Es unterscheidet sich klar vom Diktat.

Die Bilder zeigen die neue Oberfläche mit Beispieldaten.

<table>
  <tr>
    <td align="center"><img src="images/desktop-light.png" alt="NonaHub am Desktop, heller Modus" width="420"></td>
    <td align="center"><img src="images/desktop-dark.png" alt="NonaHub am Desktop, dunkler Modus" width="420"></td>
  </tr>
  <tr>
    <td align="center">Desktop, hell</td>
    <td align="center">Desktop, dunkel</td>
  </tr>
  <tr>
    <td align="center"><img src="images/mobile-light.png" alt="NonaHub am Handy, heller Modus" width="200"></td>
    <td align="center"><img src="images/mobile-dark.png" alt="NonaHub am Handy, dunkler Modus" width="200"></td>
  </tr>
  <tr>
    <td align="center">Handy, hell</td>
    <td align="center">Handy, dunkel</td>
  </tr>
</table>

## So geht es los

1. `NonaHub-App0.1.zip` herunterladen und doppelklicken.
2. „NonaHub App“ in den Ordner „Programme“ ziehen und öffnen. Der Mac warnt, weil die App noch nicht von Apple geprüft ist. Auf „Fertig“ klicken, nicht auf „In den Papierkorb legen“.
3. Systemeinstellungen, „Datenschutz & Sicherheit“, ganz unten „Dennoch öffnen“. Das ist nur einmal nötig.
4. In NonaHub auf „Verbinden“ klicken. Im Browser bei OpenRouter anmelden, Guthaben aufladen und die Grenze bestätigen.
5. Zurück in NonaHub auf „Loslegen“ klicken.

## Mit Nona am iPhone sprechen

Das geht über Tailscale, das deine eigenen Geräte verbindet. Der Mac muss an sein und NonaHub laufen.

1. Tailscale auf Mac und iPhone installieren und auf beiden mit demselben Konto anmelden.
2. NonaHub öffnen, zu „Einrichtung“, „Einstellungen“, „Sicherheit“ gehen und unter „Zugriff vom Handy“ auf „So richtest du es ein“ klicken. Dort den Befehl kopieren, im Programm „Terminal“ einsetzen und Enter drücken. Fragt Tailscale nach HTTPS, zustimmen, sonst geht das Mikrofon am iPhone nicht.
3. Die Adresse, die Tailscale anzeigt, bei „Erlaubte Adresse für das Handy“ eintragen, ohne `https://`.
4. „Link kopieren“ klicken, den Link ans eigene iPhone schicken, in Safari öffnen und über „Teilen“ zum Home-Bildschirm hinzufügen. Der Link enthält deinen Zugang, also nie weitergeben.

## Gut zu wissen

- Nona arbeitet nur, solange die App läuft und der Mac wach ist. Das Fenster darf zu sein.
- Hakt die Anmeldung: im Menü „NonaHub App“ auf „KI neu verbinden“.
- Alles liegt auf deinem Mac im Ordner „Library/Application Support/NonaHub App“, der Zugang zur KI im Schlüsselbund unter „NonaHub App“.
- Loswerden: App beenden und in den Papierkorb, dann den Ordner und den Eintrag im Schlüsselbund löschen. Den Schlüssel „NonaHub“ zusätzlich bei OpenRouter entfernen.

## Rechte

© 2026 lxndrhbrt. Alle Rechte vorbehalten. Privat nutzen ist erlaubt, weitergeben oder verändern nur mit Zustimmung. Bausteine anderer behalten ihre eigenen Lizenzen. Einzelheiten stehen in [NUTZUNG.txt](NUTZUNG.txt).
