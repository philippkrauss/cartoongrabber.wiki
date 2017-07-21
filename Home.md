# Welcome to the cartoongrabber wiki!

We are using this wiki to document the design principles that are used when building the cartoongrabber project. 

## Introduction
The main goal is to learn about different technologies that we need for our daily work. 

The first technology we want to use is [spring-integration](https://projects.spring.io/spring-integration/), so we will use as many spring-integration features as we can.

## Requirements
Following is an unordered list of requirements for the project. Where possible, the requirements should be addressed using spring-integration.

### functional

* The tool is a simple CLI
* The tool should grab cartoon images from the web
* By default, the tool grabs the cartoon of the current day
* The tool allows to specify a historical date to grab cartoons for
* The list of cartoon sources should be generic and configurable
* adding a new cartoon source must not require code changes, but only a change in configuration
* The tool supports an extensible number of backends that define what to do with the downloaded images
  * The tool supports storing the downloaded images in the file system
  * The tool supports sending the images as email
  * The tool supports sending the images into a slack channel
* The tool should normalize the downloaded images to a common file format, like for example JPG
* The tool should normalize the downloaded images to a common size
* The tool can process any number of sources at the same time
* The sources to download can be specified as CLI parameter
* The tool supports profiles that contain a list of sources to use
* For development, the tool provides a way to test and troubleshoot a new source configuration

### non-functional

* The tool supports logging into a file
