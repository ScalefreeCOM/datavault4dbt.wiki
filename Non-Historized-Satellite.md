This macro creates a non-historized satellite that should be materialized as an incremental table. It should be applied 'on top' of the staging layer, and is either connected to a Hub or a Link. Besides the missing hashdiff, a non-historized satellite applies the same loading logic as a regular version 0 satellite. Each satellite can only be loaded by one source model, since we typically recommend a satellite split by source system.

Features:
* High-Perfomance loading of non-historized satellite data

<table border = "1" cellpadding = "5">

<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>parent_hashkey</td>
<td>string</td>
<td>Name of the hashkey column inside the stage of the object that this satellite is attached to.
</td>
</tr>
<tr>
<td>src_payload</td>
<td>string | list of strings</td>
<td>A list of all the descriptive attributes that should be included in this satellite.
</td>
</tr>
<tr>
<td>source_model</td>
<td>string</td>
<td>Name of the underlying staging model, must be available inside dbt as a model. 
</td>
</tr>
<tr>
<td>src_ldts</td>
<td>string</td>
<td>Name of the ldts column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_rsrc</td>
<td>string</td>
<td>Name of the rsrc column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>

</table>