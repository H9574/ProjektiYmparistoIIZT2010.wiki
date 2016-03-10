# Document

## Message from NarsuMan
"Tämä dokumentti on "elävä"-dokumentti, joka päivittyy jatkuvasti. Se on karkea vaatimusmäärittelydokumentin runko, jota voi käyttää projektien vaatimusmäärittelyn pohjana. Rakennetta saa ja pitää muokata! Tavoitteena on luoda dokumentti, joka yhdistää palvelumuotoilun ja ohjelmistosuunnittelun saumattomasti yhteen. Tekijä ei ota mitään vastuuta dokumentin sisällöstä.

tv:NarsuMan"



## Requirements specification 

Document version number  X.Y

### Classification

Public

### Permissions

Owner of this document is JAMK University of Applied Sciences and Team Hönö. 



## Contents

coming soon.


## Intro

  * This document describes requirement specifications of a medical learning game

### Userstory

  * A game for nurses which teaches them drug dosage calculations, active ingredient identification, how the dosage is administered and identifying the side effects of the drugs.
  *  Makes learning easier for those who need to study for exams or for those who need motivation for studying.

### Customer

  * Niilo Kuokkanen 0400-976744
  * Eila-Marjatta Rahunen 040-7230326

### Student consultants

  * Haoliang Sun, SNP13S, H2248@student.jamk.fi
  * Li Qingyu, SNP13S, H2221@student.jamk.fi
  * di yang, SNP13S, H2196@student.jamk.fi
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

The prototype of the game will be run in a browsers. This means that most of the HTML5 compatible browsers will likely be usable. Game should work, as is from desktop computers to mobile devices.

The sectors will circulate among database access for retrieving data to locally saving data in a target device. Also the code base for the database and to the running application is required.

There will be:
* a settings/configure panel
* the game panel
* end of the game panels
* statistic panel

## Features

  * Kirjataan tärkeimmät ominaisuudet
  * Mitä ovat oleelliset ominaiduudet ?
  * [Tsekkaa MVP - Minimum Viable Product Features](https://en.wikipedia.org/wiki/Minimum_viable_product)

### Profile

  * Signing in
  * Chancing password
  * Changing settings
  * Test if you can break it
  

### Game

  * Choose right medicine
  * Don't kill the patient
  * Medicine calculations
  * look and symbols of medicines
  * explonation if wrong medicine

### Scores

  * General Success in learning
  * To be able to compare ones own progress to others
  

### Database

  * Has descriptions about medicines
  * Update possibilities 
  * Generating questions
  * recover passwords
  * delete profiles etc.
  
## Use Cases

### Most important use cases

![](http://student.labranet.jamk.fi/~H9574/JarjestelmaProjekti/Kayttotapaukset.PNG)

### Käyttötapaus 1

   * [Rekisteröityminen](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 2

   * [Salasanan vaihto](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 3

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 4

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

## Risks

   * [Risk planning](https://github.com/H9574/ProjektiYmparistoIIZT2010/wiki/Risk-planning)

| Requirement ID | Description | Type | Section | Resbonsible | Prioritet | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|RISK001| Increase user activity, example exercise | - | P1 |
|RISK002| Availability of the service is reduced during heavy load | Functional |  | P5 |
|RISK003| Weak network effect of use of the service | Functional | - | P3 |

  * How to read: P1 = Most important, P3 = Essential, P5 = Worth of mention

## Technical Requirements

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| The game must work on internet | technical | "ASAP"-tuotantotiimi | P1 |
|YVA0002| The game must work on smartphone | totetutus |  "ASAP"-tuotantotiimi | P5 |
|YVA0003| Palvelun täytyy toimia Windows 95:ssa, koska johtajalla on moinen koneessaan! | totetuts |  "ASAP"-tuotantotiimi | P5 |
|YVA0004| moi | Tekninen | "ASAP"-tuotantotiimi | P1 |

* How to read: P1 = Most important, P3 = Essential, P5 = Worth of mention

## Functional Requirements

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001| identify connection between the drug and its active ingredient | functional |  | P1 |
|VAT0002| drug calculation | functional |   | P1 |
|VAT0003| User can change his/hers password | functional |  | P5 |
|VAT0004|  | Toiminnnallinen | "ASAP"-tuotantotiimi | P1 |
|VAT0005|  | Toiminnnallinen |  "ASAP"-tuotantotiimi | P5 |

 * How to read: P1 = Most important, P3 = Essential, P5 = Worth of mention


## Non-Functional Requirements

  * [Esimerkkejä tietoturvavaatimuksista](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Palvelun pitää skaalatua hetkellisesti 1000 käyttäjälle | Skaalautuvuus |  | P1 |
|VAL0202| Palvelun saatavuus on oltava 99.1 % | Stabiilisuus |   | P5 |
|VAL0203| User's information is secret. | security |   | P5 |

  * How to read: P1 = Most important, P3 = Essential, P5 = Worth of mention

### Useable

  * What to concern?
  * Clients' wishes?
  * Technical reguirements, that's need to be concernet?

# Prototype

* [mockup](https://ninjamock.com/s/4TWZS)


## Architecture of the software

* html5 canvas
* [Technical plan]()
![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Real life example](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)


### Class proposal

  * Yleensä osa tarkempaa suunnittelua
  * Voidaan viitata linkeillä...

  * Tunnistetut luokkaehdokkaat


### Class Diagram

  * Ainoastaan karkea kuvaus tarpeen ?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### Sequence Diagram

  * Sekvenssikuvalla on aika kätevä esittää muutakin

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

### Deployment diagram

  * Vaatimusmäärittelyssä tämä saattaa olla yksi hyödyllisimpiä UML-kuvauksia ?
  * Miten ohjelmisto/palvelu tulee karkeasti toimimaan osana vanhaa totetutusta..
  * Miten olemassa oleva järjestelmä tulee karkeasti toimimaan

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## Risk based test planning

### Identified risks and test target

  * Risk -> Need of test
  * Requirement -> Need of test


##  Release plan and prioritizing

[Check Kriittinen polku](https://fi.wikipedia.org/wiki/Kriittinen_polku)
[Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Functionalities and implementation oreder
Coming soon

Example
  * Ominaisuus 1 - Maaliskuu 2019
  * Ominaisuus 3 - Huhtikuu 2019
  * Ominaisuus 5 - Toukokuu 2019
  * Ominaisuus 2 - Syyskuu 2019
  *     


### Prioritization

  * How to read: 1 = Most important, 3 = Essential, 5 = Worth of mention

#### Level 1: Coding
| Name | Description | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|Game programming| Programming the main game | Ville | 1 |
|Server| Getting everything to work on the web | Everyone | 2 |
|Linking database| Getting right information to right place. | Jesse | 2 |
|User interface|  | Everyone | 3 |

#### Level 2: Database
| Name | Description | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|Database| Placing all the data to same place | Jesse and everyone else in database group | 2 |

#### Level 4: Content
| Name | Description | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|Questions| Questions and task for the game. | Kalle, Sanna and everyone | 1 |
|Drug description| Correct descriptions for the drugs | Kalle and everyone | 2 |
|Data collection| Getting necessary data for the game | Niilo Kuokkanen | 2 |
|Appearance of the drug| Photos of the existing medicines. | Medical students | 3 |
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
|Sound effect| Sound for specific actions performed in the game | ? | 1 |
|Soundtrack for game| What kind of music we will use for the game in general | ? | 2 |
|Soundtrack for animations| Animation specific soundtrack | ? | 2 |

## Standards

  * ISTQB
  * IPMA
  * etc..



# References

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely