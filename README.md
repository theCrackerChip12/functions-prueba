# Vigía de Normativas Externas

Este proyecto implementa una Azure Function en .NET 10 (isolated worker) que inspecciona archivos JSON almacenados en un contenedor de Azure Blob Storage, marca los archivos no procesados y los actualiza agregando metadatos de procesamiento.

## Descripción general

La función `VigiaDisparador` se ejecuta mediante un trigger HTTP y realiza lo siguiente:

- Conecta con Azure Blob Storage usando la variable de entorno `AzureWebJobsStorage`.
- Revisa los blobs del contenedor `registrosne`.
- Ignora archivos que:
  - tengan nombres que contengan `error`
  - no sean archivos `.json`
  - ya hayan sido marcados como procesados con la propiedad `Procesado = true`
- Para cada archivo nuevo o no procesado:
  - agrega las propiedades `Procesado = true` y `FechaProcesamiento`
  - sobrescribe el JSON en el mismo blob
  - devuelve una respuesta con el resumen del procesamiento

## Tecnologías utilizadas

- .NET 10
- Azure Functions v4
- Azure Functions isolated worker
- Azure Storage Blobs
- Application Insights
- ASP.NET Core integration para HttpTrigger

## Estructura del proyecto

- `Program.cs`: inicializa la aplicación de Functions y registra servicios.
- `VigiaDisparador.cs`: contiene la lógica de la function HTTP.
- `host.json`: configuración base del host de Functions.
- `local.settings.json`: configuración local para ejecutar la app.
- `codespaces-blank.csproj`: archivo de proyecto con dependencias y configuración.

## Requisitos previos

Antes de ejecutar el proyecto, asegúrate de tener instalado:

- .NET SDK 10
- Azure Functions Core Tools
- Acceso a una cuenta de Azure con un Storage Account configurado

## Configuración

1. Ajusta la variable `AzureWebJobsStorage` en `local.settings.json` con la cadena de conexión de tu Storage Account.
2. Asegúrate de que exista el contenedor `registrosne` en el almacenamiento configurado.
3. Coloca los archivos JSON que deseas procesar dentro del contenedor.

Ejemplo de configuración en `local.settings.json`:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "DefaultEndpointsProtocol=https;AccountName=...;AccountKey=...;EndpointSuffix=core.windows.net",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated"
  }
}
```

## Ejecución local

Desde la raíz del proyecto, ejecuta:

```bash
dotnet build
func start
```

La función quedará disponible en:

```text
http://localhost:7071/api/VigiaDisparador
```

## Uso

Puedes invocar la función con una petición HTTP `GET` o `POST`.

Ejemplo:

```bash
curl http://localhost:7071/api/VigiaDisparador
```

## Comportamiento esperado

Al procesar un archivo JSON nuevo, el contenido se modifica agregando:

```json
{
  "Procesado": true,
  "FechaProcesamiento": "2026-07-28T00:00:00.0000000Z"
}
```

Si un archivo ya estaba marcado como procesado, será ignorado.

## Notas importantes

- El proyecto está pensado para trabajar con blobs JSON en Azure Storage.
- La función sobrescribe los blobs una vez que los procesa.
- En un entorno real, conviene agregar validaciones adicionales para validar el esquema de los JSON y manejar errores de forma más robusta.
