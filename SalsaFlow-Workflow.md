# Modelling the World #

SalsaFlow workflow is based on the idea that there are stories (or issues, or tickets, call these animals whatever you want) that people are working on to implement what is to be implemented.

These stories are then from time to time grouped into releases that can be, well, released and deployed. You need to make the client happy, right?

# Stories #

In this section we describe how to implement stories as inserted in the issue tracker.

## Starting a Story ##

So, let's say that someone created a story in the issue tracker. Once such a story is there, people can call `salsaflow story start` to start working on the chosen story. This command asks a few questions and then it assigns you to the story and marks the story as started in the issue tracker. It will also create a feature branch for you unless you explicitly tell it not to.

## Posting a Code Review Request ##

Code review is a compulsory step in the development process right now. You cannot disable it. So, once your story is finished, you are expected to post a review request for your changes.

Well, it's not all that simply, but it's reasonably simple.

# Releases #

## Hotfixes ##