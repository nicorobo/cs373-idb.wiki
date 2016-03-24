Justice SWEgue implements a subset of the Marvel Comics API, providing RESTful access to a database of comics, characters, and creators.

# Team #
Danny Chen

Benjamin Holder

Nathan Hotz

Leslie Rice

Nick Roberts

# Introduction #
Marvel Comics began over 70 years ago as Timely Comics, and since then has published comics featuring such iconic characters as Spider-Man, Hulk, Iron Man, Captain America, and the X-Men. As of 2016, there are over 8,000 characters in the Marvel library.

In 2014, Marvel released an API providing access to a database composed of entities including comics, their creators, and the characters they feature.

The API does not provide access to the comics themselves, though images associated with entities may be included. Additionally, users are restricted to 3,000 API calls per day. Thus, the platform is best suited for applications that store data locally and do not require frequent updating.

Examples of such applications include analysis of aggregate data, such as the average number of comics a particular creator contributed to per year or the average cost of a comics in a series over time, and the acquisition of metadata for library usage.

# Design #
API

![yUML diagram](https://github.com/nickroberts404/cs373-idb/wiki/yUML.png)

# Tools #
front-end

back-end

embedding-media services

# Hosting #
How do you set up the Rackspace server?
