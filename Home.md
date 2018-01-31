# Flask Graphene SQLAlchemy Tutorial
* [Introduction](https://github.com/alexisrolland/flask-graphene-sqlalchemy/wiki#introduction)
* [Workstation set-up](https://github.com/alexisrolland/flask-graphene-sqlalchemy/wiki#workstation-set-up)
* [Create the database](https://github.com/alexisrolland/flask-graphene-sqlalchemy/wiki#create-the-database)

## Introduction
Welcome to this tutorial. Its objective is to describe step by step how to create a GraphQL API using Python and more specifically the following packages:
* [Flask](http://flask.pocoo.org/)
* [Flask-SQLAlchemy](http://flask-sqlalchemy.pocoo.org/)
* [Graphene](http://graphene-python.org/)
* [SQLAlchemy](https://www.sqlalchemy.org/)

The API will expose data coming from an SQLite database stored locally on your machine and the end result will follow the logical architecture described in the schema below.

![Architecture](https://github.com/alexisrolland/flask-graphene-sqlalchemy/blob/master/doc/architecture.png)

## Workstation set-up
First you need to install the third party Python packages mentioned above.

```shell
$ cd flask-graphene-sqlalchemy
$ pip3 install -r requirements.txt
```

## Create the database
We will create the database using SQLAlchemy and according to the data model below. This database will contain some Star Wars data stored in 2 different tables (source: [The Star Wars API](https://swapi.co/)):
- **Planet**: List of planets appearing in Star Wars movies
- **People**: List of people appearing in Star Wars movies

Note there is a **relationship** between planets and peoples as one planet is the homeworld of one person in the people table. It is a "one to many" relationship (one planet, many people).

![Data model](https://github.com/alexisrolland/flask-graphene-sqlalchemy/blob/master/doc/data_model.png)