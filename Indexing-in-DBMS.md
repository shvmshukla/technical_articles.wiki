## Indexing

Indexing is a data structure technique to efficiently retrieve records from the database files based on some attributes on which the indexing has been done. Indexing in database systems is similar to what we see in books.

**Why Indexing?**
* fasten the searching
* to prevent undesired disc access (facilitates direct reading of a record)

![what is indexing](https://github.com/shvmshukla/technical_articles/blob/master/indexing%20overview.jpeg)

***

**Types of Indexing :**
* dense index- there is an index record for every search key value in the database. This makes searching faster but requires more space to store index records itself. Index records contain search key value and a pointer to the actual record on the disk.

* In sparse index, index records are not created for every search key. An index record here contains a search key and an actual pointer to the data on the disk. To search a record, we first proceed by index record and reach at the actual location of the data. If the data we are looking for is not where we directly reach by following the index, then the system starts sequential search until the desired data is found.


![types of indexing](https://github.com/shvmshukla/technical_articles/blob/master/types%20of%20indexing.jpeg)

***
**Primary Index** − Primary index is defined on an ordered data file. The data file is ordered on a key field. The key field is generally the primary key of the relation.

_**Note: primary indexing is an example of sparse indexing.**_
![primary indexing](https://github.com/shvmshukla/technical_articles/blob/master/primary%20indexing.jpeg)

***
**Clustering Index** − Clustering index is defined on an ordered data file. The data file is ordered on a non-key field. 

**_NOTE: clustering index is an example of dense as well as sparse index._**
![clustering index](https://github.com/shvmshukla/technical_articles/blob/master/clustering%20indexing.jpeg)

***
**Secondary Index** − Secondary index may be generated from a field which is a candidate key and has a unique value in every record, or a non-key with duplicate values.

![secondary index](https://github.com/shvmshukla/technical_articles/blob/master/secondary%20indexing.jpeg)

***
**Multilevel indexing**

Index records comprise search-key values and data pointers. Multilevel index is stored on the disk along with the actual database files. As the size of the database grows, so does the size of the indices. There is an immense need to keep the index records in the main memory so as to speed up the search operations. If single-level index is used, then a large size index cannot be kept in memory which leads to multiple disk accesses.
for more details on B and B+ tree indexing refer this link [indexing](https://www.tutorialspoint.com/dbms/dbms_indexing.htm)
![mutilevel indexing b& b+ tree] (https://github.com/shvmshukla/technical_articles/blob/master/multilevel%20indexing%20B%20and%20B%2Btree.jpeg)