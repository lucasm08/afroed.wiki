# MVP

**Release date**: mid-June

## Features

### Backend
* The repository should be a monorepo with a backend, frontend, and language config as separate projects
  * set the backend (node)
  * set up the language config 
  * set up the frontend (next)

* Migrate old code to new monorepo.

* Setup Continuous integration and deployment with Docker and Digital Ocean

* Setup internationalization with i18

* Setup Development and Production environment.

* Set up a [Redis](https://redis.io/) cache which, for every student in the database, keeps a history of already sent opportunities

* Setup Email Integration with SendGrid

* Send SMS of available scholarships (broadcast). Upon Registration:
  * register a [job](https://github.com/node-schedule/node-schedule) that triggers every x period
  * select every opportunity in the database
  * select every student in the database
  * for each student, go through the entire list of opportunities, check if each opportunity is valid and hasn't already been sent using the cache system, and send the opportunity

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
   * add the scholarship to the history of sent opportunities for the student (Redis cache)
   * Add Unit tests

* Implement OPT phone verification
   * the student sends his phone number 
   * he receives a code via SMS
   * sends the code back 
   * verify the code, if corrects, create his profile with a unique student ID 
   * send him his student ID with a welcome  message containing a URL for completing the registration process

* Endpoint for student registration
   * capture student data 
   * update student record in the BD by student ID
   * send WhatsApp confirmation message with the first opportunity

* Endpoint for sending email via the about us page
   * capture data 
   * send email

* Add GET Endpoint for querying a single opportunity
   
* Provide an npm script the add new students to the database 

### Frontend

* Add internationalization with i18

* Frontpage
   * Provide a form the trigger opt phone verification
   * responsiveness
   * Redirects to registration page after successful phone verification

* Registration Page 
   * Provide a form for students to complete their registration to the service
     * First Name
     * Last Name
     * Whatsapp phone number, if different during otp phone verification
     * Email
     * Gender
     * High School Name
     * Academic Year
     * Subjects of interests
     * Term and Conditions agreement (Because we are using analytics to track user data)
   * Upon registration sends a WhatsApp confirmation message
   * responsiveness

* Responsive Success Page after registration

* About Us and Contact page page
   * Provide a form for students to reach us out via email for potential inquiries or feedback
     * Name
     * Email
     * Message
   * responsiveness

* Add google analytics to track users data (Very important)

* Responsive opportunity details page 

* Responsive Loading page transition












