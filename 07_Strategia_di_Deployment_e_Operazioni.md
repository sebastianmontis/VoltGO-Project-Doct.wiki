07. Strategia di Deployment e Operazioni
Questa sezione copre come il software verrà costruito, testato, rilasciato e gestito nell'ambiente di produzione.
7.1. Ambienti di Sviluppo
•	Development (Dev): Ambiente locale per ogni sviluppatore (IDE, Docker Compose per servizi locali).
•	Staging: Ambiente che replica fedelmente la produzione. Usato per test di integrazione, performance e UAT (User Acceptance Testing).
•	Production (Prod): L'ambiente live a cui accedono gli utenti finali.
7.2. Pipeline CI/CD (Continuous Integration / Continuous Delivery)
•	Strumenti: GitHub Actions / GitLab CI/CD / Google Cloud Build.
•	Fasi per ogni Microservizio/App:
1.	Commit Code: Gli sviluppatori inviano il codice al repository Git.
2.	Continuous Integration:
	Build: Compilazione del codice (se necessario, es. Flutter).
	Test: Esecuzione automatica di Unit Tests e Integration Tests.
	Linting/Static Analysis: Verifica della qualità del codice.
	Container Build: Creazione/aggiornamento dell'immagine Docker del microservizio.
	Image Push: Caricamento dell'immagine Docker in un Container Registry (es. Google Container Registry).
3.	Continuous Delivery/Deployment:
	Deploy to Staging: Dopo test CI superati, deploy automatico sul server di staging.
	Manual QA/UAT on Staging: Test manuali e accettazione utente.
	Approval Gate: Richiede un'approvazione manuale per il deploy in produzione.
	Deploy to Production: Deploy automatizzato in produzione (strategie come Blue/Green o Canary Deployments per ridurre i rischi).
7.3. Strategie di Rilascio
•	Rolling Updates: Nuove versioni rilasciate gradualmente, sostituendo le vecchie istanze una alla volta.
•	Blue/Green Deployment: Mantenere due ambienti identici ("Blue" e "Green"). La nuova versione viene deployata su "Green", testata, e poi il traffico viene switchato da "Blue" a "Green".
•	Canary Deployment: Rilascio graduale della nuova versione a un piccolo sottoinsieme di utenti prima dell'implementazione completa.
7.4. Monitoraggio e Allertistica
•	Metrics Collection: Raccolta di metriche di performance (CPU, RAM, latenza, errori API) da tutti i servizi e l'infrastruttura.
o	Strumenti: Google Cloud Monitoring (Stackdriver), Prometheus.
•	Logging: Raccolta centralizzata di tutti i log delle applicazioni e dell'infrastruttura.
o	Strumenti: Google Cloud Logging (Stackdriver Logging).
•	Distributed Tracing: Tracciabilità delle richieste attraverso i vari microservizi per individuare colli di bottiglia.
o	Strumenti: Google Cloud Trace, OpenTelemetry.
•	Alerting: Configurazione di alert basati su soglie (es. latenza elevata, errori 5xx, CPU alta) che notificano il team operativo (via email, SMS, PagerDuty).
o	Strumenti: Google Cloud Alerting, Grafana Alerts.
•	Dashboard: Creazione di dashboard visive per monitorare lo stato del sistema in tempo reale.
o	Strumenti: Google Cloud Monitoring Dashboards, Grafana.
