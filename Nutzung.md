# Nutzung
## ADB/Fastboot/Bootloader
### Informationen:
ADB (Android Debug Bridge) dient als Kommunikationsschnittstelle zwischen Computer und einem Android-Gerät. Sie wird zum Debugging und Dateiübertragung verwendet.
Fastboot ist ein Befehlszeilenwerkzeug für den Bootloader von Android-Geräten, mit dem benutzerdefinierte Firmware und andere Systemabbilder geflasht werden können.
Beide Tools sind für Entwickler und fortgeschrittene Nutzer von großem Nutzen, wenn es darum geht, Android-Geräte zu modifizieren und zu diagnostizieren.


Der Bootloader ist ein Programm, das beim Starten eines Android-Geräts das Betriebssystem lädt und überprüft, ob die Software sicher und autorisiert ist.
Durch das Öffnen des Bootloaders wird diese Sicherheitsprüfung umgangen, um benutzerdefinierte Betriebssysteme oder Software auf dem Gerät zu installieren.
Dadurch lassen sich Custom-ROMs und andere Image-Dateien flashen.

---
### Verbinden mit ADB 
Verbinden sie ihr Gerät mit ihrem Computer.
1. Enwickleroptionen aktivieren. 
2. Suchen sie in den Einstellungen nach **Build-Nummer.**
3. Tippen sie siebenmal auf die **Build-Nummer.** Siehe **Build-Nummer.** 
![Build_nummer](https://github.com/user-attachments/assets/6301dbfb-2340-4a92-9c73-82917400f7d5)

4. Suchen sie in den Einstellungen **Debug.** 
6. Aktivieren sie *USB-Debbuging.* 
7. Aktivieren sie in den USB-Einstellungen **Dateiübertragung.** 
8. Prüfen sie mithilfe des Programms ob Verbindung zur ADB besteht. 

---
### Neustart in Fastboot
1. Navigieren sie in der Anwendung durch **Gerät Neustarten** zu **Neustart in Fastboot (von der ADB)**. 
2. Warten sie bis sich ihr Gerät im Fastboot-Modus befindet. 
3. Prüfen sie ob eine Verbindung zum Fastboot-Modus besteht. 

## Vorbereitungen
1. Informieren sie genauer über ihr Gerät und den Chipsatz des Gerätes.
2. Suchen sie nach entsprechenden Custom-ROMs, Custom-Recoverys oder GSIs. 
3. Prüfen sie die Verfügbarkeit von *Project Treble* für ihr Gerät. 
4. Prüfen sie welches Partitionierungsschema auf ihrem Gerät vorliegt (a/b-devices oder only-a-devices). 
5. Sichern sie ihre Daten lokal und wenn sie wollen in einer Cloud. 
6. Suchen sie sich ein Custom-ROM und laden sie alle Dateien herunter die sie für den Flash brauchen.
7. Lesen sie die Anleitungen der Entwickler vor dem Flash. 
8. Kopieren sie alle Dateien die geflasht werden, nach: ***~/Downloads/ROM-Install/***

Einige Informationen über das Gerät findet sich auch unter Info. Siehe **Abb. Info.**
![info](https://github.com/user-attachments/assets/a3002da4-8a2a-4bbd-8829-cc4f76b2cce4)
 
***Diese funktioniert nur wenn ein Gerät mit dem Computer verbunden ist und mit der ADB verbunden ist.***

---

## Backup
Das Backup dient dazu, sie vor Datenverlust zu schützen und ist vor jedem Flash zu empfehlen. Es gibt zwei Varianten des Backups:
- Das Backup mit Root. Beim Backup mit Root werden die Partitionen als Images kopiert und können später wieder geflasht werden.
- Das Backup ohne Root. Beim Backup ohne Root kommt **[Open Android Backup](https://github.com/mrrfv/open-android-backup) zum Einsatz. Es ist ein Open Source Tool für Linux. Gibt es aber auch für Windows.

---
## Flashen von:
### Custom-ROMs
#### Infos
Custom-ROMs sind modifizierte Versionen des Android, um zusätzliche Funktionen, Leistungsverbesserungen oder eine andere Benutzeroberfläche zu bieten.
Sie ersetzen das vorinstallierte Android und enthalten oft neuere Softwareversionen oder spezielle Anpassungen, die der Hersteller nicht anbietet.

#### Installieren eines Custom-ROMs:
1. Laden sie ein Custom-ROM für ihr Gerät herunter. 
2. Booten sie ihr Gerät in den Fastboot-Modus. 
3. Öffnen sie den Bootloader. 
4. Flashen sie den Custom-Recovery, das Boot-Image:
- boot.img 
- init_boot.img
- vendor_boot.img,
falls nötig das dtbo.img. 
5. Führen sie einen Neustart in den Recovery aus (von Fastboot). 
6. Kopieren sie das Zip des Custom-ROMs auf ihr Gerät.
7. Tippen sie \textbf{Installieren} und flashen sie das Zip. 
- Aktivieren sie in ihrem Recovery **ADB sideload.**
- Verbinden sie ihr Gerät mit ihrem Computer und kopieren sie das Zip nach ROM-Install. 
- Wählen sie unter Flashen: **payload.zip0**. Siehe **Abb. Payload**  
![Flashen_payload](https://github.com/user-attachments/assets/cd85ed29-ef56-439a-ab89-28b138ad26ed)

8. Optional können sie jetzt *Magisk (als Zip)* oder *Google Dienste (nur falls ihr Custom-ROM keine enthält)* flashen. 
9. Starten sie danach ihr Gerät neu. 

--- 

### Generic System Image (GSI)
#### Infos:
GSI ist ein Android-System-Image, dass eine Unterstützung von Project Treble (siehe weitere Infos) voraussetzt.
Sie ermöglichen Android-Geräten ohne Custom-ROMs für Manuelles aufspielen von neueren Android-Versionen.

#### Flashen eines GSIs
1. Prüfen sie ob ihr Gerät mit Project Treble kompatibel ist. 
2. Laden sie ein entsprechendes GSI herunter. 
3. Vorbereiten sie die Images für den Flash. 
4. Booten sie ihr Gerät in Fastboot mit der Anwendung. 
5. Öffnen sie den Bootloader. Manche Geräte unterstützen nicht die Methode über Fastboot. 
Als Methoden des Flashs gibt es die Alternativen:
- **dirty flash** und
- **clean flash.**

##### Clean Flash:
1. Löschen sie alle Nutzerdaten. 
2. Flashen sie das System-Image. Siehe Abb. GSI
![system](https://github.com/user-attachments/assets/fdc8838a-8d5d-4706-b884-cbc0b390a725)

3. Flashen sie im Bedarfsfall ein vbmeta.img. 
4. Starten sie ihr Gerät neu.

##### Dirty Flash:
Nach einem **dirty flash** bleiben die Nutzerdaten erhalten, aber nicht jedes GSI startet danach. 
1. Flashen sie das System-Image. Siehe Abb. GSI
![system](https://github.com/user-attachments/assets/efe237d0-feb4-44ea-84a5-d94fac33d8f9)

2. Starten sie ihr Gerät neu. 
Es gibt auch die Möglichkeit das System-Image in den inaktiven Slot zu flashen.
Beachten sie folgendes:
- Diese Technik funktioniert nur auf Geräten mit a/b-Partitionierung.
- Nach dem Flashen müssen sie unbedingt den neuen aktiven Slot setzen.

1. Prüfen sie vor dem Flash, welcher Slot aktiv ist. 
2. Flashen sie das Image wie oben beschrieben, nur in den inaktiven Slot. Siehe Abb. GSI
![system](https://github.com/user-attachments/assets/e1a0d019-c3b3-4588-9b06-34679e42bc95)

3. Suchen sie unter **Flash Vorbereiten** nach **Setze aktiven Slot** und wählen sie den inaktiven. 
***Beispiel:*** 
- *aktiver Slot:* **b**
Also muss der **a** Slot aktiv gesetzt werden.
--- 
    
### Recovery
#### Infos:
Der Recovery-Modus ist ein spezielles Boot-Menü auf Android-Geräten, das zur Wartung und Wiederherstellung des Systems dient.
Dieser ermöglicht Funktionen wie das Zurücksetzen auf Werkseinstellungen, das Installieren von Updates, und einige andere Grundfunktionen um das System wiederherzustellen.

Custom-Recoverys bringen viel mehr Funktionen mit, als die Stock-Recoverys des Herstellers. Diese haben meist nur Grundausstattung an Bord.

#### Recovery Flashen
1. Prüfen Sie, ob es für Ihr Gerät einen Custom-Recovery gibt.
2. Laden Sie einen entsprechenden Recovery herunter. 
3. Bereiten Sie die Images für den Flash vor. 
4. Booten Sie Ihr Gerät in den Fastboot-Modus. 
5. Öffnen Sie den Bootloader. Manche Geräte unterstützen nicht die Methode über Fastboot. Informieren Sie sich genauer über Ihren Chipsatz und das Gerät. 
6. Flashen Sie das Recovery-Image mit dieser Anwendung. 
Sollten sie ein Gerät mit a/b Partitionierung besitzen, flashen sie statt das \textbf{recovery.img} als \textbf{boot.img} in beide Slots. Siehe Abb. Recovery in Boot.
![boot_reco](https://github.com/user-attachments/assets/19252a98-b723-4489-b7ca-1d5403be2a2c)

7. Lassen Sie Ihr Gerät in den Recovery booten. 

---
### Rooten
#### Infos:
Beim Rooten von Android-Geräten werden dem Nutzer Superuser-Rechte eingeräumt, die ihm vollen Zugriff auf Android. Damit die Möglichkeit weitreichende Änderungen vorzunehmen.
Dies ermöglicht das Entfernen vorinstallierter Anwendungen, das Ändern von Systemeinstellungen und Installieren spezieller Anwendungen, die erweiterte Berechtigungen erfordern.
Mit den umfangreichen Rechten bestehen auch große Gefahren, da Nutzer und Software große Schäden an der Software verursachen können.

**[Magisk](https://github.com/topjohnwu/Magisk)** ist ein Paket von Open-Source-Software für die Anpassung von Android. Mit folgenden Bestandteilen:
- **MagiskSU:** Bereitstellung von Root-Zugriff für Anwendungen.
- **Magisk Module:** Ändern von schreibgeschützten Partitionen durch Installation von Modulen.
- **MagiskBoot:** Das umfassendste Tool zum Entpacken und Neuverpacken von Android-Boot-Images
- **Zygisk:** Code in allen Prozessen von Android-Anwendungen ausführen.

#### Rooten mit Magisk
1. Installieren Sie die Magisk-APK auf Ihrem Gerät. 
2. Starten Sie Magisk auf Ihrem Gerät und wählen Sie Magisk installieren. 
3. Wählen Sie ein **Boot-Image (boot.img)** für Ihr Gerät und lassen Sie es von Magisk patchen (Meist finden sich die Boot-Images im Internet. *Hier ist aber Vorsicht geboten.* ) 
4. Kopieren Sie das von Magisk gepatchte Boot-Image auf Ihren Computer. 
5. Benennen Sie das Image um **boot.img** um oder lassen Sie es von der Anwendung vorbereiten. 
6. Starten sie ihr Gerät in Fastboot.
7. Flashen sie das Boot-Image für Ihren Gerätetyp. Siehe Abb. Rooten.
![boot_root](https://github.com/user-attachments/assets/9105bb0f-e72c-492d-9d80-9d0c43202dcd)

8. Starten Sie Ihr Gerät neu. Nun sollte Magisk Root-Rechte bereitstellen. 
