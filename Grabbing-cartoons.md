# How to grab cartoons
Grabbing a cartoon usually is a two step process. First, there is a URL pattern that gets you to the page hosting the cartoon for a given date. In case of dilbert.com, this is as follows:

`http://dilbert.com/strip/<yyyy>-<mm><dd>` (example: http://dilbert.com/strip/2017-07-14)

However, this is only the first step. This URL does not give you the image itself. Instead, it gives you a web page that contains a number of other interesting things:

* a direct link to the image (most important)
* other metadata, like 
  * a transcript of the comic
  * the comic title

All those things can be parsed out of the HTML with some very basic regexes. In the dilbert example, you can easily get the image URL with the following regex:

`<meta property="og:image" content="(.*)"\/>`

The regex for title looks quite similar:

`<meta property="og:title" content="(.*)"\/>`

# cartoon grabbing table
This section contains the base URLs and patterns for various cartoon pages. It will be extended and serves us as a base for our cartoon sources

Name | base URL | image regex | title regex 
--- | --- | --- | --- 
dilbert | `http://dilbert.com/strip/<yyyy>-<mm>-<dd>` | `<meta property="og:image" content="(.*)"\/>` | `<meta property="og:title" content="(.*)"\/>`
zits | `http://zitscomics.com/comics/<name-of-month>-<dd>-<yyyy>` | `<meta property="og:image" content="(.*)"\/>` | no title... 
Shit happens (ruthe.de) | `http://ruthe.de/` (does not expose any date in URL) | `<meta property="og:image" content="(.*)"\/>` | no title...
Andy Capp | `http://www.gocomics.com/andycapp/<yyyy>/<mm>/<dd>` | `<meta property="og:image" content="(.*)"\/>` | `<meta property="og:title" content="(.*)"\/>`