This macro calculates a virtualized load end date on top of a version 0 reference satellite. This column is generated for usage in the reference tables, and only virtualized to follow the insert-only approach. Usually one version 1 sat would be created for each version 0 sat. A version 1 satellite should be materialized as a view by default. 

Compared to a regular version 1 Satellite, a version 1 reference Satellite includes the parent reference keys, instead of a parents Hashkey. Besides that, it shares the same features as a standard v1 Satellite, which are: 

* Calculating a virtualized load-end-date on top of a version 0 satellite
* Enforces insert-only approach without loosing time ranges for business vault entities


<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Required</th>
<th>Default Value</th>
<th>Explanation</th>
</tr>
<tr>
<td>ref_sat_v0</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>Name of the underlying version 0 refrence_satellite. 
</td>
</tr>
<tr>
<td>ref_keys</td>
<td>string/list</td>
<td>mandatory</td>
<th>-</th>
<td>Name of the references key(s) inside the parent reference Hub. Should be the same as defined in the underlying version 0 reference Satellite. 
</td>
</tr>
<tr>
<td>hashdiff</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>Name of the hashdiff column inside the underlying version 0 reference satellite. Needs to be similar to the 'src_hashdiff' pararmeter inside the sat_v0 model. 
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
</table>


<h1>Example 1</h1>

    {{ config(materialized='view',
            schema='Core') }}

    {%- set yaml_metadata -%}
    ref_sat_v0: nation_0_rs
    ref_keys: N_NATIONKEY
    hashdiff: hd_nation_rs
    add_is_current_flag: true
    {%- endset -%}      

    {% set metadata_dict = fromyaml(yaml_metadata) %}

    {{ datavault4dbt.ref_sat_v1(ref_sat_v0=metadata_dict.get('ref_sat_v0'),
                        ref_keys=metadata_dict.get('ref_keys'),
                        hashdiff=metadata_dict.get('hashdiff'),
                        add_is_current_flag=mmetadata_dict.get('add_is_current_flag')) }}
 

<h2>Description</h2>
With this example, a reference Satellite in version 1 is created. Due to the fact that a version 1 Satellite always calculates the LoadEndDate, the two parameters ledts_alias and add_is_current_flag are set in in this macro. For detailed information on the attributes, look at the table above.

* <b>ref_sat_v0:</b>
    * <i>nation_0_rs:</i> This satellite would be the version 1 reference satellite of the underlying version 0 reference satellite for nation.
* <b>ref_keys:</b> 
    * <i>N_NATIONKEY:</i>  The satellite would be attached to the reference hub 'nation_rh', which has the column 'N_NATIONKEY' as a reference key column.
* <b>hashdiff:</b>
    * <i>hd_nation_rs:</i> Since we recommend naming the hashdiff column similar to the name of the satellite entity, just with a prefix, this would be the hashdiff column of the reference satellite for nation.
* <b>ledts_alias:</b>
    * <i>loadenddate:</i> The 'ledts' column will be called 'loadenddate'
* <b>add_is_current_flag:</b>
    * <i>true:</i> This will add a new column to the v1 sat based on the load end date timestamp (ledts). For each record this column will be set to true if the load end date time stamp is equal to the variable end of all times


<h2>Compiled SQL</h2>

<details>
    <summary>Click Me!</summary>

    WITH


    end_dated_source AS (

        SELECT
            
            N_NATIONKEY,
            
            hd_nation_rs,
            rsrc,
            ldts,
            COALESCE(LEAD(ldts - INTERVAL '1 MICROSECOND') OVER (PARTITION BY N_NATIONKEY ORDER BY ldts),TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS')) as ledts,
            
            N_COMMENT,
            N_NAME,
            N_REGIONKEY
        FROM datavault4dbt_demo.core_Core.nation_rs

    )

    SELECT
        
        N_NATIONKEY,
        
        hd_nation_rs,
        rsrc,
        ldts,
        ledts,
            CASE WHEN ledts = TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS')
            THEN TRUE
            ELSE FALSE
            END AS IS_CURRENT,
        
            N_COMMENT,
            N_NAME,
            N_REGIONKEY
    FROM end_dated_source

</details>        