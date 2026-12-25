# PortaleAzienda — portale aziendale con Spring Boot

Applicazione Spring Boot sviluppata durante il percorso ITS: portale aziendale con API REST e persistenza su database SQLite (`Azienda.db`). Include un `Jenkinsfile` per la pipeline di build.

## Tecnologie

Java 17, Spring Boot 4.0.6 (RestClient), Maven (wrapper incluso), SQLite, Jenkins (pipeline).

## Avvio

```bash
./mvnw spring-boot:run
```

Su Windows usare `mvnw.cmd`. Nota: il `pom.xml` dipende dall'artifact locale `its:springboot` (il progetto [SpringbootES](https://github.com/vicente490x/SpringbootES)), che va installato nel repository Maven locale (`./mvnw install` in quel progetto) prima della build.

## Struttura

```
src/main/java/com/   # codice applicativo
src/main/resources/  # configurazione
pom.xml
Jenkinsfile
Azienda.db           # database SQLite di esempio
```

## Stato

Progetto di studio ITS (2026).
