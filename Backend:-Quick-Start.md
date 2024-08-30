# Startup
To start the backend locally, you must have [Docker](https://www.docker.com/get-started/) installed. Run the following command in `/backend/`:
```
docker compose up --build
```

You can access a terminal in the server container, for example by running:
```
docker exec -it bittan_server bash
```
In this terminal, you can fill the database with mock data by running:
```
./create_mockdata.sh
```
followed by `1`. NOTE: Depending on Git config, Windows users may need to change CRLF to LF in the files `create_mockdata.sh` and `scripts/create_mockdata.py`.

At this point, you should be able to open your favorite browser and go to `localhost:8000/admin` and login to the admin page with username "admin" and password "admin"!
# Common issues
## Migration issue
When migrating or running `./create_mockdata.sh`, you may see an error message similar to `It is impossible to add a non-nullable field <X> to <Y> without specifying a default. If this is on your local machine where you don't care about the database, some or all of the following actions can be taken to fix this:
- Delete `/backend/bittan/bittan/migrations`
- Delete `/backend/postgres-data`
- Delete and rebuild the container