## Requirements specification 

### Classification

Public

### Permissions

The owner of this document is JAMK University of Applied Sciences and Team Hönö. 



## Contents

coming soon.


## Intro

  * This document describes requirement specifications of a medical learning game made by Team Hönö in the System Project (IIZP2010) course at JAMK Univeristy of Applied Sciences.

### User story

  * A game for nurses which teaches them drug dosage calculations, active ingredient identification, how the dosage is administered and identifying the side effects of the drugs.
  *  Makes learning easier for those who need to study for exams or for those who need motivation for studying.

### Customer

  * Niilo Kuokkanen 0400-976744
  * Eila-Marjatta Rahunen 040-7230326

### Student consultants

  * Haoliang Sun, SNP13S, H2248@student.jamk.fi
  * Li Qingyu, SNP13S, H2221@student.jamk.fi
  * Di Yang, SNP13S, H2196@student.jamk.fi
  * Haoliang Sun, SNP13S, H2248@student.jamk.fi
  * Mavis Barden, SNS15, K2198@student.jamk.fi
  * Akuroma Roseline, SNS15, K2196@student.jamk.fi
  * Mohammadmeisam Tavakolipanah, H2314@student.jamk.fi

### Distributor

  * Marko “NarsuMan” Rintamäki
  * Matti Mieskolainen
  * Paavo Nelimarkka 
  

### Timetable

* [Project timetable](https://github.com/H9574/ProjektiYmparistoIIZT2010/wiki/Project-timetable)

## Service and customers

### Stakeholders

  * Our team, Sanna, Ville, Ellinoora, Jesse, Kalle
  * JAMK University of Applied Sciences, owner, sponsor
  * Marko R & Matti M & Paavo N, instructor
  * Niilo & Eila, employer
  * Hannele Tyrväinen, expert
  * Other teams, rival/partner
  * Student, primary user
  * User, other user
  * Need for Speed (N4S)
 
## Stakeholder map

![](http://student.labranet.jamk.fi/~H9574/JarjestelmaProjekti/SidosryhmaKartta.PNG)


## General Customer Journey

![](http://student.labranet.jamk.fi/~H9574/JarjestelmaProjekti/YleinenAsiakasPolku.PNG)

## Customer Profiles

  * Customer 1, Person studying for entry exams, needs the basics of drug calculations and common drugs.
  * Customer 2, Early-program student, needs the basics of drug calculations, reading patient information leaflets, active ingredients of common drugs.
  * Customer 3, Mid-program student, needs comprehensive knowledge, advanced drug calculations, reading patient information leaflets, active ingredients of drugs.
  * Customer 4, Late-program student, needs comprehensive knowledge and applying skills in practice, applied drug calculations, reading patient information leaflets, active ingredients of drugs.
  * Customer 5, Graduated student, needs to study and make drug choices independently, applied drug calculations, reading patient information leaflets, active ingredients of drugs.

## Customer Journey Maps

![](http://student.labranet.jamk.fi/~H9574/JarjestelmaProjekti/AsiakasPolku.PNG)

## Service Domain areas

The prototype of the game will be run in a browser. This means that most of the HTML5 compatible browsers will likely be usable. Game should work as is, from desktop computers to mobile devices.

The sectors will circulate among database access for retrieving data to locally saving data in a target device. Also the code base for the database and to the running application is required.

There will be:
* a settings/configuration panel
* the game panel
* end of the game panels
* statistics panel

## Features

### Profile

  * Signing in
  * Changing password
  * Changing settings  

### Game

  * Choose the right medicine
  * Don't kill the patient
  * Medicine calculations
  * The appearance and symbols of the medicines
  * An explanation if the wrong medicine is chosen

### Scores

  * General success in learning
  * To be able to compare one's own progress to others'
  

### Database

  * Has descriptions about the medicines
  * Update possibilities 
  * Generating questions
  * Recover passwords
  * Delete profiles etc.
  
## Use Cases

### The most important use cases

![](http://student.labranet.jamk.fi/~H9574/JarjestelmaProjekti/Kayttotapaukset.PNG)

## Risks

   * [Risk planning](https://github.com/H9574/ProjektiYmparistoIIZT2010/wiki/Risk-planning)

## Technical Requirements

| Requirement ID | Description | Type | Responsibility | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| The game must work on the internet | Technical |  | P1 |
|YVA0002| The game must work on smartphones | Technical |  | P5 |

* How to read: P1 = Most important, P3 = Essential, P5 = Worth of mention

## Functional Requirements

| Requirement ID | Description | Type | Responsibility | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001| Identify the connection between the drug and its active ingredient | functional |  | P1 |
|VAT0002| Drug dosage calculations | Functional |   | P1 |
|VAT0003| User can change their password | Functional |  | P5 |

 * How to read: P1 = Most important, P3 = Essential, P5 = Worth of mention

## Non-Functional Requirements

| Requirement ID | Description | Type | Responsibility | Priority |  
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| User's information is kept secret. | Security |   | P5 |

  * How to read: P1 = Most important, P3 = Essential, P5 = Worth of mention

# Prototype

* [mockup](https://ninjamock.com/s/4TWZS)


## Architecture of the software

* html5 canvas
* [Technical plan]()

### Prioritization

  * How to read: 1 = Most important, 3 = Essential, 5 = Worth of mention

#### Level 1: Coding
| Name | Description | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|Game programming| Programming the main game | Ville | 1 |
|Server| Getting everything to work on the web | Everyone | 2 |
|Linking the database| Getting right information to right place | Jesse | 2 |
|User interface|  | Everyone | 3 |

#### Level 2: Database
| Name | Description | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|Database| Placing all the data to the same place | Jesse and everyone else in the database group | 2 |

#### Level 4: Content
| Name | Description | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|Questions| Questions and tasks | Kalle, Sanna and everyone | 1 |
|Drug description| Correct descriptions for the drugs | Kalle and everyone | 2 |
|Data collection| Getting necessary data for the game | Niilo Kuokkanen | 2 |
|Appearance of the drugs| Photos of the existing medicines | Medical students | 3 |
|Appearance of the medicine cabinet| What medicine cabinet contains | Medical students | 5 |

#### Level 5: Graphics/Animation
| Name | Description | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|Drawing| Drawing the images for the game | Sanna and Kalle (ja Ville) | 1 |
|Design| What kind of graphical theme we want for the game | Kalle ja Ville | 1 |
|Animation| Getting moving things to the screen | Sanna ja everyone | 3 |
|Formatting| Using correct format for images/animation | Everyone | 4 |

#### Level 5: Music/Soundtrack
| Name | Description | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|Sound effects| Sounds for specific actions performed in the game | ? | 1 |
|Soundtrack for the game| What kind of music we will use for the game in general | ? | 2 |
|Soundtrack for the animations| Animation-specific soundtrack | ? | 2 |

## Standards

# References

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely