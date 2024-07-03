This macro calculates a virtualized load end date on top of a version 0 satellite. This column is generated for usage in the PIT tables, and only virtualized to follow the insert-only approach. Usually one version 1 sat would be created for each version 0 sat. A version 1 satellite should be materialized as a view by default. 

Features: 
* Calculating a virtualized load-end-date on top of a version 0 satellite
* Enforces insert-only approach without losing time ranges for business vault entities


<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Required</th>
<th>Default Value</th>
<th>Explanation</th>
</tr>
<tr>
<td>sat_v0</td>
<td>string</td>
<td>mandatory</td>
<th>-</th><td>Name of the underlying version 0 satellite. 
</td>
</tr>
<tr>
<td>hashkey</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>Name of the parent hashkey column inside the version 0 satellite. Would either be the hashkey of a hub or a link. Needs to be similar to the 'parent_hashkey' parameter inside the sat_v0 model.
</td>
</tr>
<tr>
<td>hashdiff</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>Name of the hashdiff column inside the underlying version 0 satellite. Needs to be similar to the 'src_hashdiff' pararmeter inside the sat_v0 model. 
</td>
</tr>
<tr>
<td>src_ldts</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.ldts_alias</td>
<td> Name of the ldts column inside the source models. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_rsrc</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.rsrc_alias</td>
<td>Name of the rsrc column inside the source models. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>ledts_alias</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.ledts_alias</td>
<td>Desired alias for the load end date column.
</td>
</tr>
<tr>
<td>add_is_current_flag</td>
<td>boolean</td>
<td>optional</td>
<td>False</td>
<td>Optional parameter to add a new column to the v1 sat based on the load end date timestamp (ledts). If set to true it will add this is_current flag to the v1 sat. For each record this column will be set to true if the load end date time stamp is equal to the variable end of all times. If its not, then the record is not current therefore it will be set to false.
</td>
</tr>
<tr>
<td>include_payload</td>
<td>boolean</td>
<td>optional</td>
<td>True</td>
<td>Optional parameter to specify if the v1 sat should have the payload columns from sat v0 or not.
</td>
</tr>

</table>

<h1>Example 1</h1>

    {{ config(materialized='view') }}

    {%- set yaml_metadata -%}
    sat_v0: 'account_v0_s'
    hashkey: 'hk_account_h'
    hashdiff: 'hd_account_s'   
    ledts_alias: 'loadenddate'
    add_is_current_flag: true
    {%- endset -%}    

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {{ datavault4dbt.sat_v1(sat_v0=metadata_dict.get('sat_v0'),
                            hashkey=metadata_dict.get('hashkey'),
                            hashdiff=metadata_dict.get('hashdiff'),
                            ledts_alias=metadata_dict.get('ledts_alias'),
                            add_is_current_flag=metadata_dict.get('add_is_current_flag')) }}
 

<h2>Description</h2>
With this example, a regular standard Satellite in version 1 is created. Due to the fact, that a version 1 Satellite always calculates the LoadEndDate, the two parameters ledts_alias and add_is_current_flag are set in in this macro. For detailed information on the attributes, look at the table above.

* <b>sat_v0:</b>
    * <i>account_v0_s:</i> This satellite would be the version 1 satellite of the underlying version 0 data satellite for account.
* <b>hashkey:</b> 
    * <i>hk_account_h:</i>  The satellite would be attached to the hub account, which has the column 'hk_account_h' as a hashkey column.
* <b>hashdiff:</b>
    * <i>hd_account_s:</i> Since we recommend naming the hashdiff column similar to the name of the satellite entity, just with a prefix, this would be the hashdiff column of the data satellite for account.
* <b>ledts_alias:</b>
    * <i>loadenddate:</i> The 'ledts' column will be called 'loadenddate'
* <b>add_is_current_flag:</b>
    * <i>true:</i> This will add a new column to the v1 sat based on the load end date timestamp (ledts). For each record this column will be set to true if the load end date time stamp is equal to the variable end of all times