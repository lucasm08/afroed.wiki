## Data Model
https://dbdiagram.io/d/5f02af880425da461f04483c

## User Registration Form Template:
https://docs.google.com/forms/d/19hbPT0iDe9FGbzUkK418qMxPS7DCqnDXYXcNWvnZ_m8/edit?usp=sharing

## Design Mock
[Mobile](https://www.figma.com/file/6Lrl48ho0brUDp0qdNgDwk/AfroEd-Project-(Brainstorming-UI-Style-Guide)?node-id=9489%3A21567)

[Desktop](https://www.figma.com/file/6Lrl48ho0brUDp0qdNgDwk/AfroEd-Project-(Brainstorming-UI-Style-Guide)?node-id=9897%3A0)

## Features Description
* According to the student interest, send personalized SMS of available scholarships (broadcast). Upon Registration:
  * register a job that triggers x day
  * for every student pick a  targeted opportunity from the database according to an interest matching algorithm
  * build a personalized message with the student name
    ```code
       Template 1: Scholarships

       Salut *student:first_name*, comment allez vous?
       Nous tenons à vous informer que les candidatures pour la bourse *scholarship: name* sont ouvertes.
       *scholarship: description* 

       Ça vous dit?  n'hésitez pas à postuler à l’adresse suivante: *scholarship: link*.
       Voulez vous recevoir des rappels quant à la bourse *scholarship: name*? Simple. Envoyez *scholarship: id* au numéro whatsapp AfroEd.
       Date limite de candidature:  *scholarship: deadline*

       L'équipe AfroEd.

       Template 2:  Scholarships

       Quoi de neuf, *student: first_name*?
       Avez vous déjà entendu parler de la bourse *scholarship: name*? 
       Et bien, *scholarship: description* 

       Ça vous dit?  Pensez à y jeter un coup d’oeil à cette adresse:  *scholarship: link*.
       Voulez vous recevoir des rappels quant à la bourse *scholarship: name*? Simple. Envoyez *scholarship: id* au numéro whatsapp AfroEd.
       Date limite de candidature:  *scholarship: deadline*

       L'équipe AfroEd.

       Template 3:  Universities

       Salut *student:first_name*, comment allez vous?
       Nous tenons à vous informer que les candidatures pour l'université *university: name* sont ouvertes.
       *university: description* 

       Ça vous dit?  n'hésitez pas à postuler à l’adresse suivante: *university: link*.
       Voulez vous recevoir des rappels quant aux délais de candidature à *university: name*? Simple. Envoyez *university: id* au numéro 
       whatsapp AfroEd.
       Date limite de candidature:  *university: deadline*

       L'équipe AfroEd.

       Template 4:  Events

       *event: name*

       Salut *student:first_name*,  quoi de neuf?
       Nous tenons à vous informer que *event: organizers* organise *event: description* ce *event: start_date*.

       Intéressé(e) ? Visitez la page *event: link* pour en savoir plus ;). 

       Pour être ajouté à la liste de participants & recevoir des rappels quant à l'événement,  veuillez envoyer *event: id* au numéro 
       whatsapp AfroEd.

       *event: name*
       *event: venue*
       *event: start_date* - *event: end_date*

       L'équipe AfroEd.
    ``
   * broadcast the messages with respect to each students primary language
   * add the scholarship to the history of sent opportunities for the students
* provide a way for a student to opt out of broadcast messages 
   * the students can send for example `STOP` 
   * set `receive_updates=false`




