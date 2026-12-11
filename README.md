# Hola Mundo con Docker

Aplicación web mínima escrita con Python y la biblioteca estándar.

## Ejecutar localmente

```bash
python app.py
```

Abre <http://localhost:8080>.

## Construir la imagen

```bash
docker build -t hola-mundo-docker:1.0 .
```

## Ejecutar el contenedor

```bash
docker run --rm -p 8080:8080 hola-mundo-docker:1.0
```

## Publicar en Docker Hub

```bash
docker login
docker tag hola-mundo-docker:1.0 isaaccabrera/hola-mundo-docker:latest
docker push isaaccabrera/hola-mundo-docker:latest
```

## CI/CD con GitHub Actions

El workflow [deploy.yml](./.github/workflows/deploy.yml) se ejecuta al hacer
`push` a `main` o desde **Actions > Build, publish and deploy > Run workflow**.

El workflow:

1. Construye la imagen Docker.
   La imagen se construye explícitamente para `linux/amd64`, compatible con Render.
2. Publica las etiquetas `latest` y el SHA del commit en Docker Hub.
3. Inicia un despliegue en Render y espera hasta que quede `live`.

### Secretos de GitHub

Configura estos secretos en **Settings > Secrets and variables > Actions**:

| Secreto | Valor |
| --- | --- |
| `DOCKERHUB_USERNAME` | Usuario de Docker Hub |
| `DOCKERHUB_TOKEN` | Access Token de Docker Hub |
| `RENDER_API_KEY` | API key de Render |
| `RENDER_SERVICE_ID` | ID del servicio de Render, por ejemplo `srv-...` |

No guardes las claves en el código ni en el workflow.

### Configuración de Render

En Render crea un Web Service de tipo **Docker** usando la imagen pública:

```text
docker.io/isaaccabrera/hola-mundo-docker:latest
```

Configura el puerto `8080`. El workflow usa `RENDER_SERVICE_ID` para solicitar
un nuevo despliegue mediante la API de Render.
