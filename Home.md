# Flask Graphene SQLAlchemy Tutorial
Welcome to this tutorial. Its objective is to describe step by step how to create a GraphQL API using Python and more specifically the following packages:
* [Python Flask](http://flask.pocoo.org/)
* [Python SQLAlchemy](https://www.sqlalchemy.org/)
* [Python Graphene](http://graphene-python.org/)

The API will expose data coming from an SQLite database stored locally on your machine and the end result will follow the logical architecture described in the schema below:

![Architecture](https://github.com/alexisrolland/flask-graphene-sqlalchemy/blob/master/doc/architecture.png)

## Workstation set-up
This project has been developed on **Linux Ubuntu** with **Python 3.5**. It is using the following third party packages. To install them, open a terminal window, change directory to the project folder and execute the following command:

```shell
$ cd flask-graphene-sqlalchemy
$ pip3 install -r requirements.txt
```

The following Python packages will be installed:
* [flask](http://flask.pocoo.org) (version?)
* [flask-sqlalchemy](http://flask-sqlalchemy.pocoo.org) (version?)
* [graphene](http://graphene-python.org) (version?)
* [sqlalchemy](https://www.sqlalchemy.org) (version?)

## Create the database
![Data model](https://github.com/alexisrolland/flask-graphene-sqlalchemy/blob/master/doc/data_model.png)