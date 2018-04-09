## Notes
(F): future, for now it's just an idea but we should develop
things so it will still be possible to add that idea easily,
the more Fs the more distant in the future it is.

## Goals
Point of reference for learning
Main actions/features:
  - explore how topics are interconnected
  - list of resources to learn any given topic
  - learning dependencies
  - (F) study plans for groups of topics

## Automation
Crawler:
  - find new topics
  - find new resources
  - (FFF) study plans for jobs

Ranking:
  - filter spam
  - (F) rank resources by difficulty
  - (FFF) estimate how long it will take to "consume" a resource

## Possible places where we could get resources
  - goodreads
  - google knowledge graph
  - google custom engine
  - youtube
  - arxiv

## User actions
  - explore
  - learn
  - add resources (edit/delete)  --> only within a certain time-frame
  - add topics (edit/delete)  --> only within a certain time-frame
  - bookmark resources
  - follow topics
  - (F) add dependencies to topics
  - (FF) create study plan

## To consider
  - GDPR
  - developer key for API
  - resources feed
  - reports
  - mod area
  - broadcast messages
  - user feedback
  - (F) multiple languages
  - (FF) next resource recommendation
  - (FF) topic recommendation

## Data needed to develop all the things above
  - visited resources/topics: Used for ranking resources or for generating
    suggestions.
  - saved resources: Save resources for later.
  - upvoted resources: You upvote to say "I went through this resource and
    I learned something from it". Maybe we can call it something else?
  - followed topics: Used to get new resources for that topic on your feed.
  - reports: Not sure how we'll manage them yet, but ideally there will be a
    list and mods can go through the reports and check if resources/topics
    are spam or not.
  - added resources/topics/plans/dependencies
  - (FFF) nick (registration): We could show the author of resources/study plans,
    add the possibility to follow a user (get the resources they added on your
    feed), have leaderboards. All to debate and all in a very distant future.
