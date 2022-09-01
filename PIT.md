This macro creates a PIT table to gather snapshot based information of one hub and its surrounding satellites. For this macro to work, a snapshot table is required, that has a trigger collumn to identify which snapshots to include in the PIT table. The easiest way to create such a snapshot table is to use the control_snap macros provided by this package.

Features: 
* Tracks the active satellite entries for each entry in a Hub for each snapshot
* Strongly improves performance if upstream queries requires many JOIN operations
* Creates a unique dimension key to optimize loading performance of incremental loads
* Allows to insert a static string as record source column, matching business vault definition of a record source


<table border = "1" cellpadding = "5">

<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>pit_type</td>
<td>string</td>
<td>String to insert into the 'pit_type' column. Allows for future implementations of other
                                        PIT variants, like T-PITs etc. Can be set freely, something like 'PIT' could be the default.
</td>
</tr>
<tr>
<td>tracked_entity</td>
<td>string</td>
<td>Name of the tracked Hub entity. Must be available as a model inside the dbt project.
</td>
</tr>
<tr>
<td>hashkey</td>
<td>string</td>
<td>The name of the hashkey column inside the previously refered Hub entity.
</td>
</tr>
<tr>
<td>sat_names</td>
<td>list of strings</td>
<td>A list of all the satellites that should be included in this PIT table. Can only be satellites that are attached to the tracked Hub, and should typically include all those satellites. You should always refer here to the version 1 satellites, since those hold the load-end-date. The macro currently supports regular satellites and nh-satellites.
</td>
</tr>
<tr>
<td>snapshot_relation</td>
<td>string</td>
<td>The name of the snapshot relation. It needs to be available as a model inside this dbt project.
</td>
</tr>
<tr>
<td>snapshot_trigger_column</td>
<td>string</td>
<td>The name of the column inside the previously mentioned snapshot relation, that is boolean and identifies the snapshots that should be included in the PIT table.
</td>
</tr>
<tr>
<td>dimension_key</td>
<td>string</td>
<td>The desired name of the dimension key inside the PIT table. Should follow some naming conventions. Recommended is the name of the hashkey with a '_d' suffix.
</td>
</tr>
<tr>
<td>ldts</td>
<td>string</td>
<td>Name of the ldts column inside all source models. Is optional, will use the global variable 'dbtvault_scalefree.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>custom_rsrc</td>
<td>string</td>
<td>A custom string that should be inserted into the 'rsrc' column inside the PIT table. Since a PIT table is a business vault entity, the technical record source is no longer used here.
</td>
</tr>
<tr>
<td>ledts</td>
<td>string</td>
<td>Name of the load-end-date column inside the satellites. Is optional, will use the global variable 'dbtvault_scalefree.ledts_alias' if not set here.  
</td>
</tr>

</table>