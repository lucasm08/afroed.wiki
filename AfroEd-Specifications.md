## Data Model
https://dbdiagram.io/d/5f02af880425da461f04483c

## User Registration Form Template:
https://docs.google.com/forms/d/19hbPT0iDe9FGbzUkK418qMxPS7DCqnDXYXcNWvnZ_m8/edit?usp=sharing

## Design Mock
[Mobile](https://www.figma.com/file/6Lrl48ho0brUDp0qdNgDwk/AfroEd-Project-(Brainstorming-UI-Style-Guide)?node-id=9489%3A21567)

[Desktop](https://www.figma.com/file/6Lrl48ho0brUDp0qdNgDwk/AfroEd-Project-(Brainstorming-UI-Style-Guide)?node-id=9897%3A0)

## Features Description

### 1. Registration

* A. Implement OTP two-factor  authentication
   * the student sends his phone number 
   * he receives a code via SMS

![Example](https://www.cm.com/cdn/web/otp-sms.svg)

```
French Version:
(Platform) Votre mot de passe à usage unique (OTP) a été envoyé
sur votre numéro de téléphone. Veuillez le renseigner ci-dessous. 
(SMS) Votre code d'enregistrement OTP est ______. Veuillez utiliser 
ce code pour valider votre enregistrement.

English Version:
(Platform) Your One Time Password (OTP) has been sent to your phone
number. Please enter the OTP code below.
(SMS) Your OTP registration password is ______. Please use this code
to validate your login. 

```
   * sends the code back 
   * verify the code, if correct, 
     - Create his profile with a unique student ID 
     - Send him a link to our registration form.

```
French Version:
Merci d'avoir confirmé votre numéro de téléphone. Veuillez maintenant remplir 
le formulaire d'inscription, et ce sera tout! 


English Version:
Thank you for confirming your phone number. Please now complete the registration
form, and you'll be all set!
```

   * Upon submission of the registration form (which for now only asks the student's name), 
     send him his student ID with a welcome message.

```
French Version:

Salut __name__ !
Bienvenue à bord et merci pour votre inscription !
À partir de maintenant, vous recevrez des mises à jour 
régulières sur les meilleurs opportunités et événements
éducatifs du moment.
Alors restez à l'écoute!

En attendant, n'hésitez pas à nous joindre par WhatsApp
au +1 (817) 778-4075.

Cordialement,
~ L’Équipe AfroEd


English Version:

Hi __name__!
Welcome on board and thanks for signing up!
From now on, you’ll get regular updates on 
fantastic educational opportunities/events
you may be interested in.
So stay tuned!

In the meantime, don’t hesitate to reach 
out to us on WhatsApp at +1 (817) 778-4075. 

Cheers!

~ Team AfroEd



```

* B. Students Registration Form
   * Questions
   * Send notification message only after the form has been successfully completed
   * send him his first
   * opportunity and some Instruct how to interact with the messaging service

* C. Provide a way to recommend the service to a friend using the chatbot feature:
  * Ask the user if he would recommend the product to a friends 
  * if yes, send him a message with the link to our front page.

* D. Provide a way to register a partner

* E. Via the chatbot feature, possibility to ask the students which of our partners they are affiliated to 



### 2. Broadcasting service

#### a.Scholarships

* According to the student fields and subjects of interest match him/her  with corresponding scholarship (Recommender system using machine learning)

* According to the student interest, send personalized SMS/Whatsapp of available scholarships (broadcast). Upon Registration:
  * register a job that triggers x day
  * for every student pick a  targeted opportunity from the database according to an interest matching algorithm
  * build a personalized message with the student name.
  * broadcast the messages with respect to each student's primary language
  * add the scholarship to the history of sent opportunities for the students
* Templates:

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


#### b.Events

* Via SMS, send a list of educational events students might be interested in. (broadcast)
   * register a job that also runs every week
   * make a database request to get all the events (events still running)
   * build a personalized message with the student name
   * broadcast the events according to the location of each student
   * the student should be able to stop receiving events broadcast

#### c.Short Tips

* Via SMS, sends frequently short tips ( including links pointing to external resources) on the application process, essay writing etc.
   * register a job that runs maybe every two days
   * query one tips from the database that includes a short description of the tip with a link to learn more
   * provide a way for the student to stop the notification update

#### d.Opting out of the Broadcast

* provide a way for a student to opt-out of broadcast messages 
   * The students can send for example `STOP` 
   * set `receive_updates=false`


### 3. ChatBot Feature

* On Whatsapp, leverage the chatbot feature to provide a way for students to choose if they would like to keep track of a given scholarship
   * if `receive_updates=false` asks the students if wants to receive notification updates about the deadlines
   * update the `receive_updates`  property accordingly
   * if yes, ask the student to select the scholarship following a predefined template i.e `[Scholarship: ID]`
   * once the message is received, parse it, to extract the scholarship id
   * query the concerned student with its phone number 
   * store the ids the scholarships_of_interest  property
   * send a success message back to the student


### 4. Reminder Feature

* Via SMS/Whatsapp, sends weekly notifications updates to students as the deadline of the target scholarships is approaching
   * make a request to select every active student with non-null `receive_updates`  property
   * for each scholarship selected by a student, register a job 
   * compute the number of days before the deadline for each scholarship
   * if  it’s less than one week, send weekly reminders for that scholarship
   * otherwise send reminders every day
   * provide a way for the student to stop the notification updates
   * the content of the update should include the name of the scholarship, the deadline, and a link pointing to the scholarship websites 

* Provide a way to know whether a student is going to an event or not
   * Let’s say one week before the date of the event, ask the students if  would like to participate in that event via text messages 
   * if the students respond yes, i.e [EventID]:yes, register the student  to that event (we could improve this process much more once we 
     have a mobile app available)


### 5. User Feedback & Account Management 

* Provide a way for a student to request his ID

* Provide the student with  a help command to give instructions on how to use the messaging service 
   * The student can send for example `HELP`

* While waiting for our back office to be built, we can use a third-party tool to provide a way for registered students to submit a request 
 for further assistance (to research)

* Provide a way for the student to log out completely from the service
   * The student can send for example `LOGOUT` or `ARRET`
   * set the student status to  inactive
   * that means the student won’t be able to receive any of our services

* For the chatbot feature set a default message for un recognized messages
























