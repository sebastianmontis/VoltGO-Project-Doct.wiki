05. Layout Concettuali UI/UX
Questi sono i concetti chiave delle interfacce utente. Un designer UI/UX trasformerà queste descrizioni in wireframe, mockup e, infine, design grafici completi.
5.1. App Mobile "VoltGo!" (Utente Finale)
•	Schermata di Benvenuto/Onboarding: Logo, brevi slogan, pulsanti "Registrati", "Accedi", "Noleggia senza Registrazione", carosello di presentazione.
•	Schermata di Registrazione: Campi per Email, Numero di Telefono, Password (con conferma), casella di spunta per Accettazione T&C/Privacy. Bottone "Registrati".
•	Schermata di Login: Campi per Email/Numero di Telefono, Password. Bottone "Accedi", "Password Dimenticata?".
•	Verifica OTP: Campo per inserire il codice OTP ricevuto. Bottone "Verifica", "Invia di nuovo OTP".
•	Schermata Principale (Mappa): Mappa interattiva (Google Maps) con indicatori delle stazioni. Pulsante per centrare sulla posizione attuale. Pulsante per filtrare/cercare stazioni (es. "disponibili ora"). Info bubble cliccabile sulla stazione con Nome, Indirizzo, Disponibilità PB, Slot Liberi. Pulsante "Noleggia" (attiva fotocamera per QR). Pulsante "Restituisci" (apre fotocamera per QR o indica stazioni vicine).
•	Schermata Noleggio Attivo: Mostra il tempo trascorso dal noleggio, costo attuale accumulato. ID del power bank e della stazione di prelievo. Pulsante "Trova Stazioni per Restituire" (torna alla mappa). Pulsante "Contatta Supporto".
•	Schermata Storico Noleggi: Elenco dei noleggi passati con data, durata, costo, stazioni di inizio/fine. Dettaglio di ogni noleggio cliccabile.
•	Schermata Dettaglio Noleggio: Tutti i dati del noleggio specifico (ID, PB ID, Stazioni, Tempi, Costo Finale, ID Transazione). Opzione per scaricare la ricevuta.
•	Schermata Profilo Utente: Dettagli utente (Nome, Email, Telefono). Sezione Metodi di Pagamento (lista carte con ultime 4 cifre, opzione "Aggiungi carta", "Rimuovi"). Opzioni "Cambia Password", "Aggiorna Dettagli".
•	Schermata Supporto (Chat): Interfaccia di chat con il chatbot. Area di input testo. Bottone per "Richiedi Supporto Umano". Storico della conversazione.
•	Sezione FAQ e Normative: Testo scrollabile con domande frequenti e regolamenti (Termini e Condizioni, Privacy Policy).
5.2. Pannello di Amministrazione "VoltGo!" (Web)
•	Dashboard Principale:
o	Statistiche Chiave (globali): Noleggi attivi, Ricavo totale (per periodo), Utenti attivi, Stazioni attive, PB disponibili.
o	Mappa Globale: Tutte le stazioni con stato (verde/rosso/giallo per attiva/offline/manutenzione).
o	Grafici Andamento: Noleggi per giorno/settimana, Ricavi per mese.
o	Alerts/Eventi Recenti: Stazioni offline, power bank guasti, pagamenti falliti.
•	Gestione Utenti: Tabella utenti con filtri (stato, ricerca per nome/email/telefono). Dettaglio utente cliccabile: informazioni personali, storico noleggi, storico pagamenti, storico notifiche/conversazioni supporto. Azioni: Blocca/Sblocca account, Reimposta Password (solo admin).
•	Gestione Stazioni: Tabella stazioni con filtri (stato, commerciante, disponibilità PB). Dettaglio stazione cliccabile: informazioni anagrafiche (indirizzo, lat/lon, commerciante), stato operativo, last heartbeat. Slot occupati/liberi e stato dei PB (con livello batteria). Storico manutenzioni/problemi. Azioni: Metti in Manutenzione, Attiva, Disattiva, Aggiorna Capacità Slot, Invia Comando (es. reset).
•	Gestione Power Bank: Tabella power bank con filtri (stato, stazione corrente, livello batteria). Dettaglio power bank cliccabile: ID, Numero Seriale, Stato attuale, stazione/slot attuale, storico noleggi di quel PB, livello batteria. Azioni: Marca come Guasto, Marca come Disponibile, Assegna a Stazione/Slot.
•	Gestione Noleggi: Tabella noleggi con filtri (attivi/completati, utente, stazione, periodo). Dettaglio noleggio cliccabile: tutte le info del noleggio e transazione associata. Azioni: Forza Chiusura Noleggio.
•	Gestione Pagamenti/Transazioni: Tabella transazioni con filtri (tipo, stato, utente, noleggio, periodo). Dettaglio transazione cliccabile. Azioni: Esegui Rimborso (con giustificativo).
•	Supporto Clienti (Operatori Umani): Tabella "Ticket Aperti" (presi dal AISupportService). Interfaccia di chat per rispondere ai ticket escalati, con storico conversazione e info utente. Possibilità di chiudere/assegnare ticket.
•	Reportistica & Contabilità: Dashboard analitica con grafici personalizzabili. Report esportabili (CSV/Excel) su ricavi, utilizzo, stato PB, etc. Report pagamenti Commercianti (da saldare, saldati).
•	Gestione Commercianti: CRUD (Create, Read, Update, Delete) per i profili dei commercianti (nome, contatto, commissione). Link alle loro stazioni.
•	Gestione Contenuti: Editor per FAQ, Termini e Condizioni, Privacy Policy (che appaiono in app e sul sito).
•	Gestione Ruoli e Permessi: Tabella ruoli (Admin, Power User, Manutentore, Servizio Clienti, Commerciante). Dettaglio ruolo: elenco permessi associati (es. CAN_VIEW_EARNINGS, CAN_BLOCK_USER). Assegnazione ruoli agli utenti admin.
•	Configurazione Sistema: Parametri globali configurabili (es. costo per 30 min, max giornaliero, costo PB non restituito, tariffe).
5.3. Portale Commercianti "VoltGo!" (Web)
•	Dashboard Principale:
o	Statistiche Chiave (per le sue stazioni): Noleggi totali, Ricavo generato, Commissioni stimate.
o	Grafici Andamento: Noleggi e Ricavi per le sue stazioni.
o	Mappa Stazioni del Commerciante: Solo le sue stazioni con stato e disponibilità.
•	Le Mie Stazioni: Tabella delle stazioni associate al commerciante. Dettaglio stazione cliccabile (dati anagrafici, stato operativo, disponibilità PB).
•	Storico Noleggi: Elenco dei noleggi avvenuti nelle sue stazioni, con filtri.
•	Report Guadagni: Tabella con guadagni periodici (settimanali/mensili) e stato di pagamento delle commissioni. Possibilità di scaricare report finanziari.
•	Profilo Commerciante: Informazioni di contatto, dati anagrafici.
