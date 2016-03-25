Justice SWEague implements a subset of the Marvel Comics API, providing RESTful access to a database of comics, characters, and creators.

## Team members ##
Danny Chen

Benjamin Holder

Nathan Hotz

Leslie Rice

Nick Roberts

# Introduction #

## What is the problem? ##
Marvel Comics began over 70 years ago as Timely Comics, and since then has published comics featuring such iconic characters as Spider-Man, Hulk, Iron Man, Captain America, and the X-Men. As of 2016, there are over 8,000 characters in the Marvel library.

In 2014, Marvel released an API providing access to a database composed of entities including comics, their creators, and the characters they feature. The comprehensive dataset provided by Marvel is, in our modest opinion, quite daunting for the casual Marvel fan. For example, Marvel provides details about the individual stories and events portrayed in their comics, possibly more information than a casual user is looking for. If only there were a group of bright, young software engineers, a league if you will, to condense this information into something a little more streamlined for the typical user....

Luckily, we got the idea to do just that. Our application distills the information provided by Marvel into what is really needed, namely characters, comics, and creators. Our goal is to provide a tool that can provide a complete but broad view of the Marvel Universe, one that is easy to use and accessible to users and developers alike.

## What are the use cases? ##

We provide information such as what characters are in the Marvel Universe, what comics they appear in, who contributed to a given comic, and more. We plan on providing a client application that allows users to interactively
query our database as well as a RESTful API for developers who wish to use our data in their own server-side applications.

How might a user use our client application? Imagine that Bob's favorite Marvel Superhero is Iron Man, and he would like to become the world's most knowledgeable Iron Man fan. With our interactive tool he would be a search and a few clicks away from having a complete list of all the comics Iron Man has ever starred in. Bob would then be well equipped to finish his noble task. Later on Bob may realize that the creator of Iron Man, Stan Lee, is in fact his favorite Marvel creator, and decides he wants to read other comics written by Stan Lee. He could then search for all comics and characters created by Stan Lee. Ideally, he would be able to go back and forth from characters to comics to creators and so forth.

We will cater to other developers as well through our API. Examples of applications that can be built by other developers include analysis of aggregate data, such as the average number of comics a particular creator contributed to per year or the average cost of comics in a series over time, and the acquisition of metadata for library usage.

# Design #
## API ##

Our API currently consists of 6 endpoints:

1. /comics
2. /characters
3. /creators
4. /comics/{comic_id}
5. /characters/{character_id}
6. /creators/{creator_id}

All these endpoints return a JSON response with the following properties:

### /comics ###
| Name      | Type  | Description                           |
| --------- | ----- | ------------------------------------- |
| comics    | array | list of all comics in our database    |

### /characters ###
| Name          | Type  | Description                               |
| ------------- | ----- | ----------------------------------------- |
| characters    | array | list of all characters in our database    |

### /creators ###
| Name      | Type  | Description                           |
| --------- | ----- | ------------------------------------- |
| creators  | array | list of all creators in our database  |

### /comics/{comic_id} ###
| Name              | Type      | Description                                       |
| ----------------- | --------- | ------------------------------------------------- |
| thumbnail         | string    | URL of a thumbnail image for this comic           |
| id                | number    | Comic id                                          |
| title             | string    | Comic Title                                       |
| issue_number      | number    | Issue Number                                      |
| description       | string    | Description of the Comic                          |
| page_count        | number    | Comic Page Count                                  |
| characters        | array     | List of characters in the comic                   |
| creators          | array     | List of creators of the comic                     |

### /characters/{character_id} ###
| Name              | Type      | Description                                       |
| ----------------- | --------- | ------------------------------------------------- |
| thumbnail         | string    | URL of a thumbnail image for this character       |
| id                | number    | Character id                                      |
| name              | string    | Character name                                    |
| description       | string    | Description of the Character                      |
| number_of_comics  | number    | Number of comics this character has appeared in   |
| comics            | array     | List of comics this character has appeared in     |

### /creators/{creator_id} ###
| Name              | Type      | Description                                       |
| ----------------- | --------- | ------------------------------------------------- |
| thumbnail         | string    | URL of a thumbnail image for this creator         |
| id                | number    | Creator id                                        |
| first_name        | string    | Creator's first name                              |
| last_name         | string    | Creator's last name                               |
| number_of_comics  | number    | Number of comics this creator has created         |
| comics            | array     | List of comics this creator has created           |

To use our API, simply make an HTTP GET request to one of the endpoints mentioned above.  
For example:  
```
    Request URL: http://sweague.me/creators
    Request Method: GET
```

All client requests and server responses are sent over HTTP. Thus there is no authentication
required and we provide no confidentiality or integrity of the data returned.

## Models ##

We have distilled the data from Marvel into 3 models: Comics, Characters, and Creators. Below is a UML class diagram
illustrating the attributes and the associations between the models:

![yUML diagram](https://github.com/nickroberts404/cs373-idb/wiki/yUML.png)

As you have probably noticed, the model attributes correlate directly with the JSON schemas of our endpoint responses.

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

[Flask](http://flask.pocoo.org/) is a web framework written in Python. We think this is most appropriate for our application because it is light-weight, easy to use and deploy, and it is well supported.

### Python ###

Most of our server-side logic will be implemented in Python with the help of Flask. This includes code
to serve dynamic pages, make database requests, etc. We will also have Python scripts that will periodically
scrape Marvel's developer API and update our database.

### SQLAlchemy ###
[SQLAlchemy](http://www.sqlalchemy.org/) is a Python abstraction tool for SQL, capable of interfacing with several SQL databases, including MySQL, PostgreSQL, and SQLite. Rather than utilizing the base layer of SQLAlchemy, we have developed a set of models of our data and their relationships via the [Object Relational Mapper (ORM)](http://docs.sqlalchemy.org/en/rel_1_0/orm/tutorial.html).

## Embedding-media services ##
What is supposed to be here?

# Hosting #
## How do you set up the Rackspace server? ##
