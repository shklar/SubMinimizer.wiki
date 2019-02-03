# SubMinimizer Architecture

## Product:
* Azure Web app - hosts the web site which handles the interactive experience
* Web job - hosted within the Web app and handles the offline process
* SQL DB - Azure SQL DB which persists service data
* Key Vault - used to store the service secrets

## Telemetry
* Application Insights