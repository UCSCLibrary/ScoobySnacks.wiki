# One specification, multiple files

The motivation for this project is be able to share a metadata schema between institutions unambiguously. Each institution intends to use a communally-managed shared configuration, and then apply some local customizations. Any local customizations should not be allowed to contradict the shared model in any important way. We need to define exactly which local customizations are allowed when using a shared model; although it is intuitive in most cases how this should work, we cannot test that the software works the "right way" unless we write down very precisely what the right way should be (and I'd appreciate y'all's input/assistance on that).

My current plan is to allow for multiple metadata config files, each of which follows the same specification. Each file can contain any of the metadata information we can define. In our initial use case, each application would likely have two such config files at minimum: a shared schema file and a local customization file. Other implementations could include more.
 

## Merging config files
When the application is loaded, all of these config files are merged into a single metadata schema. 
There are rules for how this merge takes place. Again, it is usually intuitive how this merge ought to work, and I have mostly written the code to work this way, but we should pin the expected functionality down in detail in order to make sure the code works this way. 

Currently, the merge works as follows. One metadata file is special and generally takes precedence over the others; this is meant to contain local customizations. All of the other (shared) config files are also loaded, but currently there is no guarantee which will override which (for options that allow overriding). 
Work types, properties, and authority classes can be defined in any file. When properties defined in different classes share the same name, they are assumed to be the same property and the options from both file are applied. There are also rules enforced regarding predicates. First, each property must have exactly one predicate definition across all files. It never allowed to override a predicate, and doing so will throw an error. Second, no two properties may share a predicate. Attempting to do so will currently show a warning (but should throw an error). 

Open question: what else should we not be allowed to override from the shared schema? 

## flexibility
Looking ahead, this multi-file framework also gives implementers flexibility in how their schema configuration files look, while retaining a common schema and a high level of portability. This should help different adopters keep these files easy to read and intuitive. 
Depending on the size and nature of the schema that is specified, it might make more sense to define metadata properties in one file and authority classes in another, but in other contexts it might be nicer to have everything in one file. It is even possible to define all the indexing options for all the properties in one file, and define all the presentation options for those same properties in another. Locally, institutions could choose the style that makes the most sense, but it would all follow the same specification. They would therefore generate the same documentation and the same behavior in Hyrax.
