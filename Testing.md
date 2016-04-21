#Testing#
The goal of our unit tests is to test how we interact with our database, specifically through our API calls. To do this we make a mock database that uses the same exact model as our production database. To accomplish this, we use an extension of flask called Flask-Testing. This module provides its own class called TestCase, that our unit test class extends.

    from flask.ext.testing import TestCase
    from myapp import create_app, db

    class MyTest(TestCase):
        SQLALCHEMY_DATABASE_URI = "sqlite://"
        TESTING = True

        def create_app(self):
            # pass in test configuration
            return create_app(self)

        def setUp(self):
            db.create_all()

        def tearDown(self):
            db.session.remove()
            db.drop_all()

By defining tearDown() and setUp(), we can create a brand new database instance for each unit test. This allows us to not worry about side effects on the database from previous tests. Our tests use SQLAlchemy in the same manner as our API calls, and check to make sure they behave as expected with our database model.

#Build Status#
[![Build Status](https://travis-ci.org/nickroberts404/cs373-idb.svg?branch=master)](https://travis-ci.org/nickroberts404/cs373-idb)

#Running our Tests#
You can run our tests anytime from our website. There is a button called "Run Unit Tests" on our [about page](http://sweague.me/about).