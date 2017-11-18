This wiki is intended for open discussion, idea sharing, and feedback about how all of this ought to work. 

The goal is to specify everything about our metadata schema in configuration files that are relatively easy to interpret both by humans and computers, and then to read the application's metadata schema directly from those configuration files when the application launches.

One of the primary use cases for this is to facilitate the creation and use of shared metadata schemas, with local customizations that can be maintained separate.
This requires pinning down a **specification** for our metadata config files. I have written up some of my thoughts about this configuration in this wiki, and I am very interested in other people's ideas. By "specification," I mean the details of how to structure and format the metadata configuration file(s) that make up our schema, and how we expect the application to interpret those configuration files. This needs to be well documented and agreed upon for the shared schema to be useful. 


