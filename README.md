# Location Price

API FastAPI conteneurisee avec Docker et publiee sur Docker Hub avec GitHub Actions.

## Lancer localement

```bash
docker build -t prix_emplacement .
docker run --rm -p 8000:80 prix_emplacement
```

Routes disponibles :

- `http://localhost:8000/`
- `http://localhost:8000/about`

Image Docker Hub :

```text
mouhameddiouf1/prix_emplacement
```
