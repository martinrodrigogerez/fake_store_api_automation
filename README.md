# fake_store_api_automation
> [!NOTE] 
Documentación disponible en https://martinrodrigogerez.github.io/projects/fakeStoreApiPostman/

<!-- qa-docker -->
## Descarga y ejecución con Docker

Ejecuta 12 solicitudes y 29 validaciones con Newman. Necesitás Docker con contenedores Linux amd64 y conexión a Internet para acceder al sitio de demostración. El proceso termina con código 0 si pasan todas las pruebas.

```bash
curl -fL --retry 3 -o fakestore-qa-1.0.1.tar.gz https://github.com/martinrodrigogerez/qa-automation-images/releases/download/v1.0.1/fakestore-qa-1.0.1.tar.gz
docker load -i fakestore-qa-1.0.1.tar.gz
docker run --rm martinrodrigogerez/fakestore-qa:1.0.1
```

En Windows PowerShell usá `curl.exe` en lugar de `curl`.

### Prueba local

Con Node.js 24 ejecutá `npm ci` y luego `npm test`. Para crear la imagen local usá `docker build -t martinrodrigogerez/fakestore-qa:1.0.1 .`.

### Dependencias

Newman 6.2.3 usa versiones antiguas de Faker y csv-parse. La auditoría de npm detecta seis avisos, cinco altos y uno moderado, incluidos los paquetes que dependen de ellas. La colección incluida no utiliza variables de Faker ni archivos CSV. Usá la imagen con esta colección y evitá pasarle datos externos no confiables.
