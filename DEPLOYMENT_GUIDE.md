

\# NTI DevOps Graduation Project



\## Task 1: Containerize the Application



\### Technologies

\- Python 3.12

\- Flask

\- Gunicorn

\- Docker

\- Docker Compose

\- PostgreSQL

\- GitHub Actions



\### Run Locally



1\. Clone the repository.

2\. Create a `.env` file using `.env.example` as a reference.

3\. Configure DB\_HOST=db for Docker Compose.

4\. Run:



```bash

docker compose up -d --build

```



\### Application Health Check



Open:



http://localhost:3000/healthz



\### Database Check



Open:



http://localhost:3000/db-check



\### Stop the Application



```bash

docker compose down

```



\### Persistence



PostgreSQL data is stored in a named Docker volume called postgres\_data.



\### CI Pipeline



GitHub Actions automatically:

\- Lints Python code using Ruff.

\- Lints the Dockerfile using Hadolint.

\- Builds the Docker image.



\### Health Check Design



\- Load Balancer: /healthz

\- Container: /healthz

\- Database Monitoring: /db-check



The application health check does not depend on database availability, preventing a temporary database outage from making every application instance unhealthy.



