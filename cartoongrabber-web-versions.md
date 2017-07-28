The second evolution phase of the cartoongrabber project after a CLI is a web based solution. The plan is to have it both running locally as well as hosted online.

This version of the application is integrated with heroku. See additional on page [[heroku-integration]] or see it live at https://cartoongrabber.herokuapp.com/cartoons.

# Version 1
A first shot at the solution is a spring boot web application with on the fly HTML generation. While this solution has a lot of drawbacks, it was still implemented as a first shot and is still reachable under the path `/simplecartoons`. Since the cartoons are grabbed "on the fly", loading this page takes a relatively long time.

# Version 2
A second, more sophisticated version of the web based solution is actually a combination of the CLI and the web. It consists of a [redis](https://redis.io/) backend that stores the cartoons inside a redis. Heroku provides a free redis addon which can very easily be integrated. See page [[redis]] for more info about how redis is used and how to set it up locally.

In addition to the redis addon, the second version also uses the scheduler addon to trigger download of new cartoons once a day.

As an entry point to the web application, you can browse to the root URL. From there, you are directed to a controller that lists the available dates. That page also contains links to the cartoons for those dates.

HTML is still very limited in this version - the main focus was not on making it look nice, but on making it work well :-)