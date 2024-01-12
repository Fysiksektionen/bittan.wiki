# Backend
To start the backend locally, you must have [Docker](https://www.docker.com/get-started/) installed. Run the following command in `/backend/`: `docker-compose up --build --detach`.

To fill the database with mock data, first access a terminal in the server container, for example by running `docker exec -it bittan_server bash`. In there, run `./create_mockdata.sh` followed by `1`.

At this point, you should be able to open your favorite browser and go to `localhost:8000/admin` and login to the admin page with username "admin" and password "admin"!