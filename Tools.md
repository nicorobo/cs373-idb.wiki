# Tools #
## Front-end ##
### Bootstrap ###
<img src="http://getbootstrap.com/assets/brand/bootstrap-solid.svg" height="100" width="100">

[Bootstrap](http://getbootstrap.com/) is an HTML, CSS, and JavaScript framework developed by Twitter used to develop a website front-end. It features ready-to-use components such as icons, navigation bars, progress bars, and media objects.

### JavaScript ###
JavaScript is an interpreted programming language used to provide dynamic behavior in web pages. The language has been standardized via the [ECMAScript](http://www.ecmascript.org/index.php) language specification.

### React ###
<img src="https://facebook.github.io/react/img/logo_og.png" height="100" width="100">

[React](https://facebook.github.io/react/) is a JavaScript-based user interface development tool created by Facebook. React code can be written in an extension language called JSX that is compiled to JavaScript, or code can be written in JavaScript directly.

## Back-end ##
### Flask ###

![flask_logo](http://flask.pocoo.org/static/logo/flask.svg)

[Flask](http://flask.pocoo.org/) is a web framework written in Python. We think this is most appropriate for our application because it is light-weight, easy to use and deploy, and it is well supported, which is convenient since Flask happens to be required for this project.

### Python ###

![python_logo](https://www.python.org/static/img/python-logo.png)

Python is a high-level dynamically-typed language. Most of our server-side logic will be implemented in Python with the help of Flask. This includes code
to serve dynamic pages, make database requests, etc. We will also have Python scripts that will periodically
scrape Marvel's developer API and update our database.

### SQLAlchemy ###
[SQLAlchemy](http://www.sqlalchemy.org/) is a Python abstraction tool for SQL, capable of interfacing with several SQL databases, including MySQL, PostgreSQL, and SQLite. Rather than utilizing the base layer of SQLAlchemy, we have developed a set of models of our data and their relationships via the [Object Relational Mapper (ORM)](http://docs.sqlalchemy.org/en/rel_1_0/orm/tutorial.html).

### MySQL ###
![mysql_logo](https://www.mysql.com/common/logos/logo-mysql-170x115.png)

MySQL is one of the most popular implementations of the SQL standard. It strengths include scalability, performance, and ease of use. It is particularly suited towards web applications, and we have decided that its weaknesses (failure to fully implement the SQL standard, data integrity, concurrent read-writes) are not very relevant to our project. Thus, it is our database of choice.

### Nginx ###
![nginx_logo](https://assets.wp.nginx.com/wp-content/themes/nginx-theme/assets/img//logo.png)

A popular web server with a lot of functionality, we are using Nginx as a load-balancer for our server-side application. It was bundled together with Corina, and it did not require any setup or manual configuration.

### Gunicorn ###
![gunicorn_logo](http://gunicorn.org/images/logo.jpg)

Gunicorn is a web server written in Python. It is compatible with a number of web frameworks, like Flask. This module serves an integral part of our Web stack.

=======
### Bash ###
![bash logo](https://github.com/nickroberts404/cs373-idb/wiki/bash-logo-web.png)

For this first checkpoint, we used a [Bash](https://www.gnu.org/software/bash/) script to scrape data from http://gateway.marvel.com. This turned out to be
less straightforward than anticipated because Marvel implemented their own authentication scheme. Only requests with
a valid public/private key pair and a correct hash of aforementioned keys + a timestamp will be serviced. Since this is a bit more involved than a normal HTTP GET request, we used a script to handle all the mundane details with keys and hashing. Eventually we hope to phase out the use of this script and instead use scripts written in Python, which will be more appropriate once we have a working database.
