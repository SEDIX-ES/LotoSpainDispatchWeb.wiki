A continuación se describen los pasos a seguir para el despliegue de los distintos artefactos del proyecto en Google cloud utilizando cloud run.

# Creación de archivos cloudbuild.yaml y Dockerfile

Para el correcto despliegue del artefacto necesitamos dos archivos de configuración. El archivo Dockerfile contiene el código necesario para que el contenedor docker en el que se desplegará nuestro aplicativo esté bien configurado mientras que el cloudbuild.yaml contiene las instrucciones que debe seguir el proceso de despliegue. A continuación se muestran dos ejemplos de archivos de configuración para Angular y .NET Core.

## Angular

### cloudbuild.yaml
`steps:
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - build
      - '--no-cache'
      - '-t'
      - '$_AR_HOSTNAME/$PROJECT_ID/$_SERVICE_NAME/docker:$COMMIT_SHA'
      - .
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - push
      - '$_AR_HOSTNAME/$PROJECT_ID/$_SERVICE_NAME/docker:$COMMIT_SHA'
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    args:
      - run
      - deploy
      - $_SERVICE_NAME
      - '--image'
      - '$_AR_HOSTNAME/$PROJECT_ID/$_SERVICE_NAME/docker:$COMMIT_SHA'
      - '--region'
      - $_DEPLOY_REGION
      - '--platform'
      - $_PLATFORM
    entrypoint: gcloud
options:
  logging: CLOUD_LOGGING_ONLY
timeout: 1200s
images:
  - '$_AR_HOSTNAME/$PROJECT_ID/$_SERVICE_NAME/docker:$COMMIT_SHA'`

### Dockerfile
`FROM node:XX.XX.X as build

WORKDIR /source

#Copy the package lock file into the container
COPY package*.json ./
#Run ci only for the production dependencies
RUN npm ci

#Copy the rest of the files into the container and build
COPY . .
RUN npm run build --prod
FROM nginx:alpine
COPY --from=build /source/dist/NOMBRE_APP /usr/share/nginx/html
COPY default.conf /etc/nginx/conf.d/default.conf
RUN cat /etc/nginx/conf.d/default.conf`

En este caso se debe modificar tanto la versión de node necesaria como el nombre de la carpeta generada al compilar.

## .NET Core

### cloudbuild.yaml
`steps:
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - build
      - '--no-cache'
      - '-t'
      - '$_AR_HOSTNAME/$PROJECT_ID/$_SERVICE_NAME/docker:$COMMIT_SHA'
      - .
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - push
      - '$_AR_HOSTNAME/$PROJECT_ID/$_SERVICE_NAME/docker:$COMMIT_SHA'
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    args:
      - run
      - deploy
      - $_SERVICE_NAME
      - '--image'
      - '$_AR_HOSTNAME/$PROJECT_ID/$_SERVICE_NAME/docker:$COMMIT_SHA'
      - '--region'
      - $_DEPLOY_REGION
      - '--platform'
      - $_PLATFORM
    entrypoint: gcloud
options:
  logging: CLOUD_LOGGING_ONLY
timeout: 1200s
images:
  - '$_AR_HOSTNAME/$PROJECT_ID/$_SERVICE_NAME/docker:$COMMIT_SHA'`

### Dockerfile
`FROM mcr.microsoft.com/dotnet/sdk:XX.0-alpine AS build-env
WORKDIR /app

COPY . ./
RUN dotnet publish -c Release -o out

FROM mcr.microsoft.com/dotnet/aspnet:6.0
WORKDIR /app
COPY --from=build-env /app/out .

ENV ASPNETCORE_ENVIRONMENT Production

ENTRYPOINT [ "dotnet", "NOMBRE_APP.dll" ]`

Al igual que en Angular, se necesita cambiar la version del sdk necesario y el nombre de la libreria .dll para que coincida con los del proyecto.

# Crear servicio Cloud Run

Accedemos a la página del proyecto creado en Google cloud y dentro del menú hamburguesa seleccionamos la opción Cloud Run.
![image](https://github.com/SEDIX-ES/LotoSpainDispatchWeb/assets/81935216/ca57bad0-4d8e-458a-9d9c-7e7b94c0832d)

Una vez dentro, seleccionamos la opción 
![image](https://github.com/SEDIX-ES/LotoSpainDispatchWeb/assets/81935216/ea9a6dfa-8806-418d-9237-459d823b88c3) con la cual generaremos una nueva instancia de cloud run.

