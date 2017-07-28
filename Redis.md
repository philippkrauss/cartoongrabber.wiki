# What is redis
[Redis](https://redis.io/) is an in-memory key value store. It can be compared to a giant Java HashMap that stores String keys and different datatypes as values. The datatypes that are used by cartoongrabber are string, integer, set and hash.

# Concepts and datastructures
Since redis is not a traditional SQL database, some concepts specific to key value stores need to be applied. There is no such thing as a table, everything is addressed by its key. Therefore, keys are composed in a way that makes them "feel" like tables. For example, all cartoons are stored in keys labeled "cartoon:<id>".

Housekeeping is an important task when dealing with redis. Since it is an in-memory store, we cannot just keep loading data to it. Apart from that, the Heroku hosted version of redis has a 25 Mb limit. We are mainly storing text, but to avoid running out of memory after some months, housekeeping was implemented right from the start. Redis offers two ways to do this: 

1. By manually deleting individual keys
1. By setting an expiration timeout to individual keys

In case of cartoongrabber, keys are deleted manually. On each insert, the grabber checks if it needs to delete some old cartoons.

# Data model
The following diagram illustrates the data model used by cartoongrabber:

![initial design](https://github.com/philippkrauss/cartoongrabber/blob/master/doc/img/datamodel.JPG)

