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
