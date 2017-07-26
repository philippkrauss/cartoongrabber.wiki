The second evolution phase of the cartoongrabber project after a CLI is a web based solution. The plan is to have it both running locally as well as hosted online.

A first shot at the solution will be a spring boot web application with on the fly HTML generation.

The following is an unordered list of issues in the current state:

* page is generated on-the-fly, but this takes a long time. This was OK for a CLI, but not for a web page
* logging does not work yet
* introducing yet another template engine (thymeleaf), while there is already one in use (apache velocity)
* InMemoryCartoonCollector is most probably not thread safe at all