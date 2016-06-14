# 1. Browse Image
## 1.1 Brief Description
Alle gespeicherten Bilder in der Datenbank sollen angezeigt werden.
Ansicht von einem Image
![UC Browse Image Mockup (One Pic)](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Mockup/Pictures/Browse%20Images%20(One%20Pic).png)

Ansicht von allen Images
![UC Browse Image Mockup (All Pics)]
(https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Mockup/Pictures/Browse%20Images%20(All%20Pics).png)

# 2. Flow of Events
## 2.1 Basic Flow
![UC Browse Image](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UC_browseimage.png)

In dem Use Case "Browse Image" kann der User die bereits gespeicherten Bilder betrachten. Nach Aufrufen der Webseite werden alle erkannten Bilder aus der Datenbank geladen und dem Webinterface übergeben. Falls beim Laden ein Fehler auftritt bekommt der Benutzer eine Fehlermeldung ausgegeben.

### 2.1.1 Feature File
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/features/BrowseImage.png)

[Feature File](https://github.com/sapacaFaceRecognition/FaceRecognition/blob/selenium/complete/src/main/java/Feature/BrowseImages.feature)

### 2.1.2 Feature File Log
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/features/BrowseImageLog.png)

## 2.2 Alternative Flows
* **Fehler beim Laden**: Falls ein Fehler beim Laden aus der Datenbank auftreten sollte, wird dem User vorgeschlagen die Webseite neu zu laden oder es später erneut zu probieren.

# 3. Special Requirements
na

# 4. Preconditions
## 4.1 Größe der Datenbank
In der Datenbank muss mindestens ein oder mehr erkannte Gesichter gespeichert sein.

# 5. Postconditions
## 5.1 Browsen der Images
Nach dem erfolgreichen Laden der Bilder aus der Datenbank kann der User sich alle erkannten Gesichter ansehen.

# 6. Extension Points 
## 6.1 Function Points
**FP: 17,94**
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/FP%20UC/browse_image_fp.PNG)

| Transaction  | DET´s  | FTR´s/RET`S  | Complexity  |
|---|---|---|---|
| EI Auf ein Bild klicken  | 1  | 1  | Simple  |
| EI Pfeile links rechts  | 2  |  1 | Simple  |
| EI Größer Ansicht wieder verkleineren | 1  | 1  |  Simple |
| ILF | 1 | 1 | Simple |
| EO Error falls Bilder nicht geladen werden konten | 1 | 1 | Simple | 