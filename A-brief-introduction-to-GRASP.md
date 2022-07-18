Welcome to the grasp-repo wiki!

Grasp (*GRA*phical *SP*arql query builder) allows select-type
SPARQL queries to be built in a network graph environment that can then be
exported as standard SPARQL. GRASP is written in RCP-oriented Eclipse Java,
and can either operate standalone, or as a set of plugins in the Eclipse
framework. It requires at least Java 1.8 to be available to run.

It meant to operate where there is:

* RDF data that is served over the internet and has a SPARQL query
processor that meets W3C standards, and

* An OWL Ontology that describes the data. GRASP exploits the
class/subclass expression, and the property domain/range and data/object
expressions within the ontology.

A "RDF Server" metadata mechanism in GRASP allows a set of
RDF data in terms of URLs for SPARQL processor access and location (either remote
or from a local file) for the OWL ontology. Users can name the various
server/ontology sites that they are interested in, and then build queries that
exploit these servers. GRASP comes with metadata already preloaded for two
sets of data:

* DPRR (Digital Prosposography of the Roman Republic), whose RDF
server is at <https://romanrepublic.ac.uk/rdf>,
and

* POMS (People of Medieval Scotland), whose RDF server is at <https://www.poms.ac.uk/rdf>.

... but a user can add metadata for other servers that will
allow him/her to exploit them instead.

In operation GRASP looks like this:

![Figure image001.png](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image001.png)

* To the right is the list of classes as defined in the associated
OWL Ontology. The list can be shown either as a flat list (sorted by name), or
hierarchically according to the class-subclass structure. Classes can be
dragged from this list into the building area

* To the left is the larger area for building the SPARQL query. In
it are three areas.

* The **bottom area** labelled in the diagram as 'SPARQL "Where"
clause' is where the materials for the "where" clause are created. The graph
model is used as the basis for assembly.

* The **middle area** (labelled 'SPARQL "Select" clause') is
where materials for the "select" clause are assembled. SPARQL VarName items
can be dragged from the Where Clause area here to include them in the Select
clause. Sorting options and aggregates are also supported.

* The **top cream-coloured area** contains four areas containing
information related to the query. From the leftâ€¦

* The first large box to the left displays metadata that is stored
in SQF files that GRASP uses and that are associated with the query, including
a title for the query and information about where the server and ontology is
that supports this query. 

* The second smaller box next right allows "distinct", "limit" and
"offset" values to be set.

* The third box provides support for the use of automatic graph
layout algorithms (provided by the Zest platform).

* The fourth and final box contains three buttons both of which
manage the transformation of a constructed query into conventional SPARQL. The
top one puts the generated SPARQL query into the clipboard from whence it can
be pasted into a document or web page. The middle run launches a web browser
and runs the query, so that the browser thus created will display the results. The bottom run exports the material into a text file as standard SPARQL.

The page [A first query](A-first-query) attached to this wiki shows you how to build a simple query in GRASP. 
