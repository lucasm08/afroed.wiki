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
   * broadcast the messages with respect to each student's primary language
   * add the scholarship to the history of sent opportunities for the students
* provide a way for a student to opt-out of broadcast messages 
   * The students can send for example `STOP` 
   * set `receive_updates=false`

* On Whatsapp, leverage the chatbot feature to provide a way for students to choose if they would like to keep track of a given scholarship
   * if `receive_updates=false` asks the students if wants to receive notification updates about the deadlines
   * update the `receive_updates`  property accordingly
   * if yes, ask the student to select the scholarship following a predefined template i.e `[Scholarship: ID]`
   * once the message is received, parse it, to extract the scholarship id
   * query the concerned student with its phone number 
   * store the ids the scholarships_of_interest  property
   * send a success message back to the student

* According to the student fields and subjects of interest match him/her  with corresponding scholarship (Recommender system using machine learning)

* Via SMS, sends weekly notifications updates to students as the deadline of the target scholarships is approaching
   * make a request to select every active student with non-null `receive_updates`  property
   * for each scholarship selected by a student, register a job 
   * compute the number of days before the deadline for each scholarship
   * if  it’s less that one week, send weekly reminders for that scholarship
   * otherwise send reminders everyday
   * provide a way for the student to stop the notification updates
   * the content of the update should include the name of the scholarship, the deadline and a link pointing to the scholarship websites 

* Implement OTP two-factor  authentication
   * the student sends his phone number 
   * he receives a code via SMS
   * sends the code back 
   * verify the code, if corrects, create his profile with a unique student ID 
   * send him his student ID with a welcome  message

* Students Registration Form
   * Questions
   * Send notification message only after the form has been successfully completed
   * send him his first
   * opportunity and some  Instruct how to interact the messaging service

* Via sms, sends frequently short tips ( including links pointing to external resources) on the application process, essay writing etc.
   * register a job that runs maybe every two days
   * query one tips from the database that include a short description of the tip with a link to learn more
   * provide a way for the student to stop the notification update

* While waiting for our back office to be built, we can use a third party tool to provide a way for registered students to submit request 
 for further assistance (to research)

* Via sms, send a list of educational events and opportunity the students might be interested in. ( broadcast)
   * register a job that also runs every week
   * make a database request to get all the events (events still running)
   * build a personalized message with the student name
   * broadcast the events according to the location of each students
   * the student should be able to stop receiving events broadcast

* Upon registration, assign a student a unique ID 

* Provide a way to register a partner

* Provide a way to recommend the service to a friend (sms putting in their number with a maximum number of recommendations (could be 1) )
  The application should support both french and english ( internationalization and localization)

* Via the chatbot feature, possibility to ask the students which of our partners they are affiliated to 
* Provide way to know whether a student is going to an event or not
   * Let’s say one week before the date of event, ask the students if  would like to participate to that event via text messages 
   * if the students respond yes, i.e [EventID]:yes , register the student  to that event (we could improve this process much more once we 
     have a mobile app available)

* Provide a way for the student to logout completely from the service
   * The student can send for example `LOGOUT` or `ARRET`
   * set the student status to  inactive
   * that means the student won’t be able to receive any of our service

* Provide the student with  a help command to give instructions how  to  use the messaging service 
   * The student can send for example `HELP`

* Provide a way for a student to request is ID























