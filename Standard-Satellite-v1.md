This macro calculates a virtualized load end date on top of a version 0 satellite. This column is generated for usage in the PIT tables, and only virtualized to follow the insert-only approach. Usually one version 1 sat would be created for each version 0 sat. A version 1 satellite should be materialized as a view by default. 

Features: 
* Calculating a virtualized load-end-date on top of a version 0 satellite
* Enforces insert-only approach without loosing time ranges for business vault entities


<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>sat_v0</td>
<td>string</td>
<td>Name of the underlying version 0 satellite. 
</td>
</tr>
<tr>
<td>hashkey</td>
<td>string</td>
<td>Name of the parent hashkey column inside the version 0 satellite. Would either be the hashkey of a hub or a link. Needs to be similar to the 'parent_hashkey' parameter inside the sat_v0 model.
</td>
</tr>
<tr>
<td>hashdiff</td>
<td>string</td>
<td>Name of the hashdiff column inside the underlying version 0 satellite. Needs to be similar to the 'src_hashdiff' pararmeter inside the sat_v0 model. 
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
</tr>
<tr>
<td>ledts_alias</td>
<td>string</td>
<td> Desired alias for the load end date column. Is optional, will use the global variable 'dbtvault_scalefree.ledts_alias' if set here.
</td>
</tr>
</table>