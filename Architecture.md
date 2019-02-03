# SubMinimizer Architecture

## Product:
* [Azure Web App](https://azure.microsoft.com/en-us/services/app-service/) - hosts the web site which handles the interactive experience
* [Web Job](https://docs.microsoft.com/en-us/azure/app-service/webjobs-create) - hosted within the Web app and handles the offline process
* [SQL DB](https://azure.microsoft.com/en-us/services/sql-database/) - Azure SQL DB which persists service data
* [Key Vault](https://azure.microsoft.com/en-us/services/key-vault/)Key Vault - used to store the service secrets

## Telemetry
* [Application Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)

## Source Control
* [Github](https://github.com/)