01. Architettura Generale del Sistema
01.1. Panoramica dei Microservizi
Il sistema "VoltGo!" è basato su un'architettura a microservizi, che garantisce modularità, scalabilità e resilienza. Ogni servizio è autonomo e comunica tramite API RESTful (sincrone) o code di messaggi (asincrone).
+------------------+     +------------------+     +------------------+
|   App Mobile     |     |   Pannello Admin |     | Portale Commerc. |
| (Flutter)        |     | (React)          |     | (React)          |
+--------+---------+     +--------+---------+     +--------+---------+
         |                          |                          |
         | (HTTPS/REST)             | (HTTPS/REST)             | (HTTPS/REST)
         V                          V                          V
+---------------------------------------------------------------------+
|                     API Gateway / Load Balancer                     |
+---------------------------------------------------------------------+
         |
         | (HTTPS/REST)
         V
+------------------+  +------------------+  +------------------+  +------------------+
|  UserService     |  |  RentalService   |  |  StationService  |  |  PaymentService  |
|  (Gestione Utenti)|  |  (Gestione Noleggi)|  |  (Gestione Stazioni)|  |  (Gestione Pagam.) |
+--------+---------+  +--------+---------+  +--------+---------+  +--------+---------+
         |                      |                      |                      |
         |                      |                      |                      | (API Gateway Esterno)
         V                      V                      V                      V
+------------------+  +------------------+  +------------------+  +------------------+
| NotificationSvc  |  | AISupportService |  | AnalyticsService |  | AdminService     |
| (Invio Com.)     |  | (Chatbot/Supporto)|  | (Reportistica)   |  | (API Admin)      |
+--------+---------+  +--------+---------+  +--------+---------+  +--------+---------+
         |                      |                      |                      |
         | (Pub/Sub)            |                      |                      |
         V                      V                      V                      V
+-------------------------------------------------------------------------------------+
|                                 Database PostgreSQL                                 |
|                         (Cloud SQL - Schemi/Tabelle Separate)                       |
+-------------------------------------------------------------------------------------+
         ^
         |
+------------------+
|  MerchantService |
|  (API Commerc.)  |
+------------------+
01.2. Flussi di Comunicazione
•	Sincrona (REST/HTTPS): Per operazioni che richiedono una risposta immediata (es. login, avvio noleggio, recupero dati). Utilizzata tra App/Pannelli e Microservizi, e tra Microservizi per query dirette.
•	Asincrona (Pub/Sub): Per eventi che non richiedono una risposta immediata o che devono notificare più servizi (es. stato Power Bank, eventi di stazione, notifiche push). Utilizzata per disaccoppiare i servizi e migliorare la resilienza.
•	Comunicazione Stazione-Backend: MQTT/HTTPS per heartbeat, aggiornamenti stato slot/PB, e comandi.
