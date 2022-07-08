This document describes the enhancements we added to dbtvault, a popular dbt package for creating data warehouse solutions with Data Vault 2.0.

# Introduction

At [Scalefree](http://www.scalefree.com), we are using a wide range of vendor solutions to generate Big Data and Data Vault solutions for our clients in the industry and for our internal team. In all cases so far, we are adjusting the templates provided by the vendor to get closer to the standards we teach in our popular trainings.

The same applies with dbtvault. We have been using the package over the years with multiple clients and, based on this experience, started to work on an enhanced version of it, Scalefree dbtvault. In this document, we are describing the differences to the initial version of dbtvault, developed by Datavault-UK, and the reasoning behind our modifications.

## Enhancements to System Attributes

### Record Source Table Code

dbtVault suggests using a code for your record source. This can be anything that makes sense for your particular context, though usually an integer or alpha-numeric value works well. The code often gets used to look up the full table name in a reference table. 

Not recommended, instead use a combination of an abbreviation of the record source name and account identifier. E. g. when having multiple Salesforce systems, each one gets it’s own account identifier number. When not naturally given, this can be a surrogate number uniquely identifying the account.

FIXME 

## Enhancements to Hash Keys and Hash Diffs

### Alphabetical Sorting of Hashdiff columns

dbtVault recommends that all columns contained in a hashdiff should be alphabetically sorted. This is sorting mechanism is implemented in the dbtvault.hash macro for hashdiffs by default.

This code has been modified, as it is best practice to **control** the order of descriptive attributes used in the calculation of the hash diff value by a sort order in the metadata. First, the order doesn't really matter, as long as it is stable (it should not change). By controlling the meta-data sort order, it is possible to create a future-proof hash diff that doesn't change, even if the satellite is being modified. This is described in section 11.2.5.1, "Maintaining the Hash Diffs" on page 367 of the book "Building a Scalable Data Warehouse with Data Vault 2.0". A list of descriptive attributes ordered alphabetically would limit or prevent the option of creating such hash diff. 
 
### Alphabetical sorting of link hashkeys

dbtVault recommends that the primary keys of the hubs referred by a link are sorted alphabetically when calculating the links hashkey. 

The same recommendation as above, order of hashing contents should be defined in the metadata to allow changes to link structure while limiting change impact.

Storing hash values as datatype BINARY: dbtVault casts hash values in their dbtvault.hash macro as binary datatype.
This should be made optional since CHAR(32) is better compatible with tools like Rapidminer or biztalk.
Hash strings: The dbtvault.hash macro allows to set a concat string and a null placeholder string for multicolumn hashing. By default “||” is used as a concat string and “^^” is used as a null placeholder string. 
Already a good practice, but should be extended by filtering and replacing escape characters to avoid breaking the code. This can be easily achieved by regular expression filtering. 
Use salts to make hashes more secure: Constant salt that is saved securely to make hash function more secure
Hash functions dont have the purpose to make data more secure to external forces. Salt can be left out as internal employees would have the salt and therefor it does not help security in any way. See [here](https://blog.scalefree.com/2018/06/13/still-struggling-with-gdpr/) for better advice.