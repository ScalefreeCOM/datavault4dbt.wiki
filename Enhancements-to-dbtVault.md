This document describes the deviations of datavault4dbt to dbtVault, a popular dbt package for creating data warehouse solutions with Data Vault 2.0.

Note that the enhancements discussion in this article refers to dbtVault v0.8.2, which by the time of your reading might be outdated. 

# Introduction

At [Scalefree](http://www.scalefree.com), we are using a wide range of vendor solutions to generate Big Data and Data Vault solutions for our clients in the industry and for our internal team. In all cases so far, we are adjusting the templates provided by the vendor to get closer to the standards we teach in our popular trainings.

The same applies with dbtVault. We have been using the package over the years with multiple clients and, based on this experience, started to work on an alternative. In this document, we are describing the differences to the dbtVault, the inspiraton to datavault4dbt, and the reasoning behind our modifications.

We decided to create our own package as some of the changes are groundbreaking and we wanted to maintain an independent dbt package. On the other hand, we also decided to open source our enhanced version under the same Apache 2.0 license to the advantage of the dbtVault community. 

## Enhancements to Staging Area

### Prejoining of Business Keys

datavault4dbt supports the prejoining of business keys in the staging area. This allows the selection of any column (or multiple columns) to be the business key in the target hub even if the source system is "nicely modeled" and uses surrogate keys instead of business keys. By pre-joining the business keys into the source data set (in the staging area), the business key becomes available for the loading processes of the Raw Data Vault.  

### Handling of Missing Colunns

If an expected column is missing from the current load, datavault4dbt adds the column to the staging area with a default value of NULL. This makes the continuous loading much more reliable. 

### Zero Keys and Ghost Records

The staging area adds two zero keys to hubs and links by adding these records to the staging area as the source for the loading process. The zero keys replace NULL values in links. While optional in Data Vault 2.0, they provide great advantages, for example the ability to INNER JOIN from links to hubs. 

datavault4dbt also adds two ghost records in the same manner. This is out of standard to Data Vault 2.0 but not a real problem as only one record is used in the PIT tables and for the unknown dimension member. The second ghost record is only added in order to simplify the design and loading procedures for Data Vault using datavault4dbt and doesn't hurt the overall solution. As a side-effect, the second ghost record will be used for the erroneous dimension member.

## Enhancements to System Attributes

### Record Source Table Code

dbtVault suggests using a code for your record source. This can be anything that makes sense for your particular context, though usually an integer or alpha-numeric value works well. The code often gets used to look up the full table name in a reference table. 

Scalefree doesn't recommend this approach, instead use a combination of an abbreviation of the record source name and account identifier. E. g. when having multiple Salesforce systems, each one gets it’s own account identifier number. When not naturally given, this can be a surrogate number uniquely identifying the account.

## Enhancements to Hash Keys and Hash Diffs

### Added Support for SHA-1

datavault4dbt provides support for MD5, SHA-1 and SHA-2.

### Alphabetical Sorting of Hashdiff columns

dbtVault recommends that all columns contained in a hashdiff should be alphabetically sorted. This sorting mechanism is implemented in the dbtvault.hash macro for hashdiffs by default.

This code has been modified, as it is best practice to **control** the order of descriptive attributes used in the calculation of the hash diff value by a sort order in the metadata. First, the order doesn't really matter, as long as it is stable (it should not change). By controlling the meta-data sort order, it is possible to create a future-proof hash diff that doesn't change, even if the satellite is being modified. This is described in section 11.2.5.1, "Maintaining the Hash Diffs" on page 367 of the book "Building a Scalable Data Warehouse with Data Vault 2.0". A list of descriptive attributes ordered alphabetically would limit or prevent the option of creating such hash diff. 
 
### Alphabetical sorting of link hashkeys

dbtVault recommends that the primary keys of the hubs referred by a link are sorted alphabetically when calculating the links hashkey. 

The same recommendation as above, order of hashing contents should be defined in the metadata to allow changes to link structure while limiting change impact.

### Storing hash values as datatype BINARY

dbtVault casts hash values in their dbtvault.hash macro to binary datatype.

Storing the hash keys and hash diffs using binary datatypes is a valid option and we see the trend in the industry to do so. However, there is also a risk associated with it: if binary datatypes are used instead of fixed length characters, all tools that load (and query) the Raw Data Vault and the Business Vault must support the binary data type. In many scenarios, this is not the case. For example, in the Microsoft stack, T-SQL, SSIS, C# all support the binary datatype. However, Biztalk Server, which is used to process real-time messages into the Raw Data Vault, only supports basic datatypes, such as integers, numerics, and characters. But not binary. 

The same applies to many data mining tools, used for loading the Business Vault. For example, Rapidminer also only supports basic datatypes. 

Therefore, the datavault4dbt enhanced version provides the option to use either binary or character datatypes.

### Hash strings

The dbtvault.hash macro allows to set a concat string and a null placeholder string for multicolumn hashing. By default “||” is used as a concat string and “^^” is used as a null placeholder string. 

By doing so, the goal is to prevent duplicate hash values when dealing with NULL values in the incoming data. However, the issue is that the approach doesn't prevent the case when one of the used placeholders are provided by the datasource (e.g. “^^” is delivered by the source). 

This has been enhanced by extending by filtering and replacing escape characters to avoid hash key (and diff) collisions. 
 
### Use salts to make hashes more secure

In dbtVault, a constant salt is used to "make the hash function more secure."

Hash functions don't have the purpose to make data more secure from external forces. Salt can be left out as internal employees would have access to the salt and therefore it does not increase security in any way. See [here](https://blog.scalefree.com/2018/06/13/still-struggling-with-gdpr/) for better advice.

### Hash Diffs and Multi-Active Satellites

To simplify loading, datavault4dbt uses group-wise hash diffs for multi-active satellites instead of row-wise hash diffs. 

## Enhancements to Loading Procedures

### Filtering on NULL Values

dbtVault filters link entries where one of the hub references is NULL. This however leads to inconsistencies. datavault4dbt replaces NULL values by zero keys, which is the optimal choice.

### Support for Initial Load 

The initial load for new entities is supported by allowing to load multiple batches (identified by load date) at once using SQL Window functions. dbtVault only loads the last batch from the staging area, leading to loss of data.

### Completely Redesigned Loading Procedure for Satellites

The loading procedures for satellites have been completely redesigned for performance and other issues.

### Replaced Loading Procedure for PIT Tables

The dbtVault loading procedures have been replaced by alternatives that consume less resources and are in general more performant. Those templates are based on the standard templates for loading PIT tables with some minor enhancements (such as a type code for having multiple PIT partitions in the same table and to support multi-temporal PIT tables, called TPITs). We also added maintenance functions for logarithmic PITs and deleting old PIT partitions (because they are out of the logarithmic schedule). 

### Multi-Source Mapping

If multiple sources load data into hubs, links or non-historized links, it is possible to map columns which share semantics but not the name to the same target column. 

## Enhancements to Data Vault Entities

### AS OF Date vs Snapshot Date

To better align terminology with the LDTS (or Load Date) datavault4dbt uses the term SDTS (or Snapshot Date). This has an impact on the as-of table (in datavault4dbt referred as the control_snap table) and to PIT tables. 

### Performance Tuning when Dealing with Multi-Batches from Multiple Sources

Templates have been optimized for the frequent case of loading multiple batches at once in an initial data load from multiple sources.

### Virtual Load End Date

datavault4dbt deploys views on top of satellites in the Raw Data Vault to implement a virtual load end date (using a SQL window function). The underlying table is called the "Version 0" table, because the satellite is not complete yet without the virtual load end date. The view implements all columns of the underlying satellite table, including the descriptive fields and the virtual load end date, thus having the same structure as a satellite with load end date. The table is used for loading the satellite, the view for querying.

### Added Non-Historized Link and Satellites Template

A template for non-historized links and satellites has been added. 

### Added Record Tracking Satellites

The package supports Record Tracking Satellites as a basis for effectivity satellites. 




