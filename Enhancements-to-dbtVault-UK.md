This document describes the enhancements we added to dbtVault, a popular dbt package for creating data warehouse solutions with Data Vault 2.0. In the remainder of this document, we refer to the original version as dbtVault-UK.

# Introduction

At [Scalefree](http://www.scalefree.com), we are using a wide range of vendor solutions to generate Big Data and Data Vault solutions for our clients in the industry and for our internal team. In all cases so far, we are adjusting the templates provided by the vendor to get closer to the standards we teach in our popular trainings.

The same applies with dbtVault-UK. We have been using the package over the years with multiple clients and, based on this experience, started to work on an enhanced version of it, Scalefree dbtVault. In this document, we are describing the differences to the initial version of dbtVault-UK, developed by Datavault-UK, and the reasoning behind our modifications.

We decided to create and modify a fork of dbtVault-UK as some of our changes are in the design of the package and might affect existing dbtVault-UK users. On the other hand, we also decided to open source our enhanced version under the same Apache 2.0 license to the advantage of the dbtVault community. 

## Enhancements to Staging Area

fixme stage - prejoining
fixme handle missing columns from source data by adding null values
fixme ghost records for unknown and errorounous cases
fixme added zero key

## Enhancements to System Attributes

### Record Source Table Code

dbtVault-UK suggests using a code for your record source. This can be anything that makes sense for your particular context, though usually an integer or alpha-numeric value works well. The code often gets used to look up the full table name in a reference table. 

Not recommended, instead use a combination of an abbreviation of the record source name and account identifier. E. g. when having multiple Salesforce systems, each one gets it’s own account identifier number. When not naturally given, this can be a surrogate number uniquely identifying the account.

FIXME are the recordsources used by dbtvault-uk? for queries, in the PK or what?

## Enhancements to Hash Keys and Hash Diffs

### Alphabetical Sorting of Hashdiff columns

dbtVault-UK recommends that all columns contained in a hashdiff should be alphabetically sorted. This is sorting mechanism is implemented in the dbtvault.hash macro for hashdiffs by default.

This code has been modified, as it is best practice to **control** the order of descriptive attributes used in the calculation of the hash diff value by a sort order in the metadata. First, the order doesn't really matter, as long as it is stable (it should not change). By controlling the meta-data sort order, it is possible to create a future-proof hash diff that doesn't change, even if the satellite is being modified. This is described in section 11.2.5.1, "Maintaining the Hash Diffs" on page 367 of the book "Building a Scalable Data Warehouse with Data Vault 2.0". A list of descriptive attributes ordered alphabetically would limit or prevent the option of creating such hash diff. 
 
### Alphabetical sorting of link hashkeys

dbtVault-UK recommends that the primary keys of the hubs referred by a link are sorted alphabetically when calculating the links hashkey. 

The same recommendation as above, order of hashing contents should be defined in the metadata to allow changes to link structure while limiting change impact.

### Storing hash values as datatype BINARY

dbtVault-UK casts hash values in their dbtvault.hash macro to binary datatype.

Storing the hash keys and hash diffs using binary datatypes is a valid option and we see the trend in the industry to do so. However, there is also a risk associated with it: if binary datatypes are used instead of fixed length characters, all tools that load (and query) the Raw Data Vault and the Business Vault must support the binary data type. In many scenarios, this is not the case. For example, in the Microsoft stack, T-SQL, SSIS, C# all support the binary datatype. However, Biztalk Server, which is used to process real-time messages into the Raw Data Vault, only supports basic datatypes, such as integers, numerics, and characters. But not binary. 

The same applies to many data mining tools, used for loading the Business Vault. For example, Rapidminer also only supports basic datatypes. 

Therefore, the Scalefree dbtVault enhanced version provides the option to use either binary or character datatypes.

FIXME: char(32) and char(40)? MD5. vs SHA-1

### Hash strings

The dbtvault.hash macro allows to set a concat string and a null placeholder string for multicolumn hashing. By default “||” is used as a concat string and “^^” is used as a null placeholder string. 

By doing so, the goal is to prevent duplicate hash values when dealing with NULL values in the incoming data. However, the issue is that the approach doesn't prevent the case when one of the used placeholders are provided by the datasource (e.g. “^^” is delivered by the source). 

This has been enhanced by extending by filtering and replacing escape characters to avoid hash key (and diff) collisions. 

FIXME what about quote character? we actually define 3 characters and then search fo rhte delimiters (not just hte escape character) - this is done, hard-code
 
### Use salts to make hashes more secure

In dbtVault-UK, a constant salt is used to make the hash function more secure

Hash functions don't have the purpose to make data more secure to external forces. Salt can be left out as internal employees would have access to the salt and therefore it does not increase security in any way. See [here](https://blog.scalefree.com/2018/06/13/still-struggling-with-gdpr/) for better advice.

FIXME multi-active satellite group-wise
FIXME links and null values and filtering (and hubs)?
FIXME what else? 
FIXME go through best practice document https://dbtvault.readthedocs.io/en/latest/best_practices/
FIXME as-of date -> PIT, sdts introduced
FIXME virtual end -date

fixme added support sha-1


fixme satellites: initial load grabs multiple batches at once
fixme satellites: fixed multiple issues by replacing the whole code
fixme satellites: added ghost records
fixme satellites: added a virtual load end date
fixme satellites: version 0 and version 1 satellite template(virtual LEDTS)
fixme satellites: added a non-historized satellite template

fixme replaced pit macro by faster option (fast loading, querying), based on the book, partitioned by type code to support temporal and quality pits, support for logarithmic PIT table including maintenance functions


fixme replaced effectivity satellite


