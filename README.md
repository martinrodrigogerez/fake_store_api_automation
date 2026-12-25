# fake_store_api_automation
> [!NOTE] 
Documentación disponible en https://martinrodrigogerez.github.io/projects/fakeStoreApiPostman/

<!-- qa-docker -->
## Descarga y ejecuci?n con Docker

Ejecuta 12 solicitudes y 29 validaciones con Newman. Necesit?s Docker con contenedores Linux amd64 y conexi?n a Internet para acceder al sitio de demostraci?n. El proceso termina con c?digo 0 si pasan todas las pruebas.

```bash
curl -fL --retry 3 -o fakestore-qa-1.0.0.tar.gz https://github.com/martinrodrigogerez/qa-automation-images/releases/download/v1.0.0/fakestore-qa-1.0.0.tar.gz
docker load -i fakestore-qa-1.0.0.tar.gz
docker run --rm martinrodrigogerez/fakestore-qa:1.0.0
```

En Windows PowerShell us? `curl.exe` en lugar de `curl`.

### Prueba local

Con Node.js 24 ejecut? `npm ci` y luego `npm test`. Para crear la imagen local us? `docker build -t martinrodrigogerez/fakestore-qa:1.0.0 .`.
