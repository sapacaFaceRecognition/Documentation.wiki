# 1. Use Case: Gender Classification
## 1.1 Brief Description
Zu einem erkannten Gesicht wird das Geschlecht erkannt. 

![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Mockup/Pictures/Label.png)

# 2. Flow of Events
## 2.1 Basic Flow
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UC2_genderclass.png)

### 2.1.1 Feature File
na

### 2.1.2 Feature File Log
na

## 2.2 Alternative Flows


# 3. Special Requirements


# 4. Preconditions
## 4.1 Gesicht erkannt
Es muss zuvor ein Gesicht erkannt worden sein.

# 5. Postconditions
## 5.1 Speichern des Attributs Geschlecht
Das Attribut wird auf der Datenbank gespeichert.


# 6. Extension Points 
## 6.1 Function Points
**FP: 15,6**
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/FP%20UC/gender_classification_fp.PNG)

| Transaction  | DET´s  | FTR´s/RET´s  | Complexity  |
|---|---|---|---|
|  EI Gender Button |  1 | 1  | Simple  |
|  EI Gender Confirmation | 1  | 1  | Simple  |
| ILF | 2 | 1 | Simple |