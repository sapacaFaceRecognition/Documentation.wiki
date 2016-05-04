# 1. Use Case: Bind to Google Search
## 1.1 Brief Description
Erkannte Gesichter werden für eine Google Bildsuche verwendet. Das erkannte Gesicht wird für eine Google Bildersuche verwendet, die Ergebnisse werden in einer neuen Seite angezeigt.

![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Mockup/Pictures/Label.png)

Google Search Ergebnis Anzeige
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Mockup/Pictures/Google%20Search.png)

# 2. Flow of Events
## 2.1 Basic Flow
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UC_bindtogooglesearch.png)

Zunächst wird bei einem erkannten Gesicht durch den User auf den Button "Google Search" geklickt, es wird daraufhin eine Verbindung zu Google hergestellt und übermittelt das Bild des erkannten Gesichts. Es wird eine neue Google Bildersuche mit dem Bild gestartet. Die Ergebnisse werden dem User in Form einer neuen Seite dargestellt.
### 2.1.1 Feature File

### 2.1.2 Feature File Log

## 2.2 Alternative Flows

# 3. Special Requirements
na
# 4. Preconditions
## 4.1 Google
Für die Ausführung des Use Cases wird vorausgesetzt, dass Google erreichbar ist.
## 4.2 

# 5. Postconditions
## 5.1 Speichern der gefundenen Bilder
Nach der erfolgreichen Suche sollen kann ein gefundenes Bild auf Google ausgewählt werden und in der Datenbank der Anwendung abgespeichert.

# 6. Extension Points 
## 6.1 Function points
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/FP%20UC/bind_to_google_search_fp.PNG)