This macro creates a multi-active satellite version 0, meaning that it should be materialized as an incremental table. It should be applied 'on top' of the staging layer, and is either connected to a Hub or a Link. On top of each version 0 multi-active satellite, a version 1 multi-active satellite should be created, using the ma_sat_v1 macro. This extends the v0 satellite by a virtually calculated load end date. Each satellite can only be loaded by one source model, since we typically recommend a satellite split by source system. 

If a stage model is defined as multi-active, all satellites out of that stage model need to be implemented as multi-active satellites.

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
<td>src_ma_key</td>
<td>string | list of strings</td>
<td>mandatory</td>
<th>-</th>
<td>Name(s) of the multi-active keys inside the staging area. Need to be the same ones, as defined in the stage model.
</td>
</tr>
<tr>
<td>src_payload</td>
<td>list of strings</td>
<td>mandatory</td>
<th>-</th>
<td>A list of all the descriptive attributes that should be included in this satellite. Needs to be the columns that are feeded into the hashdiff calculation of this satellite. Do not include the multi-active key in the payload of a multi-active satellite, it is included automatically!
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
</table>

<h1>Example 1</h1>

    {{ config(materialized='incremental') }}

    {%- set yaml_metadata -%}
    source_model: 'stg_customer'
    parent_hashkey: 'hk_customer_h'
    src_hashdiff: 'hd_customer_s'
    src_ma_key: 'ma_attribute'
    src_payload: 
        - phonenumber
        - address
    {%- endset -%}

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {{ datavault4dbt.ma_sat_v0(source_model=metadata_dict.get('source_model'),
                            parent_hashkey=metadata_dict.get('parent_hashkey'),
                            src_hashdiff=metadata_dict.get('src_hashdiff'),
                            src_ma_key=metadata_dict.get('src_ma_key'),
                            src_payload=metadata_dict.get('src_payload')) }}

<h2>Description</h2>


* <b>source_model:</b> 
    * <i>stg_customer:</i> This satellite is created out of the stage for customer data. The stage must be set up as a multi active stage to enable proper hashdiff calculation.
* <b>parent_hashkey:</b>
    * <i>hk_customer_h:</i> The multi active satellite is attached to the main business object of <i>stg_customer</i>, which is the Hub customer. The hashkey of that hub is <i>hk_customer_h</i>.
* <b>src_hashdiff:</b> 
    * <i>hd_customer_s</i>: The hashdiff column inside the staging model that belongs to this satellite. Needs to have the same input attributes as the payload of this satellite.
* <b>src_ma_key:</b>
    * <i>'ma_attribute':</i> For each hashkey and load date, there are multiple ma_attributes that are active at the same time. The combination of hashkey and ma_attribute needs to be unique per ldts.
* <b>src_payload:</b>
    * <i>['phonenumber', 'address']:</i> The multi active satellite for customers needs to contain all descriptive attributes that belong to customers. Need to be the same columns as used for the hashdiff calculation of this satellite.