[Justice SWEague](http://sweague.me) implements a subset of the Marvel Comics API, providing RESTful access to a database of comics, characters, and creators.

## Team members ##
**Danny Chen** - I am a senior Computer Science student at UT Austin. Programming is something I'm rather passionate about, despite the fact thatI was only exposed to this discipline in college. I like to spend my time tinkering with C programming, which more often than not ends in frustration and failure. Another favorite pastime of mine is working on Bash scripts that end up taking more time and effort than just manually doing what I was originally intending to do. My strengths include C, Bash, and familiarity with Linux in general. My pet peeves (others might call them weaknesses) include poorly defined specs and protocols, reading code written in dynamically or weakly typed languages, and undefined behavior. I generally prefer working on back-end code, but I do have some experience with Javascript and client-side applications. This summer I will start working full-time at Amazon.

**Benjamin Holder** - I'm a senior studying mathematics and computer science. Prior to coming to the University of Texas, I was in the Navy for five years, stationed overseas in Japan and Qatar. I'm particularly interested in areas at the intersection of mathematics and computer science such as formal methods for software and hardware correctness and computational complexity.

**Nathan Hotz** - Despite that I dislike hot weather, I was born an Austinite. I attended Patton Elementary, Clint Small Middle School, and S. F. Austin High School. I was a member of Boy Scout Troop 448, in which I achieved Eagle Rank. My eagle project was to design and build a rainwater collection system for Clint Small Middle school. While in middle and early high school, I passed time by creating games on the RPG Maker 2000. I began experimenting with C++ in my late high school years before attending the University of Texas at Austin. My interests include intelligence, physics, and philosophy.

**Leslie Rice** - I'm a senior CS and mathematics double major at the University of Texas at Austin. I've lived in Austin for almost all of my life -- still not tired of it. This semester I'm a TA for the operating systems class. I've enjoyed working on data science and web dev projects in the past.

**Nick Roberts** - I'm a senior with a passion for web development and the outdoors. I hope to merge the two and create tech for outdoor enthusiasts. I grew up in a suburb just North of Austin called Cedar Park. In my free time I climb and work on personal projects, and I'm excited to pursue these both after graduation!

# Introduction #

Billy Ray blinked his eyes frantically as his stale sweat blurred his vision and seeped into his dust-covered t-shirt. An overturned, oil-stained box formerly filled with comic books lay on a plank of wood spanning his ceiling joists. About half a dozen other boxes were stacked next to it.

Billy Ray angrily slung the old Spider-Man comic book he had been searching through down the ladder leading to his attic. It landed with a thwack on top of a pile of about 30 other comics. He had been at it for a while.

"Where is it!?", he bellowed angrily. Billy Ray had been searching for his favorite Spider-Man storyline, but could not remember which issue it was in. His meticulously labeled boxes, organized by series and year, were of no direct help to him, and his long search was beginning to take its toll. The thick aroma of cardboard and blown insulation seemed to him to be driving him to the brink of madness.

Spider-Man would know what to do. This thought comforted Billy Ray, and he began singing the Spider-Man theme song to himself. Inspired by the red-and-blue clad hero, he took a leaping step to fetch his next box of comics and crashed through his ceiling's flimsy drywall, breaking both of his ankles and his jaw.

If only Billy Ray had a better way....

## What is the problem? ##
Marvel Comics began over 70 years ago as Timely Comics, and since then has published comics featuring such iconic characters as Spider-Man, Hulk, Iron Man, Captain America, and the X-Men. As of 2016, there are over 8,000 characters in the Marvel library.

In 2014, Marvel released an API providing access to a database composed of entities including comics, their creators, and the characters they feature. The comprehensive dataset provided by Marvel is, in our modest opinion, quite daunting for the casual Marvel fan. For example, Marvel provides details about the individual stories and events portrayed in their comics, possibly more information than a casual user is looking for. If only there were a group of bright, young software engineers, a league if you will, to condense this information into something a little more streamlined for the typical user....

Luckily, we got the idea to do just that. Our application distills the information provided by Marvel into what is really needed, namely characters, comics, and creators. Our goal is to provide a tool that can provide a complete but broad view of the Marvel Universe, one that is easy to use and accessible to users and developers alike.

## What are the use cases? ##

We provide information such as what characters are in the Marvel Universe, what comics they appear in, who contributed to a given comic, and more. We plan on providing a client application that allows users to interactively
query our database as well as a RESTful API for developers who wish to use our data in their own server-side applications.

How might a user use our client application? Imagine that Bob's favorite Marvel Superhero is Iron Man, and he would like to become the world's most knowledgeable Iron Man fan. With our interactive tool he would be a search and a few clicks away from having a complete list of all the comics Iron Man has ever starred in, and Bob could even use it to create his own Iron Man speciality website, and people generations from now could say, "What a fine website the world's most knowledgeable Iron Man fan ran!" Bob would be well equipped to finish his noble task. Later on Bob may realize that the creator of Iron Man, Stan Lee, is in fact his favorite Marvel creator, and decides he wants to read other comics written by Stan Lee. He could then search for all comics and characters created by Stan Lee. Ideally, he would be able to go back and forth from characters to comics to creators and so forth.

We will cater to other developers as well through our API. Examples of applications that can be built by other developers include analysis of aggregate data, such as the average number of comics a particular creator contributed to per year or the average cost of comics in a series over time, and the acquisition of metadata for library usage.

# Design #
## API ##

The base URL for all of our endpoints is http://api.sweague.me

Our API currently consists of 6 endpoints:

1. /comics - lists all comics along with their ids
2. /characters - lists all characters along with their ids
3. /creators - lists all creators along with their ids
4. /comics/{comic_id} - queries details about a comic
5. /characters/{character_id} - queries details about a character
6. /creators/{creator_id} - queries details about a creator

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
| series            | string    | Series Name                                       |
| number_of_creators| number    | Number of creators                                |
| number_of_characters| number  | Number of characters                              |
| number_of_stories | number    | Number of stories                                 |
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
| number_of_stories | number    | Number of stories this character has appeared in  |
| number_of_series  | number    | Number of series this character has appeared in   |
| comics            | array     | List of comics this character has appeared in     |

### /creators/{creator_id} ###
| Name              | Type      | Description                                       |
| ----------------- | --------- | ------------------------------------------------- |
| thumbnail         | string    | URL of a thumbnail image for this creator         |
| id                | number    | Creator id                                        |
| first_name        | string    | Creator's first name                              |
| last_name         | string    | Creator's last name                               |
| number_of_comics  | number    | Number of comics this creator has created         |
| number_of_stories | number    | Number of stories this creator has created        |
| number_of_series  | number    | Number of series this creator has created         |
| comics            | array     | List of comics this creator has created           |

To use our API, simply make an HTTP GET request to one of the endpoints mentioned above.  
For example:  
```
    Request URL: http://sweague.me/creators
    Request Method: GET
```

would get you a list of creators and their ids. You can then select an id {creator_id} from the list and do:
  
```
    Request URL: http://sweague.me/creators/{creator_id}
    Request Method: GET
```

which would give you details about a specific creator. Similarly, this can be done with characters and comics as well.

All client requests and server responses are sent over HTTP. Thus there is no authentication
required and we provide no confidentiality or integrity of the data returned.

The Marvel Comics API unsurprisingly supports only the GET method, as does our API.

## Models ##

We have distilled the data from Marvel into 3 models: Comics, Characters, and Creators. Below is a UML class diagram
illustrating the attributes and the associations between the models:

![yUML diagram](https://github.com/nickroberts404/cs373-idb/wiki/yUML.png)

As you have probably noticed, the model attributes correlate directly with the JSON schemas of our endpoint responses.

There is a many-to-many relationship between comics and characters as well as between comics and creators. Marvel does not have a direct relationship between creators and characters. The many-to-many relationships are managed in SQLAlchemy through a pair of association tables.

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

# Hosting #
## How do you set up the Rackspace server? ##
To set up our server, we followed the steps illustrated by the following tutorials [1](https://getcarina.com/docs/getting-started/getting-started-on-carina/) and [2](https://getcarina.com/docs/tutorials/develop-a-python-web-application/). The first tutorial showed us how to get a containerized application up and running on Carina. First we had to sign up for Carina (free!). We had to create a cluster by way of the Carina Control portal. We connected to the cluster by downloading the cluster zip file and configuring the client. For our application, we are using Nginx for the load balancer, and Python, Flask, and Gunicorn for the app server. Additionally, we had to download the Docker Toolbox and sign up for an account on Docker Hub. We are using Docker on Virtualbox as our local development environment, which is installed as part of Docker Toolbox. The Docker Quickstart Terminal creates a default VM when you first open it, and then we had to source the environment for this VM. We run our application using the docker-compose command, which runs all of the services that make up the application. To deploy on Carina, we used Docker Swarm cluster, which was created when we connected to our cluster. In order to deploy, we have to first initialize the environment and login to Docker Hub. Then we can build and push the application images, which will allow us to be able to pull our application images to each segment on our cluster. Then we can again use docker-compose-up to run the application, but this time specifying the production environment using --file, and -d to keep the application running even when we close the terminal. Whenever we change our application, we have to rebuild our images, push them, and re-run our application. 
