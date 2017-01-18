# **Introduzione**
E' un programma sviluppato da tre studenti dell'istituto JCMaxwell per lo scambio di messaggi testuali tra più client e un server, potendo suddividere un server in varie group chat.
Programmato in java lavorando sui socket per l'invio dei messaggi come stringhe, sono sviluppati sia il lato client che quello server. 

# **Caratteristiche**
1.  Programma sviluppato in linguaggio java
2.  Richiesta del server al client al primo accesso per l'inserimento del nickname dell'utente per memorizzarlo
3.  Il server accetta più utenti diversi sullo stesso computer
4.  Si una lista per la gestione del salvataggio degli utenti
5.  /nickname = comando per il controllo degli utenti connessi.
6.  /join <nomestanza> comando per la creazione se non esiste gia la stanza o per la creazioe di una nuova
7.  /invite <nickname> possibilità di invitare nella propia stanza un utente connesso al server.
8.  /exit chiude la connessione in modo sicuro.

# **Pacchetto di download contiene**
- Una cartella 'Server' contenente i .java non compilati per la creazione del server, creazione workers e classe utente
- Una cartella 'Client' contenente i .java non compilati per il client e l'ascoltatore del client
- Un file readme per l'uso dei componenti.
