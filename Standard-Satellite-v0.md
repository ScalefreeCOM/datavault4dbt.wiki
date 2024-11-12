This macro creates a standard satellite version 0, meaning that it should be materialized as an incremental table. It should be applied 'on top' of the staging layer, and is either connected to a Hub or a Link. On top of each version 0 satellite, a version 1 satellite should be created, using the sat_v1 macro. This extends the v0 satellite by a virtually calculated load end date. Each satellite can only be loaded by one source model, since we typically recommend a satellite split by source system.

Features:
* Can handle multiple updates per batch, without loosing intermediate changes. Therefor initial loading is supported.
* Using a dynamic high-water-mark to optimize loading performance of multiple loads

<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Required</th>
<th>Default Value</th>
<th>Explanation</th>
</tr>
<tr>
<td>parent_hashkey</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>Name of the hashkey column inside the stage of the object that this satellite is attached to.
</td>
</tr>
<tr>
<td>src_hashdiff</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>Name of the hashdiff column of this satellite, that was created inside the staging area and is calculated out of the entire payload of this satellite. The stage must hold one hashdiff per satellite entity.
</td>
</tr>
<tr>
<td>src_payload</td>
<td>list of strings</td>
<td>mandatory</td>
<th>-</th>
<td>A list of all the descriptive attributes that should be included in this satellite. Needs to be the columns that are feeded into the hashdiff calculation of this satellite.
</td>
</tr>
<tr>
<td>source_model</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>Name of the underlying staging model, must be available inside dbt as a model. 
</td>
</tr>
<tr>
<td>src_ldts</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.ldts_alias</td>
<td>Name of the ldts column inside the source model. Is optional, will use the global variable 'datavault4dbt.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_rsrc</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.rsrc_alias</td>
<td>Name of the rsrc column inside the source model. Is optional, will use the global variable 'datavault4dbt.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>disable_hwm</td>
<td>boolean</td>
<td>optional</td>
<td>False</td>
<td>Whether the automatic application of a High-Water Mark (HWM) should be disabled or not.
</td>
</tr>
<tr>
<td>source_is_single_batch</td>
<td>boolean</td>
<td>optional</td>
<td>False</td>
<td>Boosts performance by disabling QUALIFY statement. Only activate this if you make sure that underlying staging model only holds one row per entry. See non-historized link for more details.
</td>
</tr>
</table>

<h1>Example 1</h1>

    {{ config(materialized='incremental') }}

    {%- set yaml_metadata -%}
    parent_hashkey: 'hk_account_h'
    src_hashdiff: 'hd_account_s'
    src_payload:
        - name
        - address
        - phone
        - email    
    source_model: 'stage_account'
    {%- endset -%}    

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {{ datavault4dbt.sat_v0(parent_hashkey=metadata_dict.get('parent_hashkey'),
                            src_hashdiff=metadata_dict.get('src_hashdiff'),
                            source_model=metadata_dict.get('source_model'),
                            src_payload=metadata_dict.get('src_payload')) }}

<h2>Description</h2>
With this example, a regular standard Satellite in version 0 is created. Important is that the payload needs to contain the exact same attributes as the corresponding hashdiff column, which was created in the staging area.

* <b>parent_hashkey:</b> 
    * <i>hk_account_h:</i> The satellite would be attached to the hub account, which has the column 'hk_account_h' as a hashkey column.
* <b>src_hashdiff:</b>
    * <i>hd_account_s</i> Since we recommend naming the hashdiff column similar to the name of the satellite entity, just with a prefix, this would be the hashdiff column of the data satellite for account.
* <b>src_payload:</b> This satellite would hold the columns 'name', 'address', 'phone' and 'email', coming out of the underlying staging area.
* <b>source_models:</b>
    * <i>stage_account</i>: This satellite is loaded out of the stage for account.