# Flask Graphene SQLAlchemy Tutorial
Welcome to this tutorial. Its objective is to describe step by step how to create a GraphQL API using Python and more specifically the following packages:
* [SQLAlchemy](https://www.sqlalchemy.org/)
* [Flask](http://flask.pocoo.org/)
* [Flask-SQLAlchemy](http://flask-sqlalchemy.pocoo.org/)
* [Graphene](http://graphene-python.org/)

The API will expose data coming from an SQLite database stored locally on your machine and the end result will follow the logical architecture described in the schema below:

![Architecture](https://github.com/alexisrolland/flask-graphene-sqlalchemy/blob/master/doc/architecture.png)

## Workstation set-up
First you need to install the third party Python packages mentioned above:

```shell
$ cd flask-graphene-sqlalchemy
$ pip3 install -r requirements.txt
```

## Create the database
![Data model](https://github.com/alexisrolland/flask-graphene-sqlalchemy/blob/master/doc/data_model.png)