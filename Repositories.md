### Database Connection
We are currently experimenting with MongoDB.
MongoDB stores JSON files in collections in databases.

We have the class DatabaseConnector which requires a database name for construction.  
_ffr: I suggest this name to be the name of the simulation that is used (plus some pre-/postfix)._  
The DatabaseConnector is an intermediate class between the repositories and the database. It uses
the library pymongo and a custom JSONEncoder/-Decoder to convert given Objects into JSON and store
them in the database.  
Currently there are only operations for inserting a single object and retrieving a single object
based on its id. This will be expanded to at least support multiple insertions and retrieving mul-
tiple objects based on criteria (e.g. id, cluster, is_alive or not etc.)

Since everything in the database has to be JSON encoded, we had to define conversions in the
CustomJSONEn-/Decoder. Currently it only contains conversions for StorageGenome and AnalysisResult,
thus enabling us to store StorageGenomes. We'll have to do the same for Genes.  
_But since Genes currently don't have their own class, I suggest to keep it that way and to simply_
_store them as `{"gene_id": int, "source_node_id": int, "target_node_id": int}`. They don't require_
_more information._

### GenomeRepository

The GenomeRepository does not yet exist.  
It's purpose will be to store StorageGenomes in the database and to retrieve StorageGenomes based
on the criteria id, cluster_id, and is_alive.

### GeneRepository

The GeneRepository does not yet exist.
It's purpose will be to store Genes in the database and to retrieve Genes based on their id.  
Currently there is no need to retrieve Genes based on other criteria (e.g. source_node or target_node).