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
<th>Required</th>
<th>Default Value</th>
<th>Explanation</th>
</tr>
<tr>
<td>pit_type</td>
<td>string</td>
<td>optional</td>
<td>None</td>
<td>String to insert into the 'pit_type' column. Allows for future implementations of other PIT variants, like T-PITs etc. Can be set freely, something like 'PIT' could be the default. String needs to be prefixed by a "!" on BigQuery.
</td>
</tr>
<tr>
<td>tracked_entity</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>Name of the tracked Hub entity. Must be available as a model inside the dbt project.
</td>
</tr>
<tr>
<td>hashkey</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>The name of the hashkey column inside the previously refered Hub entity.
</td>
</tr>
<tr>
<td>sat_names</td>
<td>list of strings</td>
<td>mandatory</td>
<th>-</th>
<td>A list of all the satellites that should be included in this PIT table. Can only be satellites that are attached to the tracked Hub, and should typically include all those satellites. You should always refer here to the version 1 satellites, since those hold the load-end-date. The macro currently supports regular satellites and nh-satellites.
</td>
</tr>
<tr>
<td>snapshot_relation</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>The name of the snapshot relation. It needs to be available as a model inside this dbt project.
</td>
</tr>
<tr>
<td>snapshot_trigger_column</td>
<td>string</td>
<td>important</td>
<td>None</td>
<td>The name of the column inside the previously mentioned snapshot relation, that is boolean and identifies the snapshots that should be included in the PIT table.
</td>
</tr>
<tr>
<td>dimension_key</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>The desired name of the dimension key inside the PIT table. Should follow some naming conventions. Recommended is the name of the hashkey with a '_d' suffix.</td>
</tr>
<tr>
<td>ldts</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.ldts_alias</td>
<td>Name of the ldts column inside all source models. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>custom_rsrc</td>
<td>string</td>
<td>optional</td>
<td>None</td>
<td>A custom string that should be inserted into the 'rsrc' column inside the PIT table. Since a PIT table is a business vault entity, the technical record source is no longer used here.
</td>
</tr>
<tr>
<td>ledts</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.ledts_alias</td>
<td>Name of the load-end-date column inside the satellites. 
</td>
</tr>
<tr>
<td>sdts</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.sdts_alias</td>
<td>Name of the snapshot date timestamp column inside the snapshot table. set here.  
</td>
</tr>

</table>

<h1>Example 1</h1>

    {{ config(materialized='incremental',
            post_hook="{{ datavault4dbt.clean_up_pit('control_snap_v1') }}") }}

    {%- set yaml_metadata -%}
    pit_type: '!Regular PIT'
    tracked_entity: 'account_h'
    hashkey: 'hk_account_h'
    sat_names:
        - account_lroc_p_s
        - account_lroc_n_s
        - account_hroc_p_s
        - account_hroc_n_s
    snapshot_relation: 'control_snap_v1'
    snapshot_trigger_column: 'is_active'
    dimension_key: 'hk_account_d'
    custom_rsrc: 'PIT table for SAP/Accounts. For more information see our Wiki!'
    {%- endset -%}    

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {{ datavault4dbt.pit(pit_type=metadata_dict.get('pit_type'),
                                    tracked_entity=metadata_dict.get('tracked_entity'),
                                    hashkey=metadata_dict.get('hashkey'),
                                    sat_names=metadata_dict.get('sat_names'),
                                    snapshot_relation=metadata_dict.get('snapshot_relation'),
                                    snapshot_trigger_column=metadata_dict.get('snapshot_trigger_column'),
                                    dimension_key=metadata_dict.get('dimension_key'),
                                    custom_rsrc=metadata_dict.get('custom_rsrc')) }}


<h2>Description</h2>                                 
With this example, a PIT Table is created. In line three of this example, the post hook "clean_up_pit" is used. For further information about the hook, click on the following link: <a href='https://github.com/ScalefreeCOM/datavault4dbt/wiki/Hook-Cleanup-Pits'> Hook Clean Up PITs </a>

* <b>pit_type:</b>
    * <i>Regular PIT:</i> PIT type is set to 'Regular PIT'. Optional.
* <b>tracked_entity:</b>
    * <i>account_h:</i> This PIT table tracks the Hub Account.
* <b>hashkey:</b> 
    * <i>hk_account_h:</i> The name of the hashkey column ('hk_account_h') inside the previously refered Hub entity ('account_h'). 
* <b>sat_names:</b>
    * <i>['account_lroc_p_s','account_lroc_n_s','account_hroc_p_s','account_hroc_n_s']:</i> This four satellites are inclueded in the PIT table.
* <b>snapshot_relation:</b>
    * <i>control_snap_v1:</i> The name of the snapshot relation.
* <b>snapshot_trigger_column:</b>
    * <i>is_active:</i> The name of the column inside the previously mentioned snapshot relation that is boolean and identifies the snapshots that should be included in the PIT table.
* <b>dimension_key:</b>
    * <i>hk_account_d:</i> The desired name of the dimension key inside the PIT table.
* <b>custom_rsrc:</b>
    * <i>PIT table for SAP/Accounts.:</i> A custom string that should be inserted into the 'rsrc' column inside the PIT table. Optional.