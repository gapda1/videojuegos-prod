\# Proyecto Flask - Videojuegos



Aplicación web desarrollada con Flask y MySQL para gestionar videojuegos mediante operaciones CRUD.



\## Integración continua



\[!\[CI Flask Videojuegos](https://github.com/gapda1/videojuegos-login/actions/workflows/ci.yml/badge.svg)](https://github.com/gapda1/videojuegos-login/actions/workflows/ci.yml)



\[!\[Codecov](https://codecov.io/gh/gapda1/videojuegos-login/graph/badge.svg)](https://codecov.io/gh/gapda1/videojuegos-login)



\## Pruebas automatizadas



El proyecto cuenta con 12 pruebas automatizadas utilizando pytest.



Las pruebas se ejecutan automáticamente mediante GitHub Actions.



\## Cobertura de código



La cobertura se analiza mediante Codecov.



Cobertura inicial registrada: 85.71%.



\## Tecnologías utilizadas



\- Python

\- Flask

\- MySQL

\- SQLAlchemy

\- pytest

\- pytest-cov

\- GitHub Actions

\- Codecov



\## Despliegue en producción con Docker



Actividad U4-A4: Despliegue de Producción del Mini-Sistema de Videojuegos.



La aplicación utiliza Flask, Gunicorn, MySQL y Docker Compose.



\### Requisitos



\- Docker Desktop.

\- Docker Compose.

\- Git.



\### Variables de entorno



Crear un archivo .env en la raíz del proyecto con la siguiente variable:



```env

FLASK\_SECRET\_KEY=tu\_clave\_secreta

```



La variable DATABASE\_URL se configura mediante docker-compose.yml y permite conectar Flask con MySQL.



El archivo .env no debe publicarse en GitHub.



\### Iniciar la aplicación



Ejecutar desde la carpeta del proyecto:



```bash

docker compose up -d --build

```



Abrir en el navegador:



http://localhost



\### Verificar los contenedores



```bash

docker compose ps

```



\### Consultar los registros



```bash

docker compose logs

```



\### Detener la aplicación



```bash

docker compose down

```



\### Funcionalidades



\- Registro de usuarios.

\- Inicio y cierre de sesión.

\- Listado de videojuegos.

\- Creación de videojuegos.

\- Edición de videojuegos.

\- Eliminación de videojuegos.

\- Persistencia de datos mediante MySQL.



\### Evidencias del despliegue



\#### Contenedores en ejecución



!\[Docker Compose](evidencias/docker.png)



\#### Aplicación funcionando en localhost



!\[Sistema de videojuegos](evidencias/videojuegos.png)

