08. Sistemi Complementari (Evoluzione Futura)
Questi sistemi non sono strettamente necessari per l'MVP iniziale, ma rappresentano un'espansione strategica per analytics avanzati, gestione delle relazioni e ottimizzazione operativa.
8.1. Data Warehousing / Business Intelligence (DW/BI)
•	Obiettivo: Consolidare dati da tutti i microservizi (e fonti esterne) in un formato ottimizzato per l'analisi storica, la reportistica complessa e l'Intelligenza Artificiale/Machine Learning, senza impattare le performance del DB transazionale.
•	Componenti Chiave:
o	ETL (Extract, Transform, Load) Pipelines: Processi asincroni (es. con Cloud Functions, Dataflow) che estraggono dati dai database dei microservizi, li trasformano (pulizia, aggregazione, anonimizzazione) e li caricano nel Data Warehouse.
o	Data Warehouse: Soluzione scalabile per l'archiviazione di grandi volumi di dati strutturati e semi-strutturati (es. Google BigQuery).
o	Strumenti di BI: Dashboard e report interattivi per analisti e decision-makers (es. Looker Studio, Tableau).
•	Integrazione:
o	I microservizi originali continuano a gestire le operazioni transazionali.
o	AnalyticsService potrebbe, a termine, attingere dati prioritariamente dal DW per report complessi e storici.
o	Eventi significativi dai microservizi potrebbero essere inviati al DW via Pub/Sub per aggiornamenti quasi in tempo reale.
8.2. Sistema di Gestione delle Relazioni con i Clienti (CRM)
•	Obiettivo: Centralizzare tutte le interazioni con gli utenti per migliorare il servizio clienti, personalizzare le comunicazioni e ottimizzare le campagne di marketing.
•	Componenti Chiave:
o	Piattaforma CRM commerciale (es. Salesforce, HubSpot, Zoho CRM) o soluzione custom leggera.
o	Moduli per gestione contatti, storico interazioni, gestione campagne, pipeline di vendita (per accordi con commercianti).
•	Integrazione:
o	UserService: Invia dati anagrafici utente e aggiornamenti (es. stato account) al CRM.
o	RentalService: Invia dati su noleggi completati/critici al CRM per storico attività utente.
o	PaymentService: Invia storico transazioni al CRM.
o	NotificationService: Potrebbe inviare metriche di apertura/click delle comunicazioni marketing al CRM.
o	AISupportService: I ticket di supporto potrebbero essere sincronizzati con il CRM per una visione completa del cliente.
8.3. Sistema di Gestione degli Asset (EAM/CMMS)
•	Obiettivo: Ottimizzare la gestione del ciclo di vita delle stazioni e dei power bank, la pianificazione della manutenzione, il tracciamento dei guasti e l'inventario fisico.
•	Componenti Chiave:
o	Software EAM (Enterprise Asset Management) o CMMS (Computerized Maintenance Management System) commerciale o modulo custom.
o	Moduli per inventario asset, ordini di lavoro, pianificazione manutenzione (preventiva/predittiva), gestione ricambi.
•	Integrazione:
o	StationService: Sincronizza stato e telemetria delle stazioni (es. errori hardware, consumi) con l'EAM.
o	PowerBankService (parte di StationService o standalone): Sincronizza lo stato dei power bank (es. guasto rilevato, bassa batteria persistente, storico ricariche) con l'EAM.
o	AdminService: Potrebbe esporre interfacce per la creazione di ordini di lavoro nell'EAM o visualizzare lo stato di manutenzione degli asset.
o	Il sistema EAM potrebbe a sua volta inviare eventi/alert ai canali di NotificationService o AdminService in caso di anomalie gravi.
