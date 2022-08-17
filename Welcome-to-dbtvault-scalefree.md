The following documentation sheds some light on the dbt-macros that have been developed to make your DataVault-Experience more comfortable!


Lorem ipsum dolor sit amet, consectetur adipiscing elit. Proin dictum scelerisque leo nec varius. Curabitur nulla ante, tempus in egestas sed, eleifend in odio. Duis id nibh at felis imperdiet ultricies ac ut nunc. Maecenas in mi vitae eros venenatis bibendum. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Mauris et tincidunt magna. Donec posuere erat vitae purus convallis, in porttitor ex finibus. Proin id libero at turpis porttitor tempus nec eu libero. Quisque vel aliquet sem, condimentum mattis nunc. Ut vitae purus posuere, condimentum mi luctus, posuere mauris.

<img src="https://user-images.githubusercontent.com/108857158/185056464-508d0dd2-c0d7-46b7-8859-f9d0e679fb22.svg" width=50% align=right>

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Proin dictum scelerisque leo nec varius. Curabitur nulla ante, tempus in egestas sed, eleifend in odio. Duis id nibh at felis imperdiet ultricies ac ut nunc. Maecenas in mi vitae eros venenatis bibendum. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Mauris et tincidunt magna. Donec posuere erat vitae purus convallis, in porttitor ex finibus. Proin id libero at turpis porttitor tempus nec eu libero. Quisque vel aliquet sem, condimentum mattis nunc. Ut vitae purus posuere, condimentum mi luctus, posuere mauris.

Donec sed porttitor nibh. Donec rutrum felis sit amet orci sodales faucibus et nec mauris. Etiam ut eros pellentesque, auctor ante id, mattis turpis. Sed dignissim interdum sem at sodales. Morbi a justo leo. Vivamus scelerisque ac elit sed sodales. Pellentesque venenatis aliquet nunc, in cursus elit. Sed sit amet tempor eros. Mauris scelerisque, diam vel egestas aliquam, turpis lorem ultrices massa, id dictum orci magna in neque.

Duis viverra ligula nunc, id finibus diam lacinia nec. Curabitur nec sem non sapien rutrum commodo a et libero. Nulla luctus mi et facilisis tincidunt. Aliquam justo dolor, vestibulum vitae pretium a, pellentesque sit amet sem. Mauris posuere sagittis est, placerat feugiat risus euismod condimentum. Pellentesque imperdiet, metus quis viverra semper, massa massa ultrices augue, eget finibus quam felis in metus. Cras ut laoreet nunc, quis finibus lacus. Integer lobortis mattis porta. Pellentesque semper nibh vel sapien pellentesque rhoncus. Donec elementum lectus sit amet varius lobortis. Donec a imperdiet diam.

***
# Staging
***
[This macro](https://github.com/ScalefreeCOM/dbt-public-release/blob/pre-release/macros/staging/stage.sql) creates the staging layer for the Data Vault model. This layer is mainly for hashing, and additionally gives the option to create derived columns, conduct prejoins and add NULL values for missing columns. Always create one stage per source table that you want to add to the Data Vault model. The staging layer is not to harmonize data. That will be done in the later layers.

<table style="border="1" cellpadding="5px">
<tr>
<th>Parameter</td>
<th>Explanation</th>
</tr>
<tr>
<td>ldts::string</td>
<td>Name of the column inside the source data, that holds information about the Load Date Timestamp. Can also be a SQL expression.

    Examples: 
        'edwLoadDate'                                           Uses the column called 'edwLoadDate' as it is from the source model.
        'PARSE_TIMESTAMP('%Y-%m-%dT%H-%M-%S', edwLoadDate)'     Applies the SQL function 'PARSE_TIMESTAMP' on the input column 'edwLoadDate'.
</td>
</tr>
<tr>
<td>rsrc::string</td>
<td>Name of the column inside the source data, that holds information about the Record Source. Can also be a SQL expression or a static string. A static string must begin with a '!'.

    Examples:
        'edwRecordSource'                                       Uses the column called 'edwRecordSource' as it is from the source model.
        '!SAP.Accounts'                                         Uses the static string 'SAP.Customers' as rsrc.
        'CONCAT(source_system, '||', source_object)'            Applies the SQL function 'CONCAT' to concatenate two source columns.
</td>
</tr>
<tr>
<td>source_model::string | dictionary</td>
<td>Can be just a string holding the name of the refered dbt model to use as a source. But if the 'source' functionality inside the .yml file is used, it must be a dictionary with 'source_name': 'source_table'.

    Examples:
        'source_account'                                        The source model that you want to use for the stage is available as another dbt model with the name 'source_contract'.
         {'source_data': 'account'}                             The source model that you want to use for the stage is available as a source defined inside the .yml file with the name 'source_date', and you select the table 'contract' out of that source.
</td>
</tr>
<tr>
<td>include_source_columns::boolean</td>
<td> Defines if all columns from the refered source table should be included in the result table, or if only the added columns should be part of the result table. By default the source columns should be included.</td>
</tr>
<tr>
<td>hashed_columns::dictionary</td>
<td> Defines the names and input for all hashkeys and hashdiffs to create. The key of each hash column is the name of the hash column. The value for Hashkeys is a list of input Business Keys, for Hashdiffs another dictionary with the pairs 'is_hashdiff:true' and 'columns: <list of columns>'.

    Examples:
        {'hk_account_h': ['account_number', 'account_key'],                         A hashkey called 'hk_account_h' is defined, that is calculated out of the two business keys 'account_number' and 'account_key'.
        'hd_account_s': {'is_hashdiff': true,                                       A hashdiff called 'hd_account_s' is calculated out of the descriptive attributes 'name', 'address', 'phone', and 'email'. More hashkeys and hashdiffs would be added as other keys of the dictionary.
                         'columns': ['name', 'address', 'phone', 'email']}}         
</td>
</tr>
<tr>
<td>derived_columns::dictionary</td>
<td>Defines values and datatypes for derived ('added' or 'calculated') columns. The values of this dictionary are the desired column names, the value is another dictionary with the keys 'value' (holding a column name, a SQL expression, or a static string beginning with '!') and 'datatype' (holding a valid SQL datatype for the target database).

    Examples:
        {'conversion_duration': {'value': 'TIMESTAMP_DIFF(conversion_date, created_date, DAY)',     Creates three derived columns. The column 'conversion_duration' calculates the amount of days between two columns available inside the source data.
                                 'datatype': 'INT64'},                                               
         'country_isocode':     {'value': '!GER',                                                   The column 'country_isocode' inserts the static string 'EUR' for all rows. 
                                 'datatype': 'STRING'},                                            
         'account_name':        {'value': 'name',                                                   The column 'account_name' duplicates an already existing column and gives it another name. More derived columns can be added as other keys of the dictionary.
                                 'datatype': 'String'}}                                             
</td>
</tr>
<tr>
<td>sequence::string</td>
<td></td>
</tr>
<tr>
<td>prejoined_columns::dictionary</td>
<td></td>
</tr>
<tr>
<td>missing_columns::dictionary</td>
<td></td>
</tr>
</table>

# DV-Entities
***
## Hubs
***
## Links

***

### Non-Historised
## Satellites

***

### Effectivity
### Multi-active
### Record-tracking
### Non-Historised
## BusinessVault

***

### PIT
### Snapshot
