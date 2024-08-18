# Questions

Yet to ask:
* Get a single review for an accommodation - Based on what property of the review? Or just get the first one I find in the DB?

Asked:
* List all of accommodations - What fields should each element of the returned list contain? Every field that is in the JSON file, or just a subset (e.g. only "id" and "name")?
* Get single accommodation - What fields should the returned object contain? Every field that is in the JSON file, or just a subset (e.g. only "id" and "name")?
* Do I need to import and store every field of the accommodation/review objects? Or is it enough if I import and store only the fields that are needed for the services' features?
* From the reviews' fields, which date-related field should I consider when calculating the scores? "createdAt", "updatedAt", or "travelDate"?

# Miscellaneous commands

``docker run --name accommodation-app-postgres -e POSTGRES_PASSWORD=12345678 -d  -p 5432:5432 postgres``

``docker exec -it accommodation-app-postgres psql -h localhost -d accommodation_app -U postgres -p 5432``

``alembic revision --autogenerate -m "..."``

``export PYTHONPATH=$PWD``

## .env file

```
DB_USERNAME=<DB username>
DB_PASSWORD=<DB password>
DB_HOST=localhost
DB_NAME=accommodation_app
```

## VS Code configuration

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
