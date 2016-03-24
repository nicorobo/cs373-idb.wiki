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
| Name              | Type      | Description                                       |
| ----------------- | --------- | ------------------------------------------------- |
| thumbnail         | string    | URL of a thumbnail image for this character       |
| id                | number    | Character id                                      |
| name              | string    | Character name                                    |
| description       | string    | Description of the Character                      |
| number_of_comics  | number    | Number of comics this character has appeared in   |
| number_of_stories | number    | Number of Stories this character has appeared in  |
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
| comics            | array     | List of comics this creator has created           |

![yUML diagram](https://github.com/nickroberts404/cs373-idb/wiki/yUML.png)

# Tools #
## Front-end ##

## Back-end ##

## Embedding-media services ##

# Hosting #
## How do you set up the Rackspace server? ##
