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

Se accede a la página del proyecto creado en Google Cloud y dentro del menú hamburguesa se selecciona la opción Cloud Run.
![image](https://github.com/SEDIX-ES/LotoSpainDispatchWeb/assets/81935216/ca57bad0-4d8e-458a-9d9c-7e7b94c0832d)

Una vez dentro, se selecciona la opción 
![image](https://github.com/SEDIX-ES/LotoSpainDispatchWeb/assets/81935216/ea9a6dfa-8806-418d-9237-459d823b88c3) , lo cual enviará a un nuevo formulario.

En el formulario, se selecciona la opción "Implementar continuamente a partir de un repositorio". Al hacer esto, se mostrará un nuevo botón 
![image](https://github.com/SEDIX-ES/LotoSpainDispatchWeb/assets/81935216/688ce6e1-5232-4b52-91e1-2a548a2fd5fd) con el que se podrá agregar la API de Cloud Build al repositorio y seleccionarlo como punto de inicio del aplicativo, asegurándose de seleccionar Dockerfile como tipo de compilación. 

Una vez seleccionado el repositorio, se cumplimenta el formulario, recordando siempre activar la opción 
![image](https://github.com/SEDIX-ES/LotoSpainDispatchWeb/assets/81935216/c191f19b-17c4-4d04-ab61-a668b3e51997) para que cualquier dispositivo pueda acceder al artefacto.

En este momento el proceso fallará, ya que por defecto Cloud run busca los archivos de configuración en una ubicación intercalada. Para cambiar esto, se debe entrar a la opción 
![image](https://github.com/SEDIX-ES/LotoSpainDispatchWeb/assets/81935216/8c281999-78e1-4b5b-9af1-9828e1b71a82)

Una vez dentro, se busca la opción de ubicación, se selecciona repositorio y se guardan los cambios.
![image](https://github.com/SEDIX-ES/LotoSpainDispatchWeb/assets/81935216/01af7322-4071-47a3-acaf-820ef09efbdf)

# Creación del repositorio del artefacto

Otro de los puntos en los que fallará el despliegue será porque Cloud Run no puede crear un repositorio para el artefacto. Por ello, se debe buscar Artifact Registry y generar un nuevo repositorio de tipo Docker.



