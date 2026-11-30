# Java Boat Reservation System
This is an application made to digitalize a boat reservation system for a boat rental company

## Background
In our Software Engineering course we had a few simulated client cases.
This case was for a client that had a boat rental company and wanted to move from an old paper system to a digital one

## Tech Stack
This project was made in Java version 21 with the [Swing Framework](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/package-summary.html) for the UI and uses [Maven](https://maven.apache.org/) as it's build system

## Architecture
This project was built from the ground up with the a 3 layer architecture in mind (separating data/service/presentation) this was achieved through dependency injection. 
We also made sure to program to Interfaces so we could swap out components when needed, Example: We switched from CSV data storage to JSON without much friction.

## How to Install
this project was developed in [IntelliJ IDEA](https://www.jetbrains.com/idea/) so we recommend cloning it as a maven project and running it through the IDE

## What it can do
* Show a day overview with all the reservations of that day in a calendar view, Sort the overview by boat type
  
  https://github.com/user-attachments/assets/88cac7cb-f6f5-4a25-8a4d-c1139600b960

* Make a reservation for a boat rental, Add multiple boats per reservation

  https://github.com/user-attachments/assets/769c2b4b-82a4-4c70-847a-c4a8b6b9648e
  
* put boats on broken status so they can't be selected to reserve

  https://github.com/user-attachments/assets/4d31d614-1334-4e61-b821-e1638f09595e

* Show a list of all the existing reservations, Sort the list by name or number
  
  https://github.com/user-attachments/assets/cf1e71ea-8765-40c6-9911-9ebfb93ece4d

* Edit an existing reservation, Delete an existing reservation

  https://github.com/user-attachments/assets/1bab3960-ca7d-4889-9dde-293860c69719


































