# Release Notes

## 2.0.1 — 2026-12-09

Release di manutenzione della linea GovPay 3.10: metadati Spring Batch persistenti, schemi presi da upstream, osservabilità, supporto SQL Server nell'immagine Docker e aggiornamento delle dipendenze.

### Aggiornamenti dipendenze
- `govpay-bom` aggiornato a **2.0.6** (parent BOM): Spring Boot **4.1.3**, Spring Framework **7.0.11**, Spring Security **7.1.3**, Hibernate **7.4.17**, Logback **1.6.8**, Swagger v3 2.2.56, Swagger UI 5.36.0. Richiede Maven 3.8.1 o successivo.
- `govpay-common` aggiornato a **2.0.5**.
- Immagini Docker con runtime **JDK 25** (`eclipse-temurin:25-jre-alpine`); il target di compilazione resta Java 21.

### Batch
- I metadati di Spring Batch sono **persistiti su database**: l'auto-configuration di `govpay-common` sostituisce il `ResourcelessJobRepository` di Spring Boot 4 con un `JobRepository` JDBC. Diventano effettivi la guardia anti-concorrenza fra nodi, `govpay.batch.stale-threshold-minutes`, gli endpoint di console del controller e lo svecchiamento.
- Tolto il `RunIdIncrementer` dal job: con Spring Batch 6 faceva perdere i parametri `ClusterID`, `TriggerType` e `CorrelationID` (link-it/govpay-common#39).
- Nuova proprietà `govpay.batch.enabled` (default `true`, nel container `GOVPAY_BATCH_ENABLED`): con `false` lo scheduler interno non avvia il job, mentre `/run` e il profilo cron restano disponibili.
- Controller REST allineato alle funzionalità comuni di `AbstractBatchController` (nome e descrizione del batch); rimosso `MaggioliJppaBatchScheduler`.

### Database
- Isolamento delle transazioni **READ_COMMITTED** nel pool Hikari, come il core GovPay (#35).
- Tabella `jppa_notifiche` e nomi delle entità in **minuscolo**, come le tabelle di GovPay.
- Date senza fuso orario (`data_ultima_rt`, `data_msg_ricevuta`) lette e scritte in **ora locale** (`hibernate.type.preferred_instant_jdbc_type=TIMESTAMP`).
- Schemi dei metadati Spring Batch presi **verbatim da `spring-batch-core`** (`/opt/sql/spring-batch`, con l'albero `migration/**`) al posto delle copie mantenute nel repository; sequence del job instance allineata a Spring Batch 6 (`BATCH_JOB_INSTANCE_SEQ`).
- Svecchiamento dei metadati Spring Batch fornito da `govpay-common` in `/opt/sql/cleanup`: `spring-batch-cleanup.sh -d <data>` (con `-n` stampa il SQL senza eseguirlo). Rimossi gli `spring-batch-cleanup.sql` per vendor con retention fissa di 90 giorni.

### Osservabilità e logging
- Endpoint Actuator `/actuator/health` e `/actuator/prometheus` (#13), con tag `application=govpay-maggioli-jppa-batch`; porta dedicata con `management.server.port` / `MANAGEMENT_SERVER_PORT`.
- **Transaction ID** e **Correlation ID** in ogni riga di log delle esecuzioni batch (BP-LOG-3), propagati anche ai thread delle partizioni.
- Livelli di log modificabili a runtime dalla riga `log_level` della tabella `configurazione`, condivisa con gli altri componenti (BP-LOG-1).

### Docker
- Supporto a **SQL Server** (`GOVPAY_DB_TYPE=sqlserver`).
- Scansione dell'immagine con **Trivy** (gate su CRITICAL/HIGH con correzione disponibile) e **Grype**; verifica dello sha256 di jar, `sql.zip` e HSQLDB in fase di build (#25).
- `entrypoint.sh` non scrive più la password del database nel log di debug; intervallo dello scheduler impostabile con `GOVPAY_MAGGIOLI_JPPA_BATCH_INTERVALLO_CRON` o `SCHEDULER_MAGGIOLIJPPANOTIFICATIONJOB_FIXEDDELAYSTRING`.
- `init_maggioli_jppa_db.sh`: tentativi di connessione ripetuti, tabelle Spring Batch e `jppa_notifiche` verificate e create separatamente, file con la password cancellato all'uscita.

### Build e pipeline
- `sql.zip` prodotto dal profilo `dist` di `govpay-bom` (`mvn -Pjar,dist`), con un file `sql/VERSION` che registra le versioni di progetto, Spring Batch e `govpay-common`; un solo archivio alimenta immagine di sviluppo, release e immagine di produzione.
- Versioni SNAPSHOT sui rami e immagine Docker di sviluppo `linkitaly/govpay-maggioli-jppa-dev`; pipeline attiva sui rami di linea `3.10.x` e `3.11.x`.
- Upload dello SBOM su **Dependency-Track** (progetto `GovPay-Backend`, più `govpay-maggioli-jppa-image` per l'immagine).
- Il profilo `war` produce un war deployabile.
- La release usa il token automatico del workflow al posto del secret `GH_TOKEN`.

### Compatibilità e aggiornamento
- **MySQL** con `lower_case_table_names=0`: rinominare la tabella `JPPA_NOTIFICHE` in `jppa_notifiche`.
- **Date in ora locale**: al primo giro dopo l'aggiornamento il valore di `data_ultima_rt` già salvato viene letto 1-2 ore indietro, quindi possono essere rinviate a Maggioli le ricevute di quella finestra.
- **Variabile rinominata**: `SPRING_DATASOURCE_HIKARI_CONNECTION_TIMEOUT` diventa `SPRING_DATASOURCE_HIKARI_CONNECTIONTIMEOUT`.
- **Database già popolati**: applicare la migrazione 6.0 di Spring Batch (`/opt/sql/spring-batch/migration/6.0/`) per la rinomina della sequence; su SQL Server escludere la conversione VARCHAR → NVARCHAR, incompatibile con `ddl-auto=validate`.
- I metadati batch crescono a ogni esecuzione: pianificare lo svecchiamento periodico con `spring-batch-cleanup.sh`, a batch fermi.
- Rimosse da `application.properties` proprietà mai lette (`headers-chunk-size`, `metadata-chunk-size`, `payments-chunk-size`, `skip-limit`); aggiunte `chunk-size` e `max-retries`.

## 2.0.0 — 2026-07-11

Major release: migrazione dello stack applicativo a **Spring Boot 4 / Spring Framework 7** (con Spring Batch 6, Hibernate 7, Jackson 3, Java 21).

### Aggiornamenti dipendenze
- `govpay-bom` aggiornato a **2.0.1** (parent BOM): Spring Boot **4.1.0**, Spring Framework **7.0.8**, Spring Batch **6.0.4**, Hibernate **7.4.1**, Jackson **3.1.4**, Java **21**.
- `govpay-common` aggiornato a **2.0.0**.
- `openapi-generator-maven-plugin` aggiornato a **7.23.0**; il client Maggioli è ora generato per Spring Boot 4 / Jackson 3 (`serializationLibrary=jackson`, `useSpringBoot4=true`, `useJackson3=true`).

### Migrazione Jackson 2 → 3 (`tools.jackson`)
- `WebConfig`: `ObjectMapper` ricostruito con l'API builder immutabile di Jackson 3 (`JsonMapper.builder()`, `EnumFeature`/`DateTimeFeature`), coerente con i serializer `OffsetDateTime` di `govpay-common` 2.0.0.
- `GdeService`: `ObjectMapper` migrato a `tools.jackson.databind.ObjectMapper` (richiesto da `AbstractGdeService`).
- `SendingUtils`: parsing della contabilità migrato a Jackson 3 (`JsonMapper.builder()`, `EnumFeature`, `JacksonException`).
- Rimosse le dipendenze dirette **Jackson 2** (`com.fasterxml.jackson.core:jackson-databind`, `com.fasterxml.jackson.datatype:jackson-datatype-jsr310`): l'applicazione usa ora esclusivamente Jackson 3, con supporto `java.time` integrato in `jackson-databind`. Risolve la vulnerabilità **GHSA-5jmj-h7xm-6q6v** su `jackson-databind` 2.x rilevata da OSV Scanner. (Resta transitivo il solo artefatto `jackson-annotations`, condiviso e richiesto da Jackson 3, privo di logica di deserializzazione.)

### Migrazione Spring Batch 5 → 6
- Adeguati i package riorganizzati (`core.job`, `core.step`, `core.job.parameters`, `core.listener`, `infrastructure.item`, `infrastructure.repeat`) e la rinomina `JobParametersInvalidException` → `InvalidJobParametersException`.
- `JobLauncher` sostituito da `JobOperator` (`run()` → `start()`) in `BatchJobConfiguration` e `MaggioliJppaBatchScheduler`.
- `JobExplorer` sostituito da `JobRepository` in `BatchController`, allineato alle nuove firme di `AbstractBatchController` e `JobConcurrencyService`.

### Migrazione Spring Boot 4
- `@EntityScan` spostato nel package `org.springframework.boot.persistence.autoconfigure`.
- Nuova classe `BatchInfraConfig`: i bean infrastrutturali (`taskExecutor`, `jobExecutionHelper`, `jobConcurrencyService`) sono stati estratti da `BatchJobConfiguration` per evitare la dipendenza circolare `entityManagerFactory → batchJobConfiguration → transactionManager` introdotta dal nuovo bootstrap JPA di Spring Boot 4.

### Compatibilità
Release major con **breaking change** infrastrutturali: richiede Java 21 a runtime e l'ecosistema GovPay allineato al BOM 2.x (`govpay-common` 2.0.0). Nessuna modifica al comportamento funzionale del batch di notifica.

## 1.0.3 — 2026-05-12

Release di manutenzione: pulizia della configurazione di logging.

### Configurazione
- Rimosse da `application.properties` le direttive `logging.level.*` (root, `it.govpay.maggioli.batch`, `org.springframework.batch`, `org.springframework.web.client`). La configurazione di logging è ora demandata al runtime (env, profili dedicati, configurazione esterna). I livelli verbosi per i test restano in `application-test.properties`.

### Compatibilità
Nessuna breaking change. In caso si volessero ripristinare i livelli precedenti, è sufficiente fornirli via variabili d'ambiente, `--logging.level.*` o profilo dedicato.

## 1.0.2 — 2026-05-06

Release di manutenzione: aggiornamento dipendenze GovPay e potenziamento della pipeline di build/release.

### Aggiornamenti dipendenze
- `govpay-bom` aggiornato a **1.1.3** (parent BOM).
- `govpay-common` aggiornato a **1.1.2**.

### Pipeline
- **SBOM CycloneDX**: aggiunto job `sbom` che genera l'SBOM aggregato (formati `json` + `xml`, schema 1.6) tramite `cyclonedx-maven-plugin`. Eseguito su push su `main`/tag o su richiesta esplicita (`vars.FORCE_SBOM_JOB`); disattivabile con `vars.DISABLE_SBOM_JOB`. L'SBOM viene incluso nel ZIP `release-reports` sotto `reports/sbom/`.
- **OSV Scanner**: aggiunto job `osv-scan` (Google OSV Scanner) eseguito su `main`/tag con fallimento bloccante. Il report SARIF è incluso nel ZIP `release-reports` sotto `reports/osv/`.
- **Cache OWASP Dependency-Check**: chiave basata sulla data e flag `NOUPDATE_FLAG` per saltare l'aggiornamento NVD quando la cache è della stessa giornata.
- **Workflow `refresh-owasp-db`**: aggiornamento notturno della cache NVD per ridurre la latenza dei job di build.
- **Reports ZIP unico**: tutti i report (OWASP, JaCoCo, OSV, licenze, SBOM) collezionati in `release-reports-<tag>.zip` allegato alla GitHub Release.
- **Bump action GitHub**: `actions/checkout` v6, `actions/setup-java` v5, `actions/cache` v5, `actions/upload-artifact` e `actions/download-artifact` v7.
- **Fix step "Zip SQL files"**: aggiunto `mkdir -p target` prima dello zip per evitare errori nel checkout pulito del job release.

### Codice
- `GdeService`: implementato il nuovo metodo astratto `getConfigurazioneComponente(ComponenteEvento, Giornale)` introdotto da `govpay-common` 1.1.2, con mapping per i componenti standard incluso `API_MAGGIOLI_JPPA`.
- Aggiunti script SQL di svecchiamento delle tabelle Spring Batch (`spring-batch-cleanup.sql`) per tutti i database supportati (PostgreSQL, MySQL, Oracle, SQL Server, HSQLDB).

### Compatibilità
Nessuna breaking change. Aggiornamento drop-in rispetto alla 1.0.1.
