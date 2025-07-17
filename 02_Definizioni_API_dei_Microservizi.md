02. Definizioni API dei Microservizi
Ogni microservizio espone un set di API RESTful. Le risposte includono sempre un codice di stato HTTP (200 OK, 201 Created, 202 Accepted, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Internal Server Error).
2.1. UserService (Gestione Utenti)
•	[POST] /users/register: Registrazione nuovo utente.
o	Richiesta: email, phone_number, password, first_name, last_name.
o	Risposta: userId, message.
•	[POST] /users/login: Autenticazione utente.
o	Richiesta: email_or_phone, password.
o	Risposta: userId, accessToken, refreshToken.
•	[POST] /users/verify-otp: Verifica OTP per registrazione/reset password.
o	Richiesta: userId (o phoneNumber), otp_code.
o	Risposta: message, accessToken (se login dopo verifica).
•	[POST] /users/request-password-reset: Richiesta reset password.
o	Richiesta: email_or_phone.
o	Risposta: message.
•	[POST] /users/reset-password: Esecuzione reset password.
o	Richiesta: token, new_password.
o	Risposta: message.
•	[GET] /users/{userId}: Ottieni profilo utente.
o	Risposta: Dettagli utente (es. email, phone_number, first_name, last_name, status).
•	[PUT] /users/{userId}: Aggiorna profilo utente.
o	Richiesta: Campi da aggiornare.
o	Risposta: Dettagli utente aggiornati.
•	[POST] /users/{userId}/payment-methods: Aggiungi metodo di pagamento.
o	Richiesta: paymentMethodToken (dal Gateway).
o	Risposta: paymentMethodId, cardBrand, lastFourDigits.
•	[GET] /users/{userId}/payment-methods: Ottieni metodi di pagamento.
o	Risposta: Lista di metodi di pagamento.
•	[DELETE] /users/{userId}/payment-methods/{paymentMethodId}: Rimuovi metodo di pagamento.
o	Risposta: message.
2.2. RentalService (Gestione Noleggi)
•	[POST] /rentals/start: Avvia un nuovo noleggio.
o	Richiesta: userId (o contactlessToken), stationId, powerBankId (se selezionato dall'utente), paymentMethodId (se applicabile).
o	Risposta: rentalId, powerBankId, startTime, estimatedCost.
•	[POST] /rentals/end: Termina un noleggio (chiamato internamente da StationService).
o	Richiesta: powerBankId, endStationId.
o	Risposta: rentalId, endTime, durationMinutes, finalCost, transactionId.
•	[GET] /rentals/{rentalId}: Ottieni dettagli di un noleggio specifico.
o	Risposta: Dettagli del noleggio.
•	[GET] /users/{userId}/rentals: Ottieni storico noleggi di un utente.
o	Risposta: Lista di noleggi.
•	[GET] /rentals/active: Ottieni noleggi attualmente attivi.
o	Risposta: Lista di noleggi attivi.
2.3. StationService (Gestione Stazioni)
•	[GET] /stations: Ottieni elenco di stazioni disponibili.
o	Parametri Query: latitude, longitude, radius, availablePowerBanks (minimo), availableSlots (minimo).
o	Risposta: Lista di stazioni con dettagli (nome, indirizzo, lat/lon, slot totali, PB disponibili, slot liberi).
•	[GET] /stations/{stationId}: Ottieni dettagli di una stazione specifica.
o	Risposta: Dettagli stazione con elenco di power bank e slot.
•	[POST] /stations/{stationId}/report-status: La stazione invia il suo stato (heartbeat).
o	Richiesta: status (es. 'ACTIVE', 'IN_MAINTENANCE'), powerBankStatuses (lista di {slotNumber, powerBankId, batteryLevel, status}).
o	Risposta: message, commands (es. { "action": "UNLOCK_SLOT", "slotNumber": 3 }).
•	[POST] /stations/{stationId}/unlock-slot: Sblocca uno slot specifico.
o	Richiesta: slotNumber, rentalId.
o	Risposta: message.
•	[POST] /stations/{stationId}/powerbanks/{powerBankId}/status: La stazione aggiorna lo stato di un power bank specifico.
o	Richiesta: status (es. 'INSERTED', 'REMOVED'), batteryLevel.
o	Risposta: message.
2.4. PaymentService (Gestione Pagamenti)
•	[POST] /payments/pre-authorize: Pre-autorizza un importo.
o	Richiesta: userId (o contactlessToken), paymentMethodToken, amount, currency, rentalId.
o	Risposta: transactionId, status.
•	[POST] /payments/capture: Cattura un pagamento pre-autorizzato.
o	Richiesta: transactionId, amount, currency.
o	Risposta: transactionId, status, capturedAmount.
•	[POST] /payments/void-authorization: Annulla una pre-autorizzazione.
o	Richiesta: transactionId.
o	Risposta: transactionId, status.
•	[POST] /payments/refund: Esegue un rimborso.
o	Richiesta: transactionId, amount (opzionale), currency, reason.
o	Risposta: refundId, transactionId, status, refundedAmount.
•	[GET] /payments/transactions/{transactionId}: Ottiene dettagli di una transazione.
o	Risposta: Dettagli transazione.
2.5. NotificationService (Servizio Notifiche)
•	[POST] /notifications/send/sms: Invia un SMS.
o	Richiesta: recipientPhoneNumber, message, notificationType, relatedEntityId.
o	Risposta: notificationId, status.
•	[POST] /notifications/send/email: Invia un'email.
o	Richiesta: recipientEmail, subject, bodyHtml, bodyText, notificationType, relatedEntityId.
o	Risposta: notificationId, status.
•	[POST] /notifications/send/push: Invia una notifica push.
o	Richiesta: userId, title, body, data (payload JSON), notificationType, relatedEntityId.
o	Risposta: notificationId, status.
•	[GET] /users/{userId}/notifications: Ottiene storico notifiche per un utente.
o	Risposta: Lista di notifiche.
2.6. AISupportService (Servizio di Supporto IA/Chatbot)
•	[POST] /ai-support/chat/send-message: Invia messaggio al chatbot.
o	Richiesta: userId, message, conversationId (opzionale), channel.
o	Risposta: conversationId, aiResponse, requiresHumanIntervention, suggestedActions.
•	[POST] /ai-support/chat/escalate-to-human: Richiede intervento umano.
o	Richiesta: userId, conversationId, reason.
o	Risposta: ticketId, message.
•	[GET] /ai-support/chat/history/{conversationId}: Ottiene storico conversazione.
o	Risposta: Dettagli conversazione con lista messaggi.
•	[GET] /ai-support/tickets: Ottiene lista ticket di supporto (per operatori).
o	Risposta: Lista di ticket.
•	[PUT] /ai-support/tickets/{ticketId}: Aggiorna stato ticket.
o	Richiesta: status, assignedTo, notes.
o	Risposta: Oggetto Ticket aggiornato.
2.7. AnalyticsService / ReportingService (Servizio di Analisi e Reportistica)
•	[GET] /analytics/summary/global: Riepilogo globale per amministratori.
o	Parametri Query: period, startDate, endDate.
o	Risposta: totalRentals, totalRevenue, avgRentalDuration, etc.
•	[GET] /analytics/trends/rentals: Andamento noleggi nel tempo.
o	Parametri Query: interval, startDate, endDate.
o	Risposta: Lista di oggetti { timestamp, rentalsCount }.
•	[GET] /analytics/stations/performance: Performance delle stazioni.
o	Parametri Query: period, limit, offset, sortBy.
o	Risposta: Lista di oggetti { stationId, name, totalRentals, totalRevenue, avgUtilization }.
•	[GET] /analytics/merchant/{merchantId}/summary: Riepilogo per commerciante.
o	Parametri Query: period, startDate, endDate.
o	Risposta: totalRentals, totalRevenueGenerated, estimatedCommission, etc.
•	[GET] /analytics/merchant/{merchantId}/station-details: Dettagli stazioni del commerciante.
o	Risposta: Lista di oggetti { stationId, name, totalRentals, totalRevenue, avgUtilization }.
2.8. AdminService (Servizio Amministrazione)
•	[GET] /admin/dashboard-summary: Dati per dashboard admin.
•	[GET] /admin/users: Elenco utenti con filtri.
•	[GET] /admin/users/{userId}: Dettagli utente completi.
•	[PUT] /admin/users/{userId}/status: Aggiorna stato utente (blocca/sblocca).
•	[GET] /admin/stations: Elenco stazioni con filtri.
•	[POST] /admin/stations: Crea nuova stazione.
•	[PUT] /admin/stations/{stationId}: Modifica dettagli stazione.
•	[DELETE] /admin/stations/{stationId}: Rimuovi stazione.
•	[GET] /admin/powerbanks: Inventario power bank con filtri.
•	[POST] /admin/powerbanks: Aggiungi nuovo power bank.
•	[PUT] /admin/powerbanks/{powerBankId}: Aggiorna stato power bank (admin).
•	[GET] /admin/rentals: Elenco noleggi con filtri.
•	[POST] /admin/rentals/{rentalId}/force-end: Forza fine noleggio.
•	[POST] /admin/payments/refund: Esegui rimborso (admin).
•	[GET] /admin/transactions: Elenco transazioni con filtri.
•	[GET] /admin/roles & [POST/PUT/DELETE] /admin/roles/{roleId}: Gestione ruoli e permessi.
•	[GET] /admin/merchants & [POST/PUT/DELETE] /admin/merchants/{merchantId}: Gestione commercianti.
2.9. MerchantService (Servizio Commercianti)
•	[GET] /merchant/dashboard-summary: Dati per dashboard commerciante.
•	[GET] /merchant/stations: Elenco stazioni del commerciante.
•	[GET] /merchant/stations/{stationId}: Dettagli stazione specifica del commerciante.
•	[GET] /merchant/rentals: Storico noleggi del commerciante.
•	[GET] /merchant/earnings: Report guadagni dettagliato.
