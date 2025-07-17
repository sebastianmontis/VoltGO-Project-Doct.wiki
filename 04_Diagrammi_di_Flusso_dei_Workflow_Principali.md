04. Diagrammi di Flusso dei Workflow Principali
Descrivono le sequenze di interazione tra i componenti del sistema.
4.1. Workflow: Inizio Noleggio (Utente Loggato)
1.	Utente (App): Scansiona QR Code della Stazione.
2.	App: Invia richiesta di start_rental a RentalService (API: POST /rentals/start) con userId e stationId.
3.	RentalService:
o	Verifica userId con UserService.
o	Controlla disponibilità e stato di stationId con StationService.
o	Seleziona un powerBankId disponibile dalla stazione.
o	Crea un record rental nel DB con stato PENDING.
o	Invia comando a StationService (API: POST /stations/{stationId}/unlock-slot) per sbloccare lo slot.
4.	StationService: Inoltra il comando di sblocco alla Stazione Fisica.
5.	Stazione Fisica: Sblocca lo slot e rilascia il Power Bank.
6.	Stazione Fisica: Conferma il rilascio del Power Bank a StationService (API: POST /stations/{stationId}/report-status o specifico POST /stations/{stationId}/powerbanks/{powerBankId}/status).
7.	StationService:
o	Aggiorna lo stato di powerBank e station nel proprio DB.
o	Notifica RentalService che il Power Bank è stato rilasciato.
8.	RentalService:
o	Aggiorna lo stato del rental a ACTIVE nel DB.
o	Notifica NotificationService (API: POST /notifications/send/push) per inviare una notifica push "Noleggio Avviato" all'Utente.
o	Invia conferma di successo e dettagli del noleggio (rentalId, powerBankId, startTime) all'App Utente.
4.2. Workflow: Fine Noleggio (Utente Loggato/Contactless)
1.	Utente: Inserisce il Power Bank in uno slot libero della Stazione Fisica.
2.	Stazione Fisica: Blocca il Power Bank nello slot e rileva il powerBankId.
3.	Stazione Fisica: Invia notifica di "Power Bank inserito" a StationService (API: POST /stations/{stationId}/report-status o specifico POST /stations/{stationId}/powerbanks/{powerBankId}/status).
4.	StationService:
o	Aggiorna lo stato di powerBank (a CHARGING o AVAILABLE) e station nel proprio DB.
o	Notifica RentalService che il Power Bank è stato restituito e fornisce powerBankId e endStationId.
5.	RentalService:
o	Identifica il rentalId attivo per quel powerBankId e userId (se presente).
o	Calcola la duration_minutes e il final_cost in base al tempo di noleggio e alla tariffa.
o	Comunica a PaymentService (API: POST /payments/capture) di addebitare l'importo (o di catturare l'autorizzazione precedente, o di annullarla se il costo è zero).
6.	PaymentService: Interagisce con il Gateway di Pagamenti (es. Stripe) per la transazione finale.
7.	Gateway di Pagamenti: Risponde con l'esito della transazione a PaymentService.
8.	PaymentService: Notifica l'esito della transazione a RentalService.
9.	RentalService:
o	Aggiorna lo stato del rental a COMPLETED nel DB, includendo endTime, durationMinutes, finalCost e transactionId.
o	Notifica NotificationService (API: POST /notifications/send/email, POST /notifications/send/push) per inviare un riepilogo del noleggio all'Utente.
10.	App Utente: (se aperta) riceve un aggiornamento dello stato del noleggio.
4.3. Workflow: Noleggio Contactless (con Pre-Autorizzazione)
1.	Utente: Avvicina carta di pagamento o dispositivo NFC alla Stazione Fisica.
2.	Stazione Fisica: Inoltra i dati della carta (già tokenizzati dal chip/NFC) e la richiesta di noleggio a PaymentService (API: POST /payments/pre-authorize).
3.	PaymentService: Richiede al Gateway di Pagamenti una pre-autorizzazione di un importo fisso (es. 25.00€) sulla carta.
4.	Gateway di Pagamenti: Risponde con l'esito della pre-autorizzazione a PaymentService.
5.	PaymentService: Notifica l'esito della pre-autorizzazione alla Stazione Fisica.
6.	Stazione Fisica: Se la pre-autorizzazione ha successo, sblocca uno slot Power Bank.
7.	Utente: Preleva il Power Bank.
8.	Stazione Fisica: Notifica StationService (API: POST /stations/{stationId}/report-status) il rilascio del Power Bank.
9.	StationService: Inoltra l'evento a RentalService.
10.	RentalService: Crea un record rental con is_contactless=true e salva l'pre_auth_transaction_id per riferimento futuro.
11.	Alla restituzione: Il flusso prosegue come nel "Workflow: Fine Noleggio", ma il RentalService utilizzerà il pre_auth_transaction_id per chiamare PaymentService (/payments/capture) con l'importo dovuto, o PaymentService (/payments/void-authorization) se il costo finale è zero o nullo.
4.4. Workflow: Registrazione Utente e Verifica OTP
1.	Utente (App): Sulla schermata di Registrazione, inserisce Email, Numero di Telefono, Password e accetta T&C.
2.	App: Invia richiesta di registrazione a UserService (API: POST /users/register).
3.	UserService:
o	Valida i dati in ingresso (formato, unicità di email/telefono).
o	Genera un hash sicuro della password.
o	Crea un record utente nel DB con status = 'PENDING_VERIFICATION' e is_phone_verified = FALSE.
o	Genera un codice OTP (es. 6 cifre numeriche) e lo associa temporaneamente all'utente (con scadenza).
o	Invia richiesta a NotificationService (API: POST /notifications/send/sms) con il numero di telefono dell'utente e il messaggio contenente l'OTP.
4.	NotificationService: Inoltra l'SMS al provider esterno (es. Twilio).
5.	App: Visualizza la schermata "Inserisci Codice OTP", in attesa dell'input dell'utente.
6.	Utente: Riceve l'SMS con l'OTP e inserisce il codice nell'App.
7.	App: Invia richiesta di verifica OTP a UserService (API: POST /users/verify-otp) con userId o phoneNumber e il codice OTP fornito.
8.	UserService:
o	Verifica che l'OTP fornito corrisponda a quello generato e che non sia scaduto.
o	Se l'OTP è valido:
	Aggiorna lo status dell'utente nel DB a ACTIVE e imposta is_phone_verified = TRUE.
	Genera un token di autenticazione (JWT) per l'utente.
	Invia conferma di successo e il token JWT all'App.
o	Se l'OTP non è valido/scaduto: restituisce un errore (es. 400 Bad Request) all'App.
9.	App:
o	In caso di successo: memorizza il token e naviga alla Schermata Principale (Mappa).
o	In caso di errore: mostra un messaggio all'utente e permette di ritentare o richiedere un nuovo OTP.
4.5. Workflow: Richiesta Supporto Chat (IA & Escalation Umana)
1.	Utente (App): Naviga alla sezione "Supporto" e digita/invia un messaggio.
2.	App: Invia il messaggio a AISupportService (API: POST /ai-support/chat/send-message).
3.	AISupportService:
o	Registra il messaggio in entrata nella tabella support_messages.
o	Inoltra il testo del messaggio al Motore IA Esterno (es. Google Dialogflow).
o	Riceve la risposta dal Motore IA, che include il testo della risposta e un flag requiresHumanIntervention (basato sulla confidenza o intenzioni riconosciute).
o	Registra la risposta dell'IA nella tabella support_messages.
o	Invia la risposta dell'IA all'App.
4.	App: Visualizza la risposta del chatbot all'Utente.
5.	(Scenario 1: Chatbot gestisce): Se requiresHumanIntervention è FALSE, il chatbot continua la conversazione in autonomia con i messaggi successivi dell'Utente.
6.	(Scenario 2: Escalation Umana - Iniziata dall'IA): Se requiresHumanIntervention è TRUE (o la logica interna di AISupportService decide che l'IA non può risolvere):
o	AISupportService crea un nuovo support_ticket nel DB con status = 'OPEN'.
o	AISupportService può notificare (es. via NotificationService) il team di supporto che c'è un nuovo ticket aperto.
7.	(Scenario 3: Escalation Umana - Iniziata dall'Utente): Se l'Utente clicca su un pulsante "Parla con un Operatore" nell'App:
o	App: Invia una richiesta a AISupportService (API: POST /ai-support/chat/escalate-to-human).
o	AISupportService: Crea un support_ticket (se non già esistente per quella conversazione) con status = 'OPEN' e notifica il team di supporto.
8.	Operatore Supporto (Pannello Admin):
o	Accede alla sezione "Supporto Clienti" nel Pannello Admin (tramite AdminService API: GET /admin/support-tickets).
o	Vede il nuovo ticket con status = 'OPEN'.
o	Seleziona il ticket, lo assegna a sé (API: PUT /admin/tickets/{ticketId}) e accede allo storico della conversazione (API: GET /ai-support/chat/history/{conversationId}).
o	Inizia a rispondere direttamente all'Utente tramite l'interfaccia di chat del Pannello Admin (messaggi inviati via AISupportService che li registra come sender_type = 'HUMAN_OPERATOR').
9.	Utente (App): Riceve le risposte dall'Operatore in tempo reale nella stessa interfaccia di chat.
10.	Operatore: Chiude il ticket (API: PUT /admin/tickets/{ticketId} con status = 'CLOSED') quando il problema è risolto.
4.6. Workflow: Gestione Power Bank Guasto/Smarrimento (Admin)
1.	Amministratore (Pannello Admin): Naviga alla sezione "Gestione Power Bank".
2.	Amministratore: Identifica un Power Bank problematico (es. tramite un report automatico di guasti, un feedback di un utente, o un'ispezione fisica).
3.	Amministratore: Seleziona il Power Bank e sceglie l'azione "Marca come Guasto" o "Marca come Smarrito".
4.	Pannello Admin: Invia la richiesta a AdminService (API: PUT /admin/powerbanks/{powerBankId}) con il powerBankId e il nuovo status (es. 'FAULTY' o 'LOST').
5.	AdminService:
o	Verifica le autorizzazioni dell'Amministratore.
o	Aggiorna lo stato del power_bank nel DB a FAULTY o LOST.
o	Se il Power Bank era in una stazione: Invia un comando a StationService per:
	Rimuovere il Power Bank dallo slot logico.
	Marcare lo slot come vuoto o non disponibile.
	(Opzionale) Inviare un comando alla Stazione Fisica per rilasciare il Power Bank se deve essere rimosso fisicamente.
o	Registra l'azione e l'Amministratore responsabile nei log di audit.
o	(Opzionale) Se un PB è marcato come smarrito mentre era in noleggio, potrebbe attivare una notifica all'utente o una politica di addebito speciale (questa logica sarebbe in RentalService con un webhook).
o	Invia conferma di successo al Pannello Admin.
6.	Pannello Admin: Mostra conferma dell'aggiornamento dello stato. Il Power Bank non sarà più disponibile per il noleggio e apparirà con il nuovo stato nei report.
