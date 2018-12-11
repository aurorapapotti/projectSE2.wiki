# Project of Software Engineering 2

## Project Group **SEMA**
* Silvia Morselli - 185783
* Elena Tomaiuolo - 186410
* Martina De Cet - 188315
* Aurora Papotti - 188534

## Links
* [Heroku](https://sema-project-se2.herokuapp.com/)
* [Apiary](https://semaprojectse2.docs.apiary.io/#) versione corretta su branch MASTER

## Descrizione del sistema esami
Il progetto riguarda un sistema per la gestione di esami.
L'utente può essere sia insegnante che studente. Il ruolo si definisce dopo la creazione di un esame o meglio di un task assignment. 
L'utente per poter accedere ai servizi deve registrarsi con email, nome e nome utente. Successivamente dovrà loggarsi. 
### Professor
Potrà creare task e dividerli in taskGroup. Inoltre, potrà formare uno userGroup a cui assegnare un assignment. L'assignment conterrà un taskGroup, la data di inizio e la durata. La valutazione avverrà attraverso una review. Questa conterrà tutte le taskAnswer dei partecipanti che verranno valutate assieme alla peerReview fatta dal partecipante.
### Studente
Gli verrà assegnato un assignment. Lo studente stesso creerà la taskAnswer in cui risponderà a tutte le task attartenenti al taskGroup. Inoltre, dovrà fare un commento nella peerReview riguardo a taskAnswer di altri studenti. Il tutto gli verrà valutato nella review.
