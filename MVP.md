# MVP

**Release date**: mid-June

## Features
* The repository should be a monorepo with a backend, frontend, and language config as separate projects
  * set the backend (node)
  * set up the language config 
  * set up the frontend (next)

* Continuous integration and deployment with Docker and Digital Ocean

* Set up a Redis[Redis](https://redis.io/) cache which of, every student in the database, keeps an history of already sent opportunities

* send SMS of available scholarships (broadcast). Upon Registration:
  * register a [job](https://github.com/node-schedule/node-schedule) that triggers x day
  * select every opportunity in the database
  * select every student in the database
  * for each student, go through the entire list of opportunities, check if each opportunity has already been sent using cache system, if not send the opportunity

  * build a personalized message according to the following templates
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
   * broadcast the messages with respect to each student's primary language
   * add the scholarship to the history of sent opportunities for the students




