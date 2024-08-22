# Miscellaneous commands

``alembic revision --autogenerate -m "..."``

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
