Im Folgenden werden die einzelnen Schritte, die zur Installation notwendig sind, beschrieben.

Voraussetzungen:

- Java
- XAMPP (mysql muss auf Standardport 3306 laufen)

## Anlegen einer neuen Datenbank in mysql

- http://localhost/phpmyadmin öffnen oder im XAMPP Control Panel auf "Admin" (phpmyadmin) klicken (s. Bild)

![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/733e8f3755857bcd14d92c6b0117c435547bff37/Installation/mysql_xampp.PNG)

- Es muss eine neue Datenbank namens "sapaca" angelegt werden, indem auf "Neu" in der Navigation klickt

![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/1ce75432d0ecfa1c464d77039887c1e57327ff55/Installation/mysql_createtableWithColors.PNG)

- Apache und mysql in XAMPP starten

## Download der aktuellen Version
- Unter [https://github.com/sapacaFaceRecognition/FaceRecognition/releases](https://github.com/sapacaFaceRecognition/FaceRecognition/releases) die aktuellste Version downloaden.

## Ausführen des .jar-Files
- Konsole/Terminal öffnen
- Navigiere zum Pfad des gedownloadeten .jar Files
- Führe `java -jar sapaca-0.1.0.jar` aus
- `http://localhost/home.html` öffnen


