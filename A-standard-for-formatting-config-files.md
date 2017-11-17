Metadata configuration files may contain four top level sections: Schema files, Properties, Classes, Work Types, and Namespaces. Each is interpreted separately and serves a separate function. The general structure of a metadata config file is therefore:

```yaml
schema_files:
  ** other metadata schema files to load go here**
properties:
  ** property definitions go here**
classes:
  ** class definitions go here**
work_types:
  ** work type properties assigned here**
namespaces:
  ** additional RDF namespace defined here**
```

# Schema Files Section

When a metadata file is loaded, the "Files" section is interpreted first. This section includes a list of filenames to load. Each is assumed to be another metadata schema file formatted according to these same rules. The files are loaded in order. When each file is loaded, it may override some settings defined by the previously loaded files. The order of loading may therefore be important. Files loaded later take precedence. 

A simple schema files section might look like this:

```yaml
schema_files:
  - 'metadata/shared_core_schema.yml'
  - 'metadata/samvera_geospatial_properties.yml'
```

The metadata schemas from all the loaded files are merged together. Deciding exactly how this merge should take place is the main source of complexity in this gem.

Many settings may be overridden by other files, but others (such as the predicate associated with a property) cannot ever be changed once defined. Therefore, no files may contradict one another about a given property's predicate or reuse a previously defined predicate without creating an error.