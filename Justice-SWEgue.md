General information about project blah blah blah.

# Team #
## Team members ##

# Introduction #
## What is the problem? ##

## What are the use cases? ##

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

![yUML diagram](https://github.com/nickroberts404/cs373-idb/wiki/yUML.pnug)

# Tools #
## Front-end ##

## Back-end ##

## Embedding-media services ##

# Hosting #
## How do you set up the Rackspace server? ##
