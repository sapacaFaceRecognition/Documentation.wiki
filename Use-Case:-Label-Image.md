# 1. Label Image
## 1.1 Brief Description
tbd
![](https://github.com/sapacaFaceRecognition/Documentation/blob/master/Mockup/Pictures/Label.png?raw=true)

# 2. Flow of Events
## 2.1 Basic Flow
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UC_labelimage.png)

Beim Use Case "Label Image" werden mit Hilfe der User Eingabe Gesichter gelabelt. Gespeichert werden hierfür der Name, die Nationalität und der Ort des erkannten Gesichtes. Anschließend wird die Eingabe verifiziert, bei einem Fehler wird der Nutzer auf diesen aufmerksam gemacht. Andernfalls bekommt der User eine Bestätigungsnachricht.

### 2.1.1 Feature File
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/features/LabelImage.png)

[Feature File](https://github.com/sapacaFaceRecognition/FaceRecognition/blob/selenium/complete/src/main/java/Feature/LabelImage.feature)
### 2.1.2 Feature File Log
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/features/LabelImageLog.png)
## 2.2 Alternative Flows
+ **Eingabe nicht gültig**: Dem Benutzer wird eine Fehlermeldung angezeigt.

# 3. Special Requirements
NA

# 4. Preconditions
## 4.1 Upload Image
Ein User muss ein Bild hochladen haben, um das Bild labeln zu können.

## 4.2 Gesichter erkannt
Es muss min. ein Gesicht auf dem hochgeladenen Bild erkannt worden sein.

# 5. Postconditions
## 5.1 Speichern des Gesichtes
Der Benutzer hat die Möglichkeit, das Bild mit den angefügten Informationen des erkannten Gesichtes auf der Datenbank zu speichern.

# 6. Extension Points 
## 6.1 Function Points
**FP: 51,48**
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/FP%20UC/label_image_fp.PNG)

| Transaction  | DET´s  | FTR´s/RET´s  | Complexity  |
|---|---|---|---|
| EI Label Image  | 6  |  1 |  Simple |
| EI Buttons  |  6 | 2  | Average  |
| EO Error Message | 1 | 1 | Simple |
| ILF | 2 | 2 | Simple |