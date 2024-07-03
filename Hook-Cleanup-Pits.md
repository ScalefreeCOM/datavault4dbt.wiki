This macro should be used as a post hook for each PIT table, whenever a logarithmic snapshot logic is used. The macro deletes all records in a PIT table, that are no longer active. Deletion is no problem here because no actual data is deleted, only pointers to satellite entries.


<table border = "1" cellpadding = "5">

<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Required</th>
<th>Default Value</th>
<th>Explanation</th>
</tr>
<tr>
<td>snapshot_relation</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>The name of the dbt model that creates the snapshot table / view, that has the logarithmic snapshot logic applied.
</tr>
<tr>
<td>snapshot_trigger_column</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.snapshot_trigger_column</td>
<td>The name of the boolean column inside the snapshot tables, that activate/deactivate single snapshots.
</tr>
<tr>
<td>sdts</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.sdts_alias</td>
<td> The name of the snapshot date timestamp column inside the snapshot table.
</tr>
</table>

Example Usage:

An example usage for applying this macro as a post hook for a PIT table would look like this inside the PIT source_models config block: 

            "{{ config(post_hook="{{ datavault4dbt.clean_up_pit('control_snap_view') }}") }}"