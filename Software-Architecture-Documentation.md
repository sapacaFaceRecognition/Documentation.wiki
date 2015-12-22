### [1. Introduction](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#1-introduction-1)
#### [1.1 Purpose](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#11-purpose-1)

# 1. Introduction
## 1.1 Purpose

Dieses Dokument gibt einen Überblick über die Architektur des Systems. Es werden auf mehrere Aspekte der Architektur eingegangen.

## 1.2 Definitions, Acronyms and Abbreviations
MVC - Model View Controller

## 1.3 References
Dokumente: https://github.com/sapacaFaceRecognition/Documentation

## 1.4 Overview
Das restliche Dokument beschreibt die Architektur des Projektes SAPACA - FaceRecognition.
# 2. Architectual Representation
Das Projekt 'SAPACA - Face Recognition' benutzt MVC als Entwurfsmodell. Für die Umsetzung des MVC Entwurfmodells wird das Framework Spring Web MVC verwendet.
# 3. Architectual Goals and Constraints
Ziel des MVC-Entwurfmodells ist es, die Darstellung, Eingaben und Datenverarbeitung zu trennen. Durch das Entwurfsmodell wird das Gesamtsystem flexibel gegen Änderungen, die sich auf die Darstellung, Datenverarbeitung oder Eingabeführung beziehen.

# 4. Use-Case View
n/a
# 5. Logical View
## 5.1 Overview
Das folgende Bild zeigt das UML Diagramm mit dem MVC-Modell. Die View taucht nicht im UML-Diagramm auf, da diese durch HTML-Files realisiert wird.
![](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/images/mvc.png)
https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Class%20DiagrammAufgeteilt.png
## 5.2 Architectually Significant Design Packages
### 5.2.1 Model
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Model.png)
https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Model.png
### 5.2.2 View

### 5.2.3 Controller
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Controller.png)
https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Controller.png
### 5.2.4 Database
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Db.png)
https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Db.png

# 6. Process View

n/a

# 7. Deployment View
TBD
# 8. Implementation View
n/a
# 9. Data View
tbd