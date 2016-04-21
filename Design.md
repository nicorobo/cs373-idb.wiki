# Design #
## API ##

[Check out our APIary docs!](http://docs.justicesweague.apiary.io/#)

The base URL for all of our endpoints is http://sweague.me/api

Our API currently consists of 6 endpoints:

1. /comics - lists all comics along with their ids
2. /characters - lists all characters along with their ids
3. /creators - lists all creators along with their ids
4. /comic/{comic_id} - queries details about a comic
5. /character/{character_id} - queries details about a character
6. /creator/{creator_id} - queries details about a creator
7. /search/{search_terms} - matches all comics, characters, and creators based on search terms

All these endpoints return a JSON response with the following properties:

### /comics ###
| Name      | Type  | Description                           |
| --------- | ----- | ------------------------------------- |
| comics    | array | list of all comics in our database    |
| count     | number| total number of results               |

### /characters ###
| Name          | Type  | Description                               |
| ------------- | ----- | ----------------------------------------- |
| characters    | array | list of all characters in our database    |
| count     | number| total number of results               |

### /creators ###
| Name      | Type  | Description                           |
| --------- | ----- | ------------------------------------- |
| creators  | array | list of all creators in our database  |
| count     | number| total number of results               |

### /comic/{comic_id} ###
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

### /character/{character_id} ###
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

### /creator/{creator_id} ###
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

### /search/{search_terms} ###
|Name               | Type      | Description                                       |
| ----------------- | --------- | ------------------------------------------------- |
| characters_and    | array     | array of characters matching all the search terms |
| characters_or     | array     | array of characters matching one or more search terms |
| comics_and        | array     | array of comics matching all the search terms |
| comics_or         | array     | array of comics matching one or more search terms |
| creators_and      | array     | array of creators matching all the search terms |
| creators_or       | array     | array of creators matching one or more search terms |

See the APIary docs for more detailed schemas of the JSON responses.

To use our API, simply make an HTTP GET request to one of the endpoints mentioned above.  
For example:  
```
    Request URL: http://sweague.me/api/creators
    Request Method: GET
```

would get you a list of creators and their ids. You can then select an id {creator_id} from the list and do:
  
```
    Request URL: http://sweague.me/api/creator/{creator_id}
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

## Search Capability ##

We added a search capability to allow users to search through our database. The result of the search is a list of links to comics, characters, and/or creators. With multi-word search, "and" results come before "or" results. We implemented this by making a call to our API <code>/api/search/search-term</code>. We search through our database for Character, Comic, and/or Creator attributes that contain the search term. If there are multiple words in the search term, we search for "and" results by searching for the entire search term, and "or" results by searching for individual words. We make use of SQLAlchemy's <code>or_</code> and <code>and_</code>. An example is as follows:

<code>Character.query.filter(or_(Character.name.contains(search_term), Character.id.contains(search_term))).all()</code>

<code>Character.query.filter(and_(or_(*[or_(Character.name.contains(term), Character.id.contains(term)) for term in search_terms])), and_(Character.name.contains(search_term)==False, Character.id.contains(search_term)==False).all()</code>

However, we include all of the possible attributes for each model. 

In order to contextualize the results, we used ReactJS to highlight search terms. We made a component in <code>text.js</code> that takes parameters <code>name</code> (attribute text that we need to style to highlight search terms), <code>query</code> (the search term), <code>attr</code> (the model attribute). This allows us to search through <code>name</code> for each <code>query</code> and add the <code>result</code> class (which adds bold and background color) to certain words. We created a component <code>SearchBar</code> in <code>searchbar.js</code> which takes user input and makes an API call to search with the query. 