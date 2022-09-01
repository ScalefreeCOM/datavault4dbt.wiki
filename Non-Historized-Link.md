This macro creates a non-historized (former transactional) link entity, connecting two or more entities, or an entity with itself. It can be loaded by one or
more source staging tables, if multiple sources share the same buisness definitions. If multiple sources are used, it is requried that they all have the same 
number of foreign keys inside, otherwise they would not share the same business definition of that non-historized link.

In the background a non-historized link uses exactly the same loading logic as a regular link, but adds the descriptive attributes as additional payload.

Features:
* Loadable by multiple sources
* Supports multiple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows source mappings for deviations between source column names and nh-link column names


<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>link_hashkey</td>
<td>string</td>
<td>Name of th non-historized link hashkey column inside the stage. Should got calculated out of all business keys inside the link. 
</td>
</tr>
<tr>
<td>foreign_hashkeys</td>
<td>list of strings</td>
<td>List of all hashkey columns inside the non-historized link, that refer to other hub entities. All hashkey columns must be available inside the stage area.
</td>
</tr>
<tr>
<td>payload</td>
<td>list of strings</td>
<td>A list of all the descriptive attributes that should be the payload of this non-historized link. If the names differ between source models, this list will define how the columns are named inside the result non historized link. The mapping which columns to use from which source model then need to be defined inside the parameter 'payload' inside the variable 'source_models'.                                          
</td>
</tr>
<tr>
<td>source_models</td>
<td>dictionary</td>
<td>Dictionary with information about the source models. The keys of the dict are the names of the source models, and the value of each source model is another dictionary. This inner dictionary requires to have the keys 'rsrc_static', and optionally the keys 'hk_column', 'fk_columns' and 'payload'.
</td>
</tr>
<tr>
<td>src_ldts</td>
<td>string</td>
<td> Name of the ldts column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_rsrc</td>
<td>string</td>
<td>Name of the rsrc column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</table>