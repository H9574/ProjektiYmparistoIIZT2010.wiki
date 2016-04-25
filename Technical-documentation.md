# Lähde

Tämä wiki-dokumentin runko pohjautuu seuraavaan lähteeseen. http://www.cs.tut.fi/ohj/dokumenttipohjat/pohjat/suunnittelu/hytt_drsuunnittelu.doc

Kiitokset alkuperäisen tekijöille!


## 1.Introduction

### 1.1		Purpose and coverage of this document
This document is made for the client and to the people with interests towards our game. This document includes general description of the system, description of the architecture, information on the modules, list of possible external components, disregarded solutions and future development plans.
### 1.2		The product and environment
The product's name is MedGame. The product aims to teach medical students about medicine and drug calculation. The product works on a computer browser in a service called Heroku and it requires a web browser which supports HTML5.
### 1.3		Definitions, notations and abbreviations 
We do not have any specific terms that need any explaining.
### 1.4		References
[Communication plan](Communication-plan)

[Instructions](instructions)

[Project contract](Project-contract)

[Project Plan](Project-plan)

[Project Status](Project-status)

[Project Timetable](Project-timetable)

[Requirements specification](Requirements-specification)

[Risk Planning](Risk-planning)

[Team Introduction](Team-introduction)

[Time Tracking](Time-tracking)


### 1.5		Overview of the document 

A general description of the system, overview of the architecture, information on the modules, list of possibly external components, disregarded solutions and future development plans.

## 2.		Outline of the system


### 2.1		Description of the application environment
The product is for the students to help in their study environment.

### 2.2		Integration of the product to the environment

The product is designed to help the students to learn about medicine.

### 2.3		Hardware environment

The user will need a computer and a mouse to use the product.

### 2.4		Software environment

The product works on a web browser.

### 2.5		Preconditions for the implementations

The product does not have any preconditions.

### 2.6		Contracts and standards

[Project contract](Project-contract)

## 3.		Overview of the architectures

### 3.1		Planning principles

Sanna makes all of the decisions.

### 3.2	 	Program architecture and modules

Programs is split into two parts: The main game and PHP server to handle all of the communication between the database and the game in the browser.

### 3.3		Database-architecture
![](https://github.com/H9574/ProjektiYmparistoIIZT2010/blob/master/Tietokanta.PNG)
	
### 3.4	Erros and exceptions

We fix the error. If we can't fix them, we ignore them.

## 4.		Modules

### 4.1		Module 1

### 4.1.1		Overview 
Module name: THE GAME
Overview: It's the main game.
Clients: Everyone who wants to play the game.

### 4.1.2		Interface
Module contains all of the games information. It will send user input to PHP and PHP gets data from database to show it to the player.

### 4.1.3	 	Module execution

Module is done in HTML5. All of the interaction happens on the browser.

### 4.1.4	 	Error management

We fix the error. If we can't fix them, we ignore them.

	
## 5.	Disregarded solution alternatives

Initially we wanted to use pictures of the medicine bottles but due to lack of time we decided to use balls to represent the medicines.
 
