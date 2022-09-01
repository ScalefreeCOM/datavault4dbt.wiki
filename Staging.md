[This macro](https://github.com/ScalefreeCOM/dbt-public-release/blob/pre-release/macros/staging/stage.sql) creates the staging layer for the Data Vault model. This layer is mainly for hashing, and additionally gives the option to create derived columns, conduct prejoins and add NULL values for missing columns. Always create one stage per source table that you want to add to the Data Vault model. The staging layer is not to harmonize data. That will be done in the later layers.


<table style="border="1" cellpadding="5px">
<tr>
<th>Parameter</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>ldts</td>
<td>string</td>
<td>Name of the column inside the source data, that holds information about the Load Date Timestamp. Can also be a SQL expression.
</td>
</tr>
<tr>
<td>rsrc</td>
<td>string</td>
<td>Name of the column inside the source data, that holds information about the Record Source. Can also be a SQL expression or a static string. A static string must begin with a '!'.
</td>
</tr>
<tr>
<td>source_model</td>
<td>string | dictionary</td>
<td>Can be just a string holding the name of the refered dbt model to use as a source. But if the 'source' functionality inside the .yml file is used, it must be a dictionary with 'source_name': 'source_table'.
</td>
</tr>
<tr>
<td>include_source_columns</td>
<td>boolean</td>
<td> Defines if all columns from the refered source table should be included in the result table, or if only the added columns should be part of the result table. By default the source columns should be included.
</td>
</tr>
<tr>
<td>hashed_columns</td>
<td>dictionary</td>
<td> Defines the names and input for all hashkeys and hashdiffs to create. The key of each hash column is the name of the hash column. The value for Hashkeys is a list of input Business Keys, for Hashdiffs another dictionary with the pairs 'is_hashdiff:true' and 'columns: <list of columns>'.    
</td>
</tr>
<tr>
<td>derived_columns</td>
<td>dictionary</td>
<td>Defines values and datatypes for derived ('added' or 'calculated') columns. The values of this dictionary are the desired column names, the value is another dictionary with the keys 'value' (holding a column name, a SQL expression, or a static string beginning with '!') and 'datatype' (holding a valid SQL datatype for the target database).                                        
</td>
</tr>
<tr>
<td>sequence</td>
<td>string</td>
<td>Name of the column inside the source data, that holds a sequence number that was generated during the data source extraction process. Optional and not required.
</td>
</tr>
<tr>
<td>prejoined_columns</td>
<td>dictionary</td>
<td>Defines information about information that needs to be prejoined. Most commonly used to create links, when the source data does not  hold the Business Key, but the technical key of the refered object. The values of the dict are the aliases you want to give the prejoined columns. Typically, but not always, this should be the same as the name of the prejoined column inside the prejoined entity. For each prejoined column a few things need to be defined inside another dictionary now. 'src_name' holding the name of the source of the prejoined entity, as defined in the .yml file. 'src_table' holds the name of the prejoined table, as defined inside the .yml file. 'bk' Holds the name of the business key column inside the prejoined table. 'this_column_name' holds the name of the column inside the original source data, that refers to the prejoined table. 'ref_column_name' holds the name of the column, that is refered by 'this_column_name' inside the prejoined table.
</td>
</tr>
<tr>
<td>missing_columns</td>
<td>dictionary</td>
<td>If the schema of the source changes over time and columns are disappearing, this parameter gives you the option to create additional columns holding NULL values, that replace columns that were previously there. By this procedure, hashdiff calculations and satellite payloads wont break. The dictionary holds the names of those columns as keys, and the SQL datatypes of these columns as values. 
</td>
</tr>
</table>