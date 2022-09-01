This macro creates an effectivity satellite version 0 for a link entity, based on the stage data. It can handle multiple loads and is therefor ready for both initial loads on persistent staging areas, and incremental loads on transient staging areas. This version is the 0 version, because it does not include virtualized effectivity time ranges. For that you should create one version 1 effectivity satellite for each version 0 effectivity satellite using the eff_sat_link_v1 macro.
    
Features: 
* Calculates an 'is_active' flag, based on the assumption that only one relationship per driving key can be active at the same time
* Delivers the base to calculate effectivity ranges in the version 1 effectivity satellite
* Supports multiple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows the driving key to hold mutliple keys of a relationship



<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>link_hashkey</td>
<td>string</td>
<td>Name of the hashkey column inside the stage, that represents the primary key of the link.
</td>
</tr>
<tr>
<td>driving_key</td>
<td>string | list of strings</td>
<td>Name(s) of the driving key column(s) inside staging model. Based on this column one active row per ldts is set.
</td>
</tr>
<tr>
<td>secondary_fks</td>
<td>string | list of strings</td>
<td>Name(s) of all other foreign keys inside the link, called secondary foreign keys. A link that connects two hubs usually has one driving key and one secondary foreign key. All foreign keys inside a link are either the driving key, or a secondary foreign key.
</td>
</tr>
<tr>
<td>source_model</td>
<td>string</td>
<td> Name of the source model that is available inside dbt. Usually this would be a staging model that was created via the stage macro.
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
<td>Name of the rsrc column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.</td>
</tr>
</table>
