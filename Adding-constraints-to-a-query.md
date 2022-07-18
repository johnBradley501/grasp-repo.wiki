GRASP recognises two kinds of SPARQL constraints on
selection of data:

* **Instance Constraint**: When a set of entities can only be
selected who have an object property set to a particular instance

* **Data value constraint**: When a set of entities can only be
selected when a data property meets a given criteria (e.g. a date range).

### Adding an Instance Constraint

It turns out that many legal charters in PoMS have multiple
transactions contained within them, one of which will be the primary
transaction, and the rest will be subsidiary to it in various ways. In PoMS the
primary transaction is identified by associating the "Primary Transaction"
instance of :TransactionOption to it. We can thus filter our data to select
only primary transactions by adding a constraint that specifies that only
transactions that have ":hasTransactionOption" pointing to the instance of the
"Primary Transaction" are to be included.

Adding an instance constraint like this is a two step
process in GRASP:

* First one uses the GRASP constraint operation to add a
reference to the relevant object property for the instance class (for this
example, the property ":hasTransactionOption" for Transaction Options).

* Then, one chooses the particular instance from the list of
instances of that class that GRASP can generate for you.

Here we are adding an instance constraint for
":hasTransactionOption" to ":TransactionFactoid", so (first step) point at
TransactionFactoid, click with the "other" mouse button to bring up the
contextual menu, and choose "Constraints for :TransactionFactoid". Then choose
"thru :hasTransactionOption" from the resulting list:

![Figure image013.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image013.jpg)

GRASP will now show (after we subsequently move the new
component to a better location on the screen:

![Figure image014.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image014.jpg)

The first step of the constraint building is now done. The
new component has a yellow banner to show that it is an instance constraint.
Now we must carry out the second step: indicate which particular instance we want to use. Double click on
the bottom part (where the "---"), and a drop down will appear containing a
list of possible instances. Instead of showing the URI for each instance
(which is not terribly helpful because the URIs for :TransactionOption instances
are rather generic URIs, GRASP fetches the rdfs:label for each item and allows
you to choose from that.Â  Choose "Primary Transaction" from the list. The
result is:

![Figure image015.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image015.jpg)

If the query is now run the count of Transaction Types will
only be for Transactions that were identified as "Primary Transaction".

### Adding a data constraint

Suppose now that we wish to select transactions that
happened before Scotland's Declaration of Arbrouth which happened in 1320.
Since almost all transactions have dates attached to them, one can add a
reference to a data property for :TransactionFactoid that specifies the year
for the transactions (the date data is rather complex, so here we'll take the simple
route and use the transaction's ":hasFromYear" property), and then use GRASP data constraint facilities to select
only those with a year at or before 1320.

To do this, we start by repeating the process we used to get the reference
to data property :hasName earlier in this tutorial. Now, we point at
:TransactionFactoid, and after clicking on the right button on the mouse choose
"Add Variable". Now locate ":hasFromYear" in the long list of possible choices.Â 
After moving the newly added variable name component you should see something
like this.

![Figure image016.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image016.jpg)

Now, point at the new :hasFromYear variable component, and
choose "Add new Constraint" from the contextual menu.Â  You will now see:

![Figure image017.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image017.jpg)

A pair of fields for a constraint have been added at the
bottom of the :hasFromYear component, but the "??" show that they have not yet
been set.Â  Double click on the left "??" and choose "<=" from the dropdown
menu.Â  Then Double click on the right and enter 1320. The result will be:

![Figure image018.jpg](https://github.com/johnBradley501/grasp-repo/blob/master/misc/image018.jpg)

Running the query now will generate a count of transaction
types for transactions that happened in or before 1820.

### The finished query

The query now looks like this in SPARQL:

    # Number of transactions for each type of transaction
    # for https://www.poms.ac.uk/rdf/endpoint/ (PoMS RDF Server)
    # 14 Jul 2022 13:02:39
    
    PREFIX : <https://www.poms.ac.uk/rdf/ontology>
    SELECT ?hasname ( COUNT( ?transactionfactoid ) AS ?transactionfactoid_count )
    WHERE { ?transactionfactoid a :TransactionFactoid ;
        :isTransactionType ?transactiontype ;
        :hasTransactionOption &lt;https://www.poms.ac.uk/rdf/entity/TransactionOption/1&gt;;
        :hasFromYear ?hasfromyear .
    ?transactiontype a :TransactionType ;
        :hasName ?hasname .
    FILTER ( ?hasfromyear &lt;= 1320 ) }
    GROUP BY ?hasname
    ORDER BY DESC( ?transactionfactoid_count )
