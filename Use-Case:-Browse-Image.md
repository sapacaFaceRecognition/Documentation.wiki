# 1. Browse Image
## 1.1 Brief Description
tbd
![UC Browse Image Mockup](https://github.com/sapacaFaceRecognition/Documentation/blob/master/Mockup/Pictures/Browse%Image.png?raw=true)

# 2. Flow of Events
## 2.1 Basic Flow
![UC Browse Image](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UC_browseimage.png)

In dem Use Case "Browse Image" kann der User die bereits gespeicherten Bilder betrachten. Nach Aufrufen der Webseite werden alle erkannten Bilder aus der Datenbank geladen und dem Webinterface übergeben. Falls beim Laden ein Fehler auftritt bekommt der Benutzer eine Fehlermeldung ausgegeben.

## 2.2 Alternative Flows
* **Fehler beim Laden**: Falls ein Fehler beim Laden aus der Datenbank auftreten sollte, wird dem User vorgeschlagen die Webseite neu zu laden oder es später erneut zu probieren.

# 3. Special Requirements
tbd

# 4. Preconditions
## 4.1 Größe der Datenbank
In der Datenbank muss mindestens ein oder mehr erkannte Gesichter gespeichert sein.

# 5. Postconditions
## 5.1 Browsen der Images
Nach dem erfolgreichen Laden der Bilder aus der Datenbank kann der User sich alle erkannten Gesichter ansehen.

# 6. Extension Points 
tbd