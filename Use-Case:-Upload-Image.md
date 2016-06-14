# 1. Upload Image
## 1.1 Brief Description
tbd
![Upload Image Mockup](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Mockup/Pictures/Upload%20Image.png)

# 2. Flow of Events
## 2.1 Basic Flow
![UC Browse Image](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UC_uploadimage.png)

In dem Use Case "Upload Image" kann der User ein Bild hochladen. Es öffnet sich ein FileChooser, nach dem Auswählen des hochzuladendem Image bestätigt der User seine Eingabe. Anschließend wird das Bild hochgeladen und auf der Datenbank gespeichert.

### 2.1.1 Feature File
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/features/UploadImage.png)

[Feature File](https://github.com/sapacaFaceRecognition/FaceRecognition/blob/selenium/complete/src/main/java/Feature/UploadImage.feature)
### 2.1.2 Feature File Log
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/features/UploadImageLog.png)

## 2.2 Alternative Flows
* **Fehlerhafter Upload**: Falls ein Fehler beim Upload auftritt wird der User darüber benachrichtigt.

# 3. Special Requirements
na

# 4. Preconditions
## 4.1 Angemeldeter Benutzer
Der Benutzer muss angemeldet sein, um ein Image hochladen zu können.

# 5. Postconditions
## 5.1 Image auf Datenbank
Bei einem erfolgreichem Upload des Images ist anschließend das Image auf der Datenbank gespeichert.

# 6. Extension Points 
## 6.1 Functions Points
**FP: 7,8**
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/FP%20UC/upload_image_fp.PNG)

| Transaction  | DET´s  | FTR´s/RET´s  | Complexity  |
|---|---|---|---|
|  EI Upload Button |  1 |  1 | Simple  |
| EI Select Image  | 1  | 1  | Simple  |
| EO Confrim Message | 1 | 1 | Simple |