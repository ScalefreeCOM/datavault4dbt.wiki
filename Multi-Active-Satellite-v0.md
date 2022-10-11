This macro creates a multi-active satellite version 0, meaning that it should be materialized as an incremental table. It should be applied 'on top' of the staging layer, and is either connected to a Hub or a Link. On top of each version 0 multi-active satellite, a version 1 multi-active satellite should be created, using the ma_sat_v1 macro. This extends the v0 satellite by a virtually calculated load end date. Each satellite can only be loaded by one source model, since we typically recommend a satellite split by source system. If a stage model is defined as multi-active, all satellites out of that stage model need to be implemented as multi-active satellites.

Features: 
* Can handle multiple updates per batch, without loosing intermediate changes. Therefor initial loading is supported.
* Using a dynamic high-water-mark to optimize loading performance of multiple loads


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
<td>src_hashdiff</td>
<td>string</td>
<td>Name of the hashdiff column of this satellite, that was created inside the staging area and is calculated out of the entire payload of this satellite. The stage must hold one hashdiff per satellite entity.
</td>
</tr>
<tr>
<td>src_ma_key</td>
<td>string | list of strings</td>
<td>Name(s) of the multi-active keys inside the staging area. Need to be the same ones, as defined in the stage model.
</td>
</tr>
<tr>
<td>src_payload</td>
<td>list of strings</td>
<td>A list of all the descriptive attributes that should be included in this satellite. Needs to be the columns that are feeded into the hashdiff calculation of this satellite. Do not include the multi-active key in the payload of a multi-active satellite, it is included automatically!
</td>
</tr>
<tr>
<td>source_model</td>
<td>string</td>
<td>Name of the underlying staging model, must be available inside dbt as a model.
</td>
</tr>
<tr>
<tr>
<td>src_ldts</td>
<td>string</td>
<td> Name of the ldts column inside the source models. Is optional, will use the global variable 'datavault4dbt.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_rsrc</td>
<td>string</td>
<td>Name of the rsrc column inside the source models. Is optional, will use the global variable 'datavault4dbt.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
</table>

<h1>Example 1</h1>

        {{ config(materialized='view') }}

        {%- set yaml_metadata -%}
        sat_v0: 'contact_phonenumer_v0_mas'
        hashkey: 'hk_contact_h'
        hashdiff: 'hd_contact_phonenumber_mas' 
        ma_attribute:
            - phone_type
            - iid
        ledts_alias: 'valid_to'
        add_is_current_flag: true
        {%- endset -%}    

        {%- set metadata_dict = fromyaml(yaml_metadata) -%}

        {%- set sat_v0 = metadata_dict['sat_v0'] -%}
        {%- set hashkey = metadata_dict['hashkey'] -%}
        {%- set hashdiff = metadata_dict['hashdiff'] -%}
        {%- set ledts_alias = metadata_dict['ledts_alias'] -%}
        {%- set ma_attribute = metadata_dict['ma_attribute'] -%}
        {%- set add_is_current_flag = metadata_dict['add_is_current_flag'] -%}

        {{ datavault4dbt.sat_v1(sat_v0=sat_v0,
                                hashkey=hashkey,
                                hashdiff=hashdiff,
                                ma_attribute=ma_attribute,
                                ledts_alias=ledts_alias,
                                add_is_current_flag=add_is_current_flag) }}

<h2>Description</h2>

It is important that for the underlying sat v0, the regular sat_v0 macro is used.

* <b>hashkey:</b> 
    * <i>hk_contact_h:</i> The satellite would be attached to the hub contact, which has the column 'hk_contact_h' as a hashkey column.
* <b>hashdiff:</b>
    * <i>hd_contact_phonenumber_mas:</i> Since we recommend naming the hashdiff column similar to the name of the satellite entity, just with a prefix, this would be the hashdiff column of the data satellite for contacts.
* <b>ma_attribute:</b>
    * <i>['phone_type', 'iid']:</i> If a contact could have multiple mobile phonenumbers, the phone_type alone would not be enough to uniquely identify a record inside a hashkey+ldts combination. Additionally the attribute iid, which is an increasing identifier within a phone_type, is added as a ma_attribute.
* <b>ledts_alias:</b>
    * <i>valid_to:</i> The 'ledts' column will be called 'valid_to'
* <b>add_is_current_flag:</b>
    * <i>true:</i> This will add a new column to the v1 sat based on the load end date timestamp (ledts). For each record this column will be set to true if the load end date time stamp is equal to the variable end of all times