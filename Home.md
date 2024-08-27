# Miscellaneous commands

```bash
docker run -d --name accommodation-app-postgres -e POSTGRES_PASSWORD=12345678 -p 5432:5432 postgres
docker exec -it accommodation-app-postgres psql -h db -U postgres -p 5432
docker exec -it accommodation-app-db-1 psql -h db -U dev -p 5432 -d accommodation_app
```

```sql
CREATE DATABASE <DB name>;
CREATE USER <DB username> WITH PASSWORD '<DB password>';
ALTER DATABASE <DB name> OWNER TO <DB username>;
```

```sql
SELECT * FROM accommodations;
SELECT * FROM reviews;
```

```bash
fastapi run data_service_fastapi/main.py
fastapi run scoring_service_fastapi/main.py
```

```bash
docker build -t data-service-fastapi -f Dockerfile.data_service_fastapi .
docker build -t scoring-service-fastapi -f Dockerfile.scoring_service_fastapi .
```

```bash
docker run -d --name data-service-fastapi -p 80:80 data-service-fastapi
docker run -d --name scoring-service-fastapi -p 81:81 scoring-service-fastapi
```

```bash
alembic revision --autogenerate -m "..."
```

# VS Code configuration

launch.json:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "args": [
        "accommodations",
        "../Backend Tech Assignment/accommodations.json"
      ],
      "console": "integratedTerminal",
      "cwd": "${workspaceFolder}",
      "env": { "PYTHONPATH": "${workspaceFolder}:${env:PYTHONPATH}" },
      "name": "Import accommodations",
      "program": "${workspaceFolder}/data_importer/import_data.py",
      "request": "launch",
      "type": "debugpy"
    }
  ]
}
```

settings.json:

```json
{
  "[python]": {
    "editor.codeActionsOnSave": {
      "source.organizeImports": "explicit"
    }
  }
}
```
