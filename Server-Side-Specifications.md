## Database Model.

![MERX of Database Model](https://github.com/Moist-Cat/mange/blob/master/informes/MERX.jpg)

Company contains the necessary information required to uniquely identify a company along with some essential metadata and values required to calculate consumption.

Company

|Column|Type|
| --- | --- |
|id|integer|
|name|varchar|
|last_reading|integer|
|reading|integer|
|extra_percent|integer|
|extra|integer|
|limit|integer|

Item contains metadata for an item belonging to a company.

|Column|Type|
| --- | --- |
|id|integer|
|company_id|integer|

Bill associates a company with what they consumed in a period of time. It also records how much does the company consumed over the limit set by the admin.

|Column|Type|
| --- | --- |
|id|integer|
|company_id|integer|
|tag_id|integer|
|date|date_time|
|reading|integer|
|over_limit|integer|

## Software stack.

Python >=3.10
Flask
PostgreSQL
docker (for development setup) can be setup native too.

## Python packages.
```sh
blinker==1.8.2
click==8.1.7
Flask==3.0.3
greenlet==3.1.0
itsdangerous==2.2.0
Jinja2==3.1.4
MarkupSafe==2.1.5
psycopg==3.2.1
SQLAlchemy==2.0.34
typing_extensions==4.12.2
Werkzeug==3.0.4
flask_cors
```

## Setting up development environment

1. Clone the repository
```sh
git clone https://github.com/Moist-Cat/mange
```

2. Install python and the dependencies

Use your package manager to install python. Create and activate a virtual environment called `env`.

Then you can use `setup_dev.sh` or
```sh
pip install -r requirements.txt
```

To install the dependencies.

Add the following environment variables to `env/bin/activate`:

```sh
export PYTHONPATH=[ROOT_DIR]/src
export FLASK_ENV=development
export FLASK_DEBUG='1'
export FLASK_APP=[ROOT_DIR]/src/mange/server.py
export MANGE_SETTINGS_MODULE=mange.conf.dev
```

Where [ROOT_DIR] is the root directory where you have the environment folder `env`.

The first one adds the main modules to the PYTHONPATH, the last one forces the application to use the development settings, and the others activate the debug mode for Flask.

3. Install and configure the database

We are using SQLite for now so this step can be skipped.

## Production Environment

TODO

## General Structure.

1. Root directory

Here we can find  the @mange@ script. The entry point of the application. We run all commands from here.
```sh
./mange shell
```

Activates a "shell" to interact with the database using the ORM. Useful during testing/developing.
```sh
./mange migrate
```

Drops everything (if the database exists) and creates a new database.
TODO: Block this command in production.

```sh
./mange runserver
```

Start the application.

2. `src/`

This folder contains the main modules of the application

2.1 `mange/`

Inside `api.py` we can find the client that interacts with the ORM and provides all CRUD methods.

In `db.py` is the database schema declaration and functions that interact directly with the database.

In `server.py` we have the views/API endpoints.

`manage.py` contains the definiton of the commands we use with `./mange`

`conf.py` contains the configuration files.

## Plugins
### Description

The plugins folder is located at `src/plugins`. This folder has an `__init\__.py` file with the base controller defining the interface and and `env/` folder with the dependencies specific for the installed controllers.

### Use

The endpoints are:

- `/api/plugin/` ; list plugins
- `/api/plugin/<name>` ; POST only, export data to $<name>$ format

The POST body must contain a "data" field with valid HTML. The endpoint will return a JSON string with the result in the "data" field in form of a base64 encoded string. Decode it and save it in the user's machine.

### How to add a plugin

Create a `<name>.py` file and import the base controller. The export method receives a string (usually HTML) and returns bytes. Install all required dependencies in the `env/` folder *inside* `plugins/`
No reload required.
