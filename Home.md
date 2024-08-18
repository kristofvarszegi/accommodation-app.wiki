# Questions

Data importer:
* What is the expected maximum number of accommodations in a file?
* What is the expected maximum number of reviews in a file?

Data service:
* List all of accommodations - What fields should each element of the returned list contain? E.g. only "id" and "name"?
* Get single accommodation - What fields should the returned object contain? E.g. only "id" and "name"?

Scoring service:
* Which date counts? "createdAt", "updatedAt", or "travelDate"?

Misc:
* "userName", "userIpAddress" are not redacted

# Commands

``docker run --name accommodation-app-postgres -e POSTGRES_PASSWORD=12345678 -d  -p 5432:5432 postgres``

``docker exec -it accommodation-app-postgres psql -h localhost -d accommodation_app -U dev -p 5432``

``alembic revision --autogenerate -m "..."``

``export PYTHONPATH=$PWD``