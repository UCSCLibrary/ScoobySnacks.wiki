This wiki is intended for open discussion, idea sharing, and feedback about how all of this ought to work. 

The goal is to specify everything about our metadata schema in configuration files that are relatively easy to interpret both by humans and computers, and then to read the application's metadata schema directly from those configuration files when the application launches.

One of the primary use cases for this is to facilitate the creation and use of shared metadata schemas, with local customizations that can be maintained separate.
This requires pinning down a **specification** for our metadata config files. I have written up some of my thoughts about this configuration in this wiki, and I am very interested in other people's ideas. By "specification," I mean the details of how to structure and format the metadata configuration file(s) that make up our schema, and how we expect the application to interpret those configuration files. This needs to be well documented and agreed upon for the shared schema to be useful. 



## Development Plans

If we decide to invest more in this gem, three directions of development seem reasonable.

### Hyrax 2

The current gem is based on Hyrax 1. We should create a Hyrax 2 fork in anticipation of upgrading (ucsc plans to start trying out this upgrade relatively soon). This should not require major refactoring, but may require some attention and subtle adjustments. 

### Dog Biscuits 

Dog Biscuits is another Hyrax gem designed to get at a similar problem. I need to look more closely at what it does and does not do, but it seems to have some good features to facilitate the sharing of metadata that we should take advantage of. However, it still relies on generating biolerplate code to implement the schema. We really want our configuration file to directly control the current metadata schema that is loaded in the system, which is what this gem accomplishes. We should look into how we can merge the best aspects of both gems. 

### Automatic documentation creation

Several people have suggested that the same machine-readable configuration files that define the metadata schema should be used to auto-generate human-readable documentation about that schema (so that the documentation must always reflect the actual schema). I know of some systems for automatically generating documentation from code that has specially formatted comments, but have not used any extensively enough to have an opinion on how best to do this. Thoughts?

### Work Types

Currently this code assumes that you have already defined the work types you need using the standard Hyrax work generator.

It would be possible, but somewhat more ambitious, to add the ability to define work types in configuration files in the same way that we define metadata there. This would be convenient for several reasons, and would make setting up a Hyrax application easier, and would save us a lot of boilerplate code.

I need to learn a littel more to make sure this can be done at all with any big technical headaches. Even if it is relatively easy to accomplish, I am ambivalent about whether we should (though it is very tempting to me). It is unclear whether definitions of work types in Hyrax should be part of the metadata schema or the application. 
Also, I am concerned that making this change would intimidate potential adopters of this gem, who might want to share metadata schemas but remain understandably hesitant about refactoring their potentially complex work type code. It may be possible to make this feature optional down the line, if we end up using this gem or an offshoot of it.  

My instinct is that it would not be very daunting to write code that generates work type classes and all their boilerplate code dynamically based on the metadata schema from the configuration files (so that you would never have to run the hyrax work type generator). Of course, work types are more than bundles of metadata predicates; they often have custom functionality attached. The work type classes that are dynamically created based on the configuration file could be set to load optional customization code, so that it developers could extend these classes by creating mixins in their application based on the work type. 
For example, instead of adding code to the "GenericWork" class defined in 'models/generic_work.rb', we would create a file called 'models/generic_work_behavior.rb'. Then if the configuration file defines a work type called GenericWork, we can expect the application to look for and load this file when it creates the GenericWork class. Same thing for forms, presenters, etc. Users could also specify other mixins to include in these classes using options in the configuration file (e.g. when defining a AudioWork, one could specify "lib/MyApp/time_based_functions.rb" as an extra mixing to load).

This would be great for people starting from a brand new hyrax install, but that isn't most of us. We would need to make it relatively easy to refactor existing work type code (of arbitrary complexity) into this new format, or to make it possible to disable this feature easily.

Thoughts welcome!





