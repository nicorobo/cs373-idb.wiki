For our planning poker session, we used [PlanIT Poker](http://www.planitpoker.com/).

The purpose of planning poker is an exercise designed to develop a team's ability to judge the difficulty of a task. The procedure starts with team members creating "stories", or minor tasks to complete. The stories should be smaller parts of a larger whole, and should be small enough to finish relatively quickly, as the exercise is directed towards teams which use scrum in their software development. For any given story, each team member will estimate a difficulty value on a fibonacci-based scale. The difficulty estimate is only intended to give other group members an idea of how difficult the voter believes the question to be, and the scale of the answer is arbitrary. The fibonacci scale is intended to cover for the fact that as the scale of a given task increases, the difficulty in accessing the scale of that task also increases. The goal of the exercise is that after enough iterations, the team will become better at giving estimates that correspond to the time it takes to complete a given task, and that the team members will collectively become more consistent in their estimates.

In this particular instance, our team picked stories related to our current project, so that we could quickly see if our estimates correspond to how hard it was to implement the stories in question. We chose ten stories related to the third phase of implementing our Justice SWEague website, and each gave estimates on how difficult we thought the problem was. The results are as follows:

#Estimates#
|  #  | Description                                                     | Danny | Ben | Leslie | Nathan | Nick |
| --- | --------------------------------------------------------------- | ----- | --- | ------ | ------ | ---- |
|  1  | As a developer, I want the API to be well documented, so I don't have to spend much time figuring out how to use it.  | 8     | 5   | Coffee | 2      | 5    |
|  2  | As a user, I want my search term to be highlighted in the results, so I can better understand its context.| 20 | 2 | 20 | 5 | 13 | 
|  3  | As a user, I would like the website to work well on my phone because I always need Marvel information when I'm away from the computer. | 40 | 5 | 3 | 40 | 20 |
|  4  | As a user, I would like information displayed in an easy to navigate way, so I can quickly find interesting content. | 13 | 3 | 8 | 5 | 10 |
|  5  | As a developer, I want an easy to consume RESTful API so I can implement Marvel information into my own website. | 3 | 8 | 8 | 8 | 10 |
|  6  | As a user, I don't want to see all of the results on the same page, because it would be overwhelming. | 3 | 2 | 40 | 20 | 40 |
|  7  | As a user, I want to learn more about the team that built this website so I can consider them for future work. | 1 | 1 | 0.5 | 2 | 1 |
|  8  | As a user, I want to discover related comics, characters, and creators when reading about a subject. | 20 | 20 | 5 | 8 | 10 |
|  9  | As a user, I want to be able to filter the content using keywords so I don't have to scroll too much. | 20 | 5 | 40 | 5 | 40 |
|  10 | As a user, I want to sort information by name, title, and other attributes. | 2 | 2 | 40 | 8 | 10 |

# Implementation #

## As a developer, I want the API to be well documented, so I don't have to spend much time figuring out how to use it. ##
> Estimate: Coffee
>
> Implementation Time: 3

## As a user, I want my search term to be highlighted in the results, so I can better understand its context. ##
> Estimate: 20
>
> Implementation Time: 6

## As a user, I would like the website to work well on my phone because I always need Marvel information when I'm away from the computer. ##
> Estimate: 40
>
> Implementation Time: 10.5

We initially experienced some difficulty with the website rendering properly on WebKit-based browsers because they did not fully support the most recent version of ECMAScript. The pages simply did not render at all. After some tweaking of the front-end tools, everything went smoothly.

## As a user, I would like information displayed in an easy to navigate way, so I can quickly find interesting content. ##
> Estimate: 13
>
> Implementation Time: 13

## As a developer, I want an easy to consume RESTful API so I can implement Marvel information into my own website. ##
> Estimate: 8
>
> Implementation Time: 10

A next step on the implementation of the API would be to introduce a rate limiting scheme to mitigate potential abuse of the system.

## As a user, I don't want to see all of the results on the same page, because it would be overwhelming. ##
> Estimate: 40
>
> Implementation Time: 8.5

## As a user, I want to learn more about the team that built this website so I can consider them for future work. ##
> Estimate: 1
>
> Implementation Time: 1.5

## As a user, I want to discover related comics, characters, and creators when reading about a subject. ##
> Estimate: 20
>
> Implementation Time: 3

## As a user, I want to be able to filter the content using keywords so I don't have to scroll too much. ##
> Estimate: 5
>
> Implementation Time: 4.5

## As a user, I want to sort information by name, title, and other attributes. ##
> Estimate: 2
>
> Implementation Time: 9
