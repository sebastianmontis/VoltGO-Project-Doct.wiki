06. Requisiti Non Funzionali
Questi requisiti definiscono la "qualità" del sistema e sono cruciali tanto quanto le funzionalità.
6.1. Sicurezza
•	Autenticazione:
o	Utenti App: JWT (JSON Web Tokens) con access token a breve scadenza e refresh token a più lunga scadenza. OAuth 2.0. Autenticazione a due fattori (2FA) via OTP per login/operazioni critiche.
o	Pannelli Web: JWT e/o sessioni sicure. Implementazione di SSO (Single Sign-On) se si integra con sistemi aziendali.
•	Autorizzazione: RBAC (Role-Based Access Control) basato sui ruoli (admin_roles, admin_permissions, role_permissions nel DB) per tutti gli accessi API e UI.
•	Crittografia:
o	Dati in Transito (in volo): Tutte le comunicazioni API via HTTPS/TLS 1.2+ (obbligatorio). MQTT via TLS per le stazioni.
o	Dati a Riposo (nel database): Crittografia dei dischi del database (gestita da Cloud SQL). Crittografia dei dati sensibili (es. email/telefono in DB) se richiesto da compliance (es. tramite hashing o crittografia simmetrica per dati critici non necessari per query dirette). Password utente sempre hashed con algoritmi robusti (es. bcrypt).
•	Pagamenti: Conformità PCI DSS tramite l'uso esclusivo di Gateway di Pagamento certificati (es. Stripe) che gestiscono direttamente i dati delle carte. I nostri server non toccheranno mai i dati completi della carta. Utilizzo di Webhooks con firme per verificare l'autenticità.
•	API Security: Rate limiting per prevenire attacchi di forza bruta, validazione rigorosa degli input per prevenire injection (SQL, XSS), gestione centralizzata degli errori per evitare di esporre dettagli interni.
•	Monitoraggio Sicurezza: Logging degli accessi e delle azioni amministrative. SIEM (Security Information and Event Management) per rilevare anomalie.
•	Backup e Ripristino: Strategie di backup regolari e testati per il database e i file, con capacità di ripristino rapido.
6.2. Scalabilità
•	Architettura a Microservizi: Già prevista, permette di scalare ogni servizio indipendentemente.
•	Stateless Services: I microservizi saranno progettati per essere stateless (non mantengono stato di sessione, usano token), facilitando lo scaling orizzontale.
•	Scalabilità Orizzontale: Capacità di aggiungere più istanze di un microservizio per gestire l'aumento del carico (es. più pod su GKE, più istanze su Cloud Run).
•	Database Scalability:
o	Cloud SQL: Managed service di PostgreSQL che offre opzioni di scaling e replica (read replicas).
o	Sharding/Partitioning: Se il volume di dati diventa estremo, potremmo partizionare tabelle o frammentare il database (da valutare in fase avanzata).
•	Coda di Messaggi: Utilizzo di Cloud Pub/Sub per gestire i picchi di traffico e la comunicazione asincrona, evitando colli di bottiglia.
•	Caching: Utilizzo di Redis per cache distribuite (es. dati frequentemente richiesti sulle stazioni, sessioni JWT).
6.3. Performance
•	Tempi di Risposta API:
o	Operazioni critiche (inizio/fine noleggio, login): < 500 ms.
o	Altre operazioni (recupero liste, dettagli): < 1000 ms.
•	Latenza App Mobile: Interfaccia fluida e reattiva, caricamento veloce delle mappe e dei dati.
•	Ottimizzazione Query Database: Indicizzazione appropriata delle tabelle, ottimizzazione delle query.
•	CDN (Content Delivery Network): Per servire contenuti statici (immagini, file JS/CSS) da server vicini agli utenti.
6.4. Affidabilità e Resilienza
•	Alta Disponibilità (HA): Deploy su più zone di disponibilità (Availability Zones) in GCP per resistere a guasti regionali. Cloud SQL supporta HA.
•	Tolleranza ai Guasti: Progettazione dei microservizi per essere resilienti a guasti di singoli componenti. Circuit breakers, retry mechanisms.
•	Backup e Disaster Recovery: Piani dettagliati per il ripristino del servizio in caso di eventi catastrofici, con obiettivi RTO (Recovery Time Objective) e RPO (Recovery Point Objective) definiti.
•	Monitoraggio e Alerting: Sistemi proattivi per rilevare problemi prima che impattino gli utenti (vedi Sezione 7.4).
6.5. Manutenibilità
•	Codice Pulito e Modulare: Aderenza a standard di codifica, commenti e documentazione del codice.
•	Logging Strutturato: Log dettagliati ma leggibili per facilitare il debugging.
•	Aggiornabilità: Architettura che consente aggiornamenti senza downtime o con downtime minimi.
•	Internazionalizzazione (i18n) e Localizzazione (l10n): Il sistema è progettato per supportare più lingue. Questo include la gestione di stringhe tradotte nel frontend (App e Web), l'invio di notifiche e risposte del chatbot nella lingua preferita dall'utente, e la possibilità di gestire contenuti dinamici multilingue nel database.
