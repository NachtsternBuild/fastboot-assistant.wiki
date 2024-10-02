# Einrichtung

- Beim ersten Start des Programmes, gibt es einen minimalen Einrichtungsassistant.
![Einrichtung1](https://github.com/user-attachments/assets/036e0c37-bbef-415b-9afa-8cab4840e438)


- Wählen sie passend zu ihrem Design des Betriebssystem, dass helle oder dunkle Design.
- Danach führen sie lösen sie manuell die Konfiguartion des Programms aus.
![Einrichtung2](https://github.com/user-attachments/assets/d2854e7a-956f-47b2-8a1b-931a05a9ee0a)

- Lesen sie die folgenden Seiten genau und beachten sie die Hinweise immer.

---

# Übersicht
Der Fastboot-Assistant ist in verschiedene Unterbereiche gegliedert. Siehe Übersicht.
   
![fastboot-assistant](https://github.com/user-attachments/assets/ba44307b-5c26-4d29-a3a5-705543fda633)

- Um einen Unterbereich aufzurufen betätigen sie einen der Button. *Es wird außer beim Updater und der Info nicht sofort etwas passieren.*

---
# Updates
## Automatisches Updates
- Prüfen sie vor einem Update welche Version des Programmes sie installiert haben.
- Danach starten sie den drücken sie auf den Button \textbf{Updater}.
- Sollte der Updater eine neuere Version anzeigen als sie installiert haben, drücken sie auf \textbf{Installieren}.
- Falls nicht schließen sie einfach das Fenster.
- Wenn sie das Update installieren wollen, müssen sie ihr Passwort eingeben.
- Danach schließen sie das Programm.
- Öffnen sie das Programm erneut.

## Manuelles Updates
- Laden sie die neuste Version von GitHub herunter.
- Für Debian/Ubuntu basierte Distributionen gibt man ins Terminal ein:
```sh
sudo apt-get install /pfad/zum/fastboot-assistant.deb
# oder
sudo dpkg -i /pfad/zum/fastboot-assistant.deb
```
- Für Fedora/RHEL/CentOS basierte Distributionen gibt man ein:
```sh
sudo rpm -U /pfad/zum/fastboot-assistant.rpm
```
- Unter Windows entpacken sie das Zip.
- Öffnen sie den Datei-Explorer in dem Ordner wo die Dateien entpackt wurden. Geben sie in die Zeile von der Pfad angezeigt wird **cmd** ein.
    Gemeint ist der Bereich der in der folgenden Abbildung in rot eingerahmt ist.
![Datei_Explorer](https://github.com/user-attachments/assets/8499c94d-055a-499d-ab17-d2e5d898f48e)
- Geben sie in die Kommandozeile ein:
```cmd
wsl.exe
```
- Warten sie einen Moment bis das WSL gestartet ist.
- Geben sie in das WSL-Terminal ein:
```sh
sudo dpkg -i fastboot-assistant.deb
```
- Prüfen sie bei Fehlern ob der Installationpfad korrekt ist.