GRASP queries are stored in ".SQF" files which are not actual
SPARQL *text* files, but instead store all the information required to regenerate
the query for editing within GRASP, including information about the graphical layout of the
"Where clause" specification, and a bit of metadata that contains a query title
for display, and metadata information about where the SPARQL server is that
this query can be run against. Thus, one uses GRASP by creating an SQF file,
using GRASP's tools to create the query specification, and then exporting it
from GRASP as an actual SPARQL text you can run with a SPARQL processor.

As mentioned above, GRASP comes with the information
necessary to run queries against the DPRR and POMS RDF servers. Look later in
this presentation to find out how to set up GRASP to work against other RDF
servers. For now, we'll build a query that runs against the POMS dataset. There
is documentation about the POMS data as RDF at <htts://www.poms.ac.uk/rdf/doc>. 
From there open the *PoMS Ontology* tab.

POMS data is based on historic legal charters, so much of
its data is about transactions between people involving possessions (mainly
land). We'll create a query that counts the number of transactions that appear
in the dataset for each type of transaction.

The first step, then, is to create a new SQF file. After
starting GRASP you will find under the File menu the option "Create new SPARQL
File". Choose this. A small dialogue box will appear:

![Figure image002.png](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image002.png)

Click on the "Browse..." button to use your operating system's
standard "create new file" display to place and name a new file. Having done
that, choose the "PoMS RDF Server" as the appropriate RDF Server for this
query. Finally, specify a query title. A suitable title will help you
remember what the query does! After this is done, the box should look much
like this:

![Figure image003.png](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image003.png)

Choose "Finish" to create the new file. The screen will now
look like this:

![Figure image004.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image004.jpg)

The classes view area to the right will now contain a list
of classes. GRASP generated this by taking the data from the Ontology that is
associated with the PoMS dataset. Here we see the list of classes simply
organised by their name, but one can also request that the list be presented
hierarchically

The first step is to put some graphical components representing relevant classes into GRASP's
graphical Where Clause area. Our query is about transaction types, so a next
step is to find the class ":TransactionType" in the list of classes. Scroll
down until it appears in the list. Then drag its name from the class list into
somewhere in the "Where Clause" space. The result will look like this:

![Figure image005.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image005.jpg)

The box showing now in the Where Clause area displays the
class name on the top, and a proposed SPARQL VarName for this class (for the
URI's that are associated with instances of this class) on the bottom. GRASP
will generate a suggestion VarName here, but you can double-click on it to have
a change to change the name if you wish. Note that in the where clause area GRASP always shows VarNames
in a box with a purple border.

In this dataset each transaction that it records results in
a "Transaction Factoid": a class with the name ":TransactionFactoid". So, this
class also needs to be involved in this query. Locate it and drag it to the
Where Clause area: dropping it to the right of the :TransactionType component:

![Figure image006.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image006.jpg)

Note that in addition to the :TransactionFactoid component
appearing, a labelled line appears connecting the two classes. This line
represents the ":isTransactionType" property that is specified in the PoMS
Ontology as a object property that connects :TransactionFactoid instances to
:TransactionType instances. GRASP automatically introduces it since it found
out about this property from the ontology, and it is useful to have it here.Â 
However, if it is unwanted, you can simply choose it and delete it with the
"Delete" key.

The ontology tells us that the name for each instance of a
Transaction Types is provided in the ":hasName" property. We need to add to
the where clause a reference to the ":hasName" property, and specify a VarName
for its value. To do this, place the pointer at the ":TransactionType"
component and summon the contextual menu by pushing the right mouse button. The
"Add Variables" option will appear, and if you click on it you will see the
list of data properties that GRASP knows are associated with the
"TransactionType" class:

![Figure image007.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image007.jpg)

GRASP generates the list of relevant properties by
consulting the Ontology associated with this dataset. Choose "Add variable for
Property :hasName", and GRASP will then show the following:

![Figure image008.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image008.jpg)

A reference to the value of property :hasName for each
:TransactionType has been added, and given the VarName "hasName". Note the
purple border, to show that this is a VarName that has been added to the query.

Having now defined the graph structure required for the
query, it is time to shift our attention to the select clause component. The
area for this is directly above the graph-oriented where class area we've just
been working in.

As a first step we will simply display the type name and
transaction/factoid URI for all selected transactions. Thus we need the
hasname and transactionfactoid VarNames to appear in the select clause. To do
this, drag the two items into the selection area. The result will be this:

![Figure image009.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image009.jpg)

The query can now be run. The simplest way to do this is to
click on the "WWW" button that one finds in the cream coloured area at the
right end. This causes GRASP to launch a browser, transform the graphical
query into SPARQL, and execute it against the POMS RDF server. On my machine
the result is:

![Figure image010.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image010.jpg)

A useful minor modification, to order the results by the
Transaction Type name can be achieved by double clicking on the Order box below
the hasname entry in the selection area, and choosing "Ascending":

![Figure image011.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image011.jpg)

Finally, we need to turn this query into one that counts the
number of transaction factoids for each transaction type. To do this one must
invoke SPARQL's Aggregate mechanisms. To do this here one needs to make a few
changes in the select clause area:

* First, double click on the Aggregate box in the
transactionfactoid area. A drop down box will appear: choose "count". This
results in a proposed varName being created for the count.Â  You can double
click in the AggName area to change it if you want.

* Then, ensure that data is grouped by the name by choosing
"group by" in the Aggregate area for variable hasname.

* Finally, it will be useful to sort the results in descending
order by the count. In the select clause area, remove the order setting for
hasname, and set the order as "descending" under transactionfactoid instead:

![Figure image012.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image012.jpg)

Now, you can run the revised query again by pushing the "WWW" button.

You can see the actual SPARQL query that is generated by
GRASP by asking it to send it to the clipboard and then pasting it in
somewhere. If one does this one sees:

    # Number of transactions for each type of transaction
    # for https://www.poms.ac.uk/rdf/endpoint/ (PoMS RDF Server)>
    # 13 Jul 2022 09:41:38
    
    PREFIX : <https://www.poms.ac.uk/rdf/ontology>
    SELECT ?hasname ( COUNT( ?transactionfactoid ) AS ?transactionfactoid_count )
    WHERE { ?transactionfactoid a :TransactionFactoid ;
        :isTransactionType ?transactiontype .
    ?transactiontype a :TransactionType ;
        :hasName ?hasname . }
    GROUP BY ?hasname
    ORDER BY DESC(?transactionfactoid_count )


This is a good moment to save the GRASP query as it now is
by either choosing "Save" from the File Menu or using the ^S keyboard
shortcut.
