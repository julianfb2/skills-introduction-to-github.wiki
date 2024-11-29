# Inbetriebnahme der Cobots
Im FutureLab wird mit kollaborierenden Robotern (Cobots) gearbeitet. 
In diesem Wiki wird die Inbetriebnahme der Cobots erklärt, worauf zu achten ist und wie die Programmierung durchgeführt werden kann. Am Ende dieses Wikis sind Sie in der Lage die Roboter in Betrieb zu nehmen und Programme zu starten und vorzuführen, die Programme zu verstehen und am Ende selber Programmierungen zu verstehen oder selber zu erweitern.
Dieses Wiki wird durch verschiedene Präsentationen begleitet, welche über eingebettete Links zu erreichen sind.

## Booten der Cobots
### Inbetriebnahme

1. Zur Inbetriebnahme schalten Sie zuerst den Computer mit dem **Power-Button** auf dem Teach Pendant ein und halten Sie diesen gedrückt, bis dieser grün leuchtet. Der Startvorgang kann 1-2 Minuten dauern.  
2. Öffnen Sie das Initialisierungsmenü über **Power off** unten links in der Ecke  
3. Schalten Sie den Cobot über den **ON** ein  
4. Cobot aktivieren mit **START**. Die Bremsen werden gelöst, hierbei ertönt ein Knackgeräusch. Der Cobot kann sich hierbei leicht bewegen!  
5. Der Cobot ist nun betriebsbereit. Verlassen sie das Menü mit **EXIT**

<img align="left" src="https://github.com/user-attachments/assets/5c039d91-2b16-4722-b635-30e83eb4ce72" alt="alt text" width="277" height="200">

<img align="right" src="https://github.com/user-attachments/assets/4b3e5342-4c4f-4a13-b36c-b622beaa1c94" alt="alt text" width="277" height="200">
<img align="right" src="https://github.com/user-attachments/assets/7f0b0c35-5efa-44a4-a12c-5179cc35f809" alt="alt text" width="277" height="200">
<img align="right" src="https://github.com/user-attachments/assets/49b2cc44-54a4-42fc-a978-cd221f108d8e" alt="alt text" width="277" height="200">

## Programme laden
<img align="right" src="https://github.com/user-attachments/assets/28ea42df-f749-4ef8-85e6-31364fb98214" alt="alt text" width="277" height="200">

Zum Laden der Programme können verschiedene Möglichkeiten verwendet werden:

1. Laden über **Load Program**  
Es kann in diesem Fenster lediglich das Programm gestartet und pausiert/ beendet werden.  
2. Öffnen über **Open** in der Kopfzeile.  
Über **Program** in der Kopfzeile kann die Datei bearbeitet werden und Programme abgespielt werden  

Es muss die passende `.urp`-Datei gewählt werden.  
In diesem Kapitel wird genauer auf die Programmierung eingegangen......Verlinkung erstellen........

## Inbetriebnahme der zusätzlichen Systeme
Die zusätzlichen Systeme sind am Cobot installiert und werden über das Teach Pendant programmiert und angesteuert. Diese zusätzlichen Systeme müssen für den Betrieb teilweise selbst gestartet werden. Einer der am häufigsten auftretenden Fehler im Programmablauf ist, dass die Systeme nicht gestartet sind.

### Gripper 
Der Greifer kann über verschiedene Wege aktiviert werden:

1. Aktivierung über **Installation** in der Kopfzeile unter **URCaps**.  
In diesem Fenster ist auch eine Kalibrierung des Greifers möglich.

2. Aktivierung über **UR+** in Kopfzeile.  
Nach der Aktivierung ist die Steuerung der Öffnungsweite, Geschwindigkeit und Kraft prozentual möglich.

3. Aktivierung kann auch direkt innerhalb der Programmierung erfolgen.  
Sicherheitshalber sollte die Aktivierung manuell durchgeführt werden, um Fehler bei der Ausführung zu vermeiden
>[!CAUTION]
>
>Beim Aktivieren des Greifers besteht Quetschgefahr. Halten sie den Greiferbereich frei!

### Kamera
Die Aktivierung der Kamera erfolgt über **Installation** in der Kopfzeile unter **URCaps**.
* Kamera wird gestartet  
* LED an der Kamera leuchtet nun blau anstatt rot
* Auswahl weiterer Dialogfenster nun möglich  
* Liveansicht der Kamera möglich auch während der Programmausführung geeignet, um Konturen erkannter Objekte auszuwerten

Bei Problemen mit der Inbetriebnahme lesen Sie in diesem Kapitel nach ........Verlinkung........



## Typische Fehlerquellen
Während der Inbetriebnahme kann es zu technischen Problemen kommen. Hier sind die häufigsten Probleme aufgeführt und Lösungsmöglichkeiten dargestellt. 
### Kameraaktivierung ist nicht möglich
<img align="right" src="https://github.com/user-attachments/assets/2a47b8e2-c686-4113-b1e3-be33050fdb33" alt="alt text" width="277" height="200">
Die Hauptursache dafür, dass die Kamera nicht aktiviert werden kann ist , dass die Daten auf dem USB-Stick in der Control Box nicht gelesen werden können. 
 
1. Controlbox mit Schlüssel auf der Box aufschließen.  
2. Auf dem Foto markierten USB-Stick entfernen und wieder einstecken.  
3. Refreshen in **Installation** in der Kopfzeile unter **URCaps** und Kamera.

>[!IMPORTANT]
>
>Der kleine grüne USB-Stick darf nicht entfernt werden!

### Problem bei Modbuskommunikation
Daten können nicht über das Ethernet-Kabel ausgetauscht werden und bei der Ausführung des Programmes tritt eine Fehlermeldung auf. Zur Fehlerbehebung sollten Folgende Schritte ausgeführt/überprüft werden:

1. Beide Cobots eingeschalten 

2. Ethernet-Kabel aus und wieder einstecken
    * sicheren Sitz in der Controlbox prüfen 

3. Netzwerkadresse prüfen  
   * Netzwerkverbindung sicherstellen  
   * unterschiedliche IP-Adressen für die Cobots  
   * Host IP entspricht IP-Adresse  
   * einheitliche Modbus IP Adresse  
   * Adresse bei Input und Output gleich  
   * manuelle Überprüfung, ob Signal gesendet/ empfangen wird  
   * bei Zahlenwerten als Input/Output Signal auf Stimmigkeit überprüfen 

4. falls das Problem hierdurch nicht behoben ist Hilfe anfragen






