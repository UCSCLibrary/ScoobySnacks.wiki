To be clear, when I say "specification" I mean the details of how to structure and format the metadata configuration file(s) that make up our schema. 

When I sat down to write code to load a metadata schema from memory, I created an ad-hoc configuration file spec to store all of the metadata information I was loading. After some of the conversations we had at Samvera Connect 2017, I updated my specification. I expect us to change this, perhaps completely, but I figured I would present my thoughts and ideas as a starting point.

# Goals / Parameters

## Machine Readable
It should be easy for the appliction to read the metadata profile unambiguously into memory.

## Human Readable
It should be clear to someone reading the file generally what is being defined, even if that person has little familiarity with the specification. It should be straightforward for people with no programming experience to make changes to the specification.

## Comprehensive
Every option pertaining to specific metadata fields should be specified in the configuration files. There should never be a need for application code to mention specific metadata fields.  

# Format: yaml

I propose using yaml files for the metadata specification. This format was designed to be both human readable and machine readable. It is well documented and widely used. 

Because yaml files rely heavily on indentation (with related fields at the same indentation level), they can get very confusing if broken up by a lot of comments. If we use yaml I suggest we keep comments to a minimum, and instead include fields in the specification itself for any necessary explanatory text. This will also make it easier to generate formatted documentation based on the configuration.

# One specification, multiple files

This section deals with which files contain the metadata schema. 

The motivation for this project is be able to share a metadata schema between institutions unambiguously. It is assumed that each institution will want to us a shared configuration that remains unchanged, and apply some local customizations that do not contradict the shared model. 
In the future, we might imagine wanting to use multiple shared models at once, if some of them are for very specific purposes and do not contradict our base model.

My current plan is to allow for multiple metadata files, each of which follows the same specification can contain any of the metadata information. In our use case, there would likely be two files; a shared schema and local customizations. Other implementations could include more. 
When the application is loaded, all of the metadata files are merged into a single metadata schema. 
This merge requires a bit of logic. All classes, properties, etc from each of the files should be included. If two files use the same predicate for different properties, or define the same property twice with different predicates, an error is thrown. 
 
One metadata file is special and will take precedence over the others in all things that can be overridden. This is meant to be the file were we would specify our local customizations to a shared model. There are some options that we do not allow users to overridde, so that the shared schema is actually used (such as a property's predicate). What else should we not be allowed to override from the shared schema? 

Looking ahead, the multi-file framework also gives implementers flexibility in how their schema configuration files look, while retaining a common schema and a high level of portability. This should help different adopters keep these files easy to read and intuitive. 
Depending on the size and nature of the schema that is specified, it might make more sense to define metadata properties in one file and authority classes in another, but in other contexts it might be nicer to have everything in one file. It is even possible to define all the indexing options for all the properties in one file, and define all the presentation options for those same properties in another. Locally, institutions could choose the style that makes the most sense, but it would all follow the same specification. They would therefore generate the same documentation and the same behavior in Hyrax.

# The specification itself
So far, I have recommended putting metadata in multiple yaml-formatted configuration files that are merged together into a single schema. The remainder of this 

There are currently four sections of the specification: properties, work types, classes, and namespaces.

## Properties section

This is the most important section, especially for a shared schema. It defines each metadata property that is used in the system by name. Options can be set for each property, most of which are optional. 

Property options:
- predicate (required)
- definition (required)
- notes
- required
- hidden
- primary
- index_as
- facet
- input
- vocabularies
- etc

### The 'default' property
A property named 'default' can be used to specify default options, which apply all other propertes that do not specify those particular option for themselves. This property is not created in the system.

## Work Type Section

This section specifies which metadata fields are applied to which work types. Currently, each work type is expected to have been defined in the system using Hyrax's work generator. In the future, this may become the place to define work types.
Each work types has a list of metadata properties. Each of these properties is expected to have been defined in the property section above. Some customization can be applied here for each property (e.g. to specify display options for the property, or whether it is required, etc) but important aspects of the property (such as the predicate) cannot be overridden here. 

## Classes Section

This defines classes of objects stored in fedora that are not part of the PCDM. These objects can have their own metadata properties, defined in this section (along with some other class options). 
As in the work types section, each of the properties specified in a class's "properties" section should be defined in the "properties" section. The class's "properties" section should be a simple list of which of these properties to apply to the class. Some customization can be done for each of these properties (e.g. display options, requiredness, etc) but important aspects of the property (such as the predicate) can never be overridden when that property is applied to a class or work type. 

## Namespaces Section

This section allows us to define extra namespaces for RDF predicate URLS beyond those included in the rdf-vocab gem. This gem defines most of the ones we will want to use. Extra namespaces we might want to add include edm, opaque namespace, etc. 

