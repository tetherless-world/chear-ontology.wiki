The CHEAR ontology build process uses setlr to manage the semantic ETL process of turning ontology fragments and curated tables into a well-described ontology. It takes the following data and aggregates it into a single ontology using the setl description in `setl.ttl`.

  1. **preamble.ttl**: Includes all of the ontology-level metadata, including *owl:imports* and all annotations on the `http://hadatac.org/ont/chear` ontology object.
  2. **Ontology fragments**: All files placed into `ontology.d` are included in the final built ontology.
  3. The following Labkey tables are converted into OWL classes (with appropriate annotations and relations):
    1. LocalAnalytes
    2. LocalAttribute
    3. LocalDetectorType
    4. LocalInstrumentType
    5. LocalMethod
    6. LocalPlatformType
    7. LocalSampleType
    8. LocalSensingPerspective

These RDF graphs are then merged into a single Turtle file using the predefined prefixes described in setl.ttl. The file is placed into build/chear.ttl.

# Validation and Testing

The CHEAR ontology is then run through the following unit tests:

 1. Run the Pellet reasoner over chear.ttl and its import closure to ensure consistency. 
 2. Run the following quality metrics over each of the classes in the import closure:
    1. Does the class have an rdfs:label?
    2. Does the class have a skos:definition?
    3. Is the class a subclass of one of the approved upper level classes?
 3. For each set of sample data:
    1. run the Pellet reasoner over the ontology closure to test consistency
    2. Run each sparql query for the sample data graph and test to see if the results are what is expected.

In the not too distant future, we can attempt to build test coverage metrics for the ontology, such that we make sure there is at least one instance of each type in one of the sample data graphs, and report on uncovered classes.