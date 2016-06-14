### [1. Introduction](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#1-introduction-1)
#### [1.1 Purpose](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#11-purpose-1)
#### [1.2 Definitions, Acronyms and Abbreviations](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#12-definitions,-acronyms-and-abbreviations-1)
#### [1.3 References](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#13-references-1)
### [2. Architectual Representation](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#2-architectual-representation-1)
### [3. Architectual Goals And Contraints](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#3-architectual-goals-and-constraints-1)
### [4. Use Case View](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#4-use-case-view-1)
### [5. Logical View](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#5-logical-view-1)
#### [5.1 Overview](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#51-overview-1)
#### [5.2 Architectually Significant Design Packages](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#52-architectually-significant-design-packages-1)
##### [5.2.1 Model](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#521-model-1)
##### [5.2.2 View](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#522-view-1)
##### [5.2.3 Controller](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#523-controller-1)
### [6. Process View](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#6-process-view-1)
### [7. Deployment View](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#7-deployment-view-1)
### [8. Implementation View](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#8-implementation-view-1)
### [9. Data View](https://github.com/sapacaFaceRecognition/Documentation/wiki/Software-Architecture-Documentation#9-data-view-1)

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
![https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UCD.jpg](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Use%20Cases/UCD.jpg)
# 5. Logical View
## 5.1 Overview
Das folgende Bild zeigt das UML Diagramm mit dem MVC-Modell.
![](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/images/mvc.png)
https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Class%20DiagrammAufgeteilt.png
## 5.2 Teilprojekt
Aus technischer Notwendigkeit heraus wurde das Projekt um ein separates, nicht im eigentlichen Projekt integriertes, Teilprojekt erweitert. Dieses Teilprojekt wird vom eigentlichen Projekt über eine Web-API angesprochen, wodurch auch Daten ausgetauscht werden. 7. Deployment View zeigt den Zusammenhang zwischen den beiden Projekten.
## 5.2 Architectually Significant Design Packages
Das Spring Framework verwendet die sogenannte Dependency Injection - dabei werden die Abhängigkeiten eines Objekts erst zur Laufzeit hin reglementiert. Aus eben diesem Grund werden auch keine Abhängigkeiten in unseren Klassendiagramm I angezeigt. 
### 5.2.1 Complete 
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/diagramNew.png)
https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/diagramNew.png
### 5.2.2 Model
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Model_new.png)
https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Model_new.png
### 5.2.3 View
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/view.png)
### 5.2.4 Controller
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Controller_new.png)
https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/Controller_new.png

# 6. Process View

n/a

# 7. Deployment View
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Deployment%20View/DeploymentView.png)
https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Deployment%20View/DeploymentView.png
# 8. Implementation View
n/a
# 9. Data View
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Database/database%20uml.png)

# 10. Pattern
We used the factory pattern to reduce our dependencies in our project. Check this [Blog post](https://sapacablog.wordpress.com/2016/05/06/design-pattern/).
Class Diagram before implementation
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/ClassCiagramm_new.png)
Class diagram after implementation
![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/master/Class%20Diagramm/ClassDiagramm_new_withpattern.png)
