This macro creates a Hub entity based on one or more stage models. The macro requires an input source model similar to the output of the stage macro. So by default the stage models would be used as source models for hubs.

Features:
* Loadable by multiple sources
* Supports multiple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows source mappings for deviations between source column names and hub column names


<table border = "1" cellpadding = "5">
<tr>
<th>Parameter</td>
<th>Data type</th>
<th>Explanation</td>
</tr>
<tr>
<td>hashkey</td>
<td>string</td>
<td>Name of the hashkey column inside the stage, that should be used as PK of the Hub.
</td>
</tr>
<tr>
<td>business_keys</td>
<td>string | list of strings</td>
<td>Name(s) of the business key columns that should be loaded into the hub and are the input of the hashkey column. Needs to be available inside the stage model. If the names differ between multiple sources, you should define here how the business keys should be called inside the final hub model. The actual input column names need to be defined inside the 'source_model' parameter then. 
</td>
</tr>
<tr>
<td>source_models</td>
<td>dictionary</td>
<td> Dictionary with information about the source models. The keys of the dict are the names of the source models, and the value of each source model is another dictionary. This inner dictionary requires to have the keys 'rsrc_static', and optionally the keys 'hk_column' and 'bk_columns'.
</td>
</tr>
<tr>
<td>src_ldts</td>
<td>string</td>
<td> Name of the ldts column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model</td>
</tr>
<tr>
<td>src_rsrc</td>
<td>string</td>
<td>Name of the rsrc column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
    </tr>
</table>