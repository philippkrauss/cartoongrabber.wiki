# What is redis
[Redis](https://redis.io/) is an in-memory key value store. It can be compared to a giant Java HashMap that stores String keys and different datatypes as values. The datatypes that are used by cartoongrabber are string, integer, set and hash.

# How to get redis
You can either install redis yourself on a linux machine, or you can get a docker image. Redis is not natively available for windows, but docker images are a good alternative here. [This](https://store.docker.com/images/redis) image was used while developing.

# Concepts and datastructures
Since redis is not a traditional SQL database, some concepts specific to key value stores need to be applied. There is no such thing as a table, everything is addressed by its key. Therefore, keys are composed in a way that makes them "feel" like tables. For example, all cartoons are stored in keys labeled "cartoon:<id>".

Housekeeping is an important task when dealing with redis. Since it is an in-memory store, we cannot just keep loading data to it. Apart from that, the Heroku hosted version of redis has a 25 Mb limit. We are mainly storing text, but to avoid running out of memory after some months, housekeeping was implemented right from the start. Redis offers two ways to do this: 

1. By manually deleting individual keys
1. By setting an expiration timeout to individual keys

In case of cartoongrabber, keys are deleted manually. On each insert, the grabber checks if it needs to delete some old cartoons.

# Data model
The following diagram illustrates the data model used by cartoongrabber:

![initial design](https://github.com/philippkrauss/cartoongrabber/blob/master/doc/img/datamodel.JPG)

The set "dates" can be used as an entry point into the data. From here it is possible to reach all other elements by following the links and knowing how the keys are constructed.

To make sure that we don't store too much data, the dates set is limited to 30 elements. Whenever a new element is added, the code checks if it is over the limit and manually identifies and deletes all keys that need to be deleted.