# Containerization
Sleuth is composed of three essential Docker containers:

## Web
The `web` container holds the all our code, and is where the Sleuth Django backend and crawler will run. When this container is running and you Django server has been started you should be able to access the Django admin page at `localhost:8000/admin`.

## DB
The `db` container is where our database lives. We connect to our Postgres instance running in this container from our `web` container over port 5432.

## Solr
The `solr` container is where our Apache Solr search and indexing engine runs. Like Postgres, Solr is connected to our `web` container and runs on port 8983. When this container is running you should be able to access the Solr admin page at `http://localhost:8983/solr`.