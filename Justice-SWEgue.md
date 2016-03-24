Justice SWEgue implements a subset of the Marvel Comics API, providing RESTful access to a database of comics, characters, and creators.
=======
## Team members ##
Danny Chen

Benjamin Holder

Nathan Hotz

Leslie Rice

Nick Roberts

# Introduction #

## What is the problem? ##
Marvel Comics began over 70 years ago as Timely Comics, and since then has published comics featuring such iconic characters as Spider-Man, Hulk, Iron Man, Captain America, and the X-Men. As of 2016, there are over 8,000 characters in the Marvel library.

In 2014, Marvel released an API providing access to a database composed of entities including comics, their creators, and the characters they feature.

## What are the use cases? ##
The API does not provide access to the comics themselves, though images associated with entities may be included. Additionally, users are restricted to 3,000 API calls per day. Thus, the platform is best suited for applications that store data locally and do not require frequent updating.

Examples of such applications include analysis of aggregate data, such as the average number of comics a particular creator contributed to per year or the average cost of a comics in a series over time, and the acquisition of metadata for library usage.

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
| number_of_stories | number    | Number of Stories in the comic                    |
| characters        | array     | List of characters in the comic                   |
| creators          | array     | List of creators of the comic                     |

### /characters/{character_id} ###

### /creators/{creator_id} ###

![yUML diagram](https://github.com/nickroberts404/cs373-idb/wiki/yUML.png)

# Tools #
## Front-end ##

## Back-end ##

## Embedding-media services ##

# Hosting #
## How do you set up the Rackspace server? ##
