Queries can be parametrized in order to test the caching mechanism of the system under test. Consider the following query _01.q_ from the [NPD Benchmark](NPD Benchmark):

~~~~~~~~
PREFIX npdv: <http://sws.ifi.uio.no/vocab/npd-v2#>

SELECT *
WHERE {
  [ npdv:productionYear ?year ;
    npdv:productionMonth ?m ;
    npdv:producedGas ?g ;
    npdv:producedOil ?o
 ]
 FILTER (?year > $)
 FILTER(?m >= $ && ?m <= $ )
} 
~~~~~~~~

Observe that the query contains three placeholders ('$') in the FILTER conditions. This query must be placed in the _Templates_ folder. In order to instruct the Mixer how these placeholders should be replaced by values in the database, each query in the _Templates_ folder must be associated to a configuration file in the _TemplatesConf_ folder. The configuration file must have the same name of the query being configured. An example of configuration file for the query above is the following:

~~~~~~~
table_1 column_1
table_2 column_2
table_3 column_3
~~~~~~~

The Mixer proceeds as follows: the first occurrence of the placeholder in the query (namely, the occurrence of $ in line "FILTER (?year > $)") will be replaced with a value from column _column_1_ of table _table_1_; the second occurrence of the placeholder in the query will be replaced with a value from column _column_2_ of table _table_2_; the third occurrence of the placeholder in the query will be replaced with a value from column _column_3_ of table _table_3_.