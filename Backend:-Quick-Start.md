# Local Startup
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

# Development enviroment
To get autocompletion for external packages without running your editor inside the docker container you may have to install the packages located in requirements.txt.

## Installation of dependencies for code completion
### Linux
First initialize a virtual environment.

```bash
# Initialize virtual environment
$ python -m venv venv

# Activate the virtual environment
$ source ./venv/bin/activate

# Install the requirements
$ pip install -r requirements.txt

```


# Testing
To run all tests, run:
```
python3 manage.py test
```
in a server container terminal (see [Local Startup](#local-startup) for how to access one).

To run tests in a specific module, for example the `mail` module, run:
```
python3 manage.py test bittan.tests.mail
```
Of course, `mail` may be replaced with any module found in `/bittan/tests/`.

# Logs
Logs are found the files `backend/bittan/log-info.log` and `backend/bittan/log-warning.log`. They contain log messages of severity `INFO` and `WARNING` or higher respectively, as defined by Django's integration with the Python `logging` module. Thus, `log-info` contains everything that `log-warning` contains but not the other way around.