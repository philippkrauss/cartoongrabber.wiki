##### Table of Contents  
[Version 1](#v1)  
[Version 2](#v2)  

This is the initial design of the cartoongrabber-cli:

![initial design](https://github.com/philippkrauss/cartoongrabber/blob/master/doc/img/initialdesign.JPG)

  
<a name="v1"/>

# Version 1
## Goal
The goal of version 1 is to get the tool to download one single cartoon and store it in a filesystem location. The following is a diagram showing the spring-integration setup:

![version 1](https://github.com/philippkrauss/cartoongrabber/blob/master/doc/img/cartoonGrabber-v1.jpg)

## Responsibilities

### CLI
The CLI does CLI parsing and invokes the application. It is the main entry point invoked by the user

### GrabberService
The GrabberService is a spring-integration gateway. It serves as the entry point into the world of spring-integration.

### inputChannel
This channel transports objects of type String

### SourceToDefinitionTransformer
The SourceToDefinitionTransformer is a spring-integration transformer. Its task is to load the definition of a cartoon based on its name

### definitionChannel
This channel transports objects of type SourceDefinition

### DefinitionToCartoonTransformer
The DefinitionToCartoonTransformer is a spring-integration transformer. Its task is to load the actual cartoon data based on its definition

### cartoonChannel
This channel transports objects of type CartoonStrip

### FileCollection
The FileCollection is a spring-integration service-activator. Its task is to store the cartoon strip in the filesystem below a given base path.

<a name="v2"/>

# Version 2
## Goal
There are two goals for version 2: 
* The ability to process all cartoons at once 
* An HTML backend
* a proper CLI parser with help output

![version 2](https://github.com/philippkrauss/cartoongrabber/blob/master/doc/img/cartoonGrabber-v2.JPG)

## New components in version 2

### SourceSplitter
The SourceSplitter is a spring-integration splitter. It splits one message containing multiple sources into multiple messages, each containing one source. It also expands the special string "all" into all available sources.

### CartoonAggregator
The CartoonAggregator is a spring-integration aggregator. It aggregates multiple cartoons into a list of cartoons, so that the backends can process them together. This is required to write all cartoons into one HTML file, as opposed to storing each cartoon individually.

### HtmlCollection
The HtmlCollection is a spring-integration service-activator. Its task is to create a HTML file referencing the cartoon URLs and store this in the filesystem below a given base path.

### CLI parsing
CLI parsing is done using [jopt-simple](https://pholser.github.io/jopt-simple/), for its integration into spring