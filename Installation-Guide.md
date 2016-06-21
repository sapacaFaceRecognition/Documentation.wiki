## 0. Prerequisites
- **Java**: Java 8 JRE is required
- **XAMPP**: XAMPP is required if you are running on Win/MacOS. If running on Linux please set up your own MySQL database on port 3306 and continue with the following steps.

## 1. Get the jar
Download the latest .jar-file [here](https://github.com/sapacaFaceRecognition/FaceRecognition/releases)

## 2. Create a new MySQL database
- open `http://localhost/phpmyadmin` (alternative: Click on the "Admin"-Button (phpmyadmin) in XAMPP-Control Panel, see picture below)

![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/733e8f3755857bcd14d92c6b0117c435547bff37/Installation/mysql_xampp.PNG)

- create a new database named "sapaca" by clicking on the "new"-Button on the left navigation

![](https://raw.githubusercontent.com/sapacaFaceRecognition/Documentation/1ce75432d0ecfa1c464d77039887c1e57327ff55/Installation/mysql_createtableWithColors.PNG)

## 3. Change user configuration

## 4. Start Apache and MySQL

## 5. Execute the jar file
- Open the console/terminal
- navigate to the path where the downloaded .jar file is located
- execute `java -jar sapaca-0.1.0.jar`
- open `http://localhost/home.html` (if you are using custom port settings open `http://localhost:YOURPORTHERE/home.html`