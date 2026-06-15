# Projekt DevOps 419827

Prosta aplikacja webowa w Pythonie/Flask uruchamiana w kontenerze Docker.

## Endpointy

- `/` — strona główna aplikacji
- `/health` — endpoint sprawdzający status aplikacji

## Uruchomienie lokalne

```bash
docker build -t devops-app .
docker run -p 8080:8080 devops-app
