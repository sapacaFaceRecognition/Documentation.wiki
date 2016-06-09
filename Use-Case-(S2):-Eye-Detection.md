# 1. Use Case: Save Image
## 1.1 Brief Description
Durch die Eye Detection soll es bei einem erkannten Gesicht möglich sein die Augen zu erkennen.
(Perspektivisch: Eye Tracking)

![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Mockup/Pictures/Label.png)

# 2. Flow of Events
## 2.1 Basic Flow

![Eye Detection Activity Diagram](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UC_eyedetection.png)

## 2.2 Alternative Flows
### 2.2.1 Datenbank nicht erreichbar


# 3. Special Requirements
na

# 4. Preconditions
## 4.1 Detected Face
Zuvor muss erfolgreich ein Gesicht auf einem Bild erkannt worden sein.

# 5. Postconditions
## 5.1 Speichern des überarbeiteten Bildes
Nach dem die Augen erkannt und markiert wurden, wird das Bild in die Datenbank geladen.

# 6. Extension Points
## 6.1 Function Points
**FP: 13,26**
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/FP%20UC/eye_detection_fp.PNG)

| Transaction  | DET´s  | FTR´s/RET´s  | Complexity  |
|---|---|---|---|
| EI Button  |  1 |  1 | Simple  |
| ILF | 2 | 1 | Simple |