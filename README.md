
# Spring Boot Practice

## Overview

Practice creating, managing, and testing a webpage using Spring Boot. A rudimentary front-end is displayed as a placeholder, but back-end is the focus of this project. This gave me experience with Java, Spring Boot, Maven, REST API, and JUnit.

## Features

### Hello Controller Class

This class is responsible for the graphics of the webpage. I display the text "Amali's Spring Boot Webpage!", using REST to communicate with the front-end from the back-end.

### Application Class

This class contains the main method that initializes the Spring application. It also contains a method that displays the beans (a type of package of objects essentially) that were created when I edited the pom.xml file or added to the project by Spring Boot.

### Hello Controller Test Class

This class uses JUnit to test the output of the application. The test runs automatically on start up to ensure the webpage displays "Amali's Spring Boot Webpage!".

## Issues

The main problems I ran into during this project were configuring Maven so the project could run. After some deletions and reinstallations, I had to change my environmental variables so the terminal would recognize it. Finally, I had to switch from using the Maven wrapper command (mvnw) to just the Maven command (mvn) and was able to successfully run my project.
