# 1. Use Case: Attributes
## 1.1 Brief Description
Nach dem ein Gesicht auf einem Bild erkannt wurde ist es dem User möglich, sich von einem Algorithmus Geschlecht, Alter und ethnische Herkunft bestimmen zu lassen, sowie die Wahrscheinlichkeit mit der die Aussage zutrifft.

![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Mockup/Pictures/Label.png)

Attributes Anzeige:
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Mockup/Pictures/Attributes.png)

# 2. Flow of Events
## 2.1 Basic Flow
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UC_attributes.png)

Nachdem erkennen eines Gesichtes kann der User durch klicken auf den Button "Attributes" sich von einem Alorithmus das Geschlecht, das Alter und die ethnische Herkunft anzeigen lassen, jeweils mit einer Irrtumswahrscheinlichkeit bzw beim Alter mit einer Reichweite des Alters.
### 2.1.1 Feature File

### 2.1.2 Feature File Log

## 2.2 Alternative Flows

# 3. Special Requirements
na
# 4. Preconditions
## 4.1 Gesichtserkennug
Um Attributes ausführen zu können, muss ein Gesicht erkannt werden.

# 5. Postconditions
## 5.1 Speichern der Daten
Nachdem die Daten berechnet wurden, müssen die Daten noch in der Datenbank gespeichert werden um diese im [Statistics](https://github.com/sapacaFaceRecognition/Documentation/wiki/Use-Case-(S2):-Statistics) anzeigen zu können.

# 6. Extension Points 
## 6.1 Function points
**FP: 52,26**
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/FP%20UC/attributes_fp.PNG)

| Transaction  | DET´s  | FTR´s/RET´s  | Complexity  |
|---|---|---|---|
|  EI Button | 1  | 1  |  Simple |
| ILF  |  6 |  3 | Average  |
| EO Message Result | 1 | 1 | Simple |