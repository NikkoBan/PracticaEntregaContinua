# Practica: Entrega Continua con Docker

Aplicacion web Hola Mundo servida por Nginx en un contenedor Docker. El workflow de GitHub Actions construye la imagen y la publica en Docker Hub al hacer push a `main`.

## Archivos

- `index.html`: pagina Hola Mundo.
- `Dockerfile`: crea una imagen basada en `nginx:alpine`.
- `.github/workflows/publish.yml`: construye y publica la imagen Docker.

## Probar localmente

Desde la carpeta del proyecto, ejecuta:

```powershell
docker build -t practicaentregacontinua .
docker run --rm -p 8080:80 practicaentregacontinua
```

Abre http://localhost:8080.

## Publicar en Docker Hub con GitHub Actions

1. Crea un repositorio **publico** llamado `practicaentregacontinua` en Docker Hub.
2. En GitHub entra a **Settings → Secrets and variables → Actions** y agrega estos repository secrets:
   - `DOCKERHUB_USERNAME`: tu usuario de Docker Hub.
   - `DOCKERHUB_TOKEN`: un access token de Docker Hub con permiso para publicar.
3. Haz push a `main` o ejecuta manualmente el workflow desde **Actions**.
4. Al completarse, la imagen estara en `https://hub.docker.com/r/USUARIO_DOCKERHUB/practicaentregacontinua` y podras descargarla con:

```powershell
docker pull USUARIO_DOCKERHUB/practicaentregacontinua:latest
```

No incluyas tokens ni contrasenas en el codigo. La imagen aun no se ha publicado; se publicara cuando configures los secrets de Docker Hub y el workflow termine correctamente.# PracticaEntregaContinua
Aplicacion web Hola Mundo empaquetada con Docker y publicada a Docker Hub mediante GitHub Actions.
