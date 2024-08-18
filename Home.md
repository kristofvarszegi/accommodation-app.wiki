# Questions

* What is the expected maximum number of accommodations in a file? Can I assume the same magnitude as in the files you provided?
* What is the expected maximum number of reviews in a file? Can I assume the same magnitude as in the files you provided?
* List all of accommodations - What fields should each element of the returned list contain? E.g. only "id" and "name"?
* Get single accommodation - What fields should the returned object contain? E.g. only "id" and "name"?
* Which date counts? "createdAt", "updatedAt", or "travelDate"?
* Do I need to store every field of the accommodation/review objects? Or is it enough if I store only the fields that are needed for the services' features?

* "userName", "userIpAddress" are not redacted

# Commands

``docker run --name accommodation-app-postgres -e POSTGRES_PASSWORD=12345678 -d  -p 5432:5432 postgres``

``docker exec -it accommodation-app-postgres psql -h localhost -d accommodation_app -U dev -p 5432``

``alembic revision --autogenerate -m "..."``

``export PYTHONPATH=$PWD``