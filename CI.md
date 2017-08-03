# Overview
The cartoongrabber project uses [travis-ci](https://travis-ci.org/) as CI server. Travis is linked to the project's github and runs a build on every commit. All that is necessary to achieve this is the file [.travis.yml](https://github.com/philippkrauss/cartoongrabber/blob/master/.travis.yml).

# build status
The current build status of travis-ci is linked into the project's Readme.md. It looks like this: 
[![Build Status](https://travis-ci.org/philippkrauss/cartoongrabber.svg?branch=master)](https://travis-ci.org/philippkrauss/cartoongrabber)

It is available here: https://travis-ci.org/philippkrauss/cartoongrabber.svg?branch=master

# code coverage
The code coverage of the JUnit tests is measured using [jacoco](http://www.jacoco.org/). Travis can be configured to upload coverage info to [codecov.io](https://codecov.io), also a free website that can collect and display coverage info on open source projects for free. The direct link to the cartoongrabber page is https://codecov.io/gh/philippkrauss/cartoongrabber.

The current coverage percentage is also available to be linked into the readme. It looks like this: 
[![Code Coverage](https://img.shields.io/codecov/c/github/philippkrauss/cartoongrabber/master.svg)](https://codecov.io/github/philippkrauss/cartoongrabber?branch=master)

It is available here: https://img.shields.io/codecov/c/github/philippkrauss/cartoongrabber/master.svg

Apart from signing up at codecov.io, the only thing that was necessary on travis side was to add the following lines to .travis.yml:

    after_success:
      - bash <(curl -s https://codecov.io/bash)

