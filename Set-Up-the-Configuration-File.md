The configuration file (_configuration.conf_) provides various information like the location of the mappings file, or the desired path for logging. It comes in CSV format:

~~~~~~~
db-url 10.7.20.39:3306/npd
db-username user
db-pwd pwd
mappings-file src/main/resources/npd-v2-ql_a.obda
owl-file src/main/resources/npd-v2-ql_a.owl
queries-dir src/main/resources
log-path src/main/resources
~~~~~~~

**Legenda:**

* **db-url**: URL of the database that the mixer should use for extracting values in order to fill the [query templates](Query Templates)
* **db-username**: Username for accessing the database
* **db-pwd**: Password for accessing the database
* **mappings-file**: Path to the mapping file
* **owl-file**: Path to the file containing the ontology
* **queries-dir**: Location of the directory containing the query templates (_Templates_ folder) and the relative configuration files (_TemplatesConf_ folder) instructing how values should be picked from the database in order to instantiate each template into a valid SPARQL query. For more information see [query templates](Query Templates).
* **log-path** *: Path where the mixer will write the results of the tests (_MixerStats.txt_)