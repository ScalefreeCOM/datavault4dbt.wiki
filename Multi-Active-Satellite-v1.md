This macro calulates the load end dates for multi active data, based on a multi active attribute. It must be based on a regular version 0 satellite, that would then hold multiple records per hashkey+ldts combination. You have to identify one or more attributes inside the source, that in combination with the hashkey/business key will uniquely identify a record.

Features: 
* Applies a multi-active logic on top of a regular version 0 satellite
* Calculates virtualized load-end-dates to correctly identify multiple active records per batch
* Enforces insert-only approach by view materialization
* Allows multiple attributes to be used as the multi-active-attribute


<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>sat_v0</td>
<td>string</td>
<td>Name of the underlying version 0 satellite. 
</td>
</tr>
<tr>
<td>hashkey</td>
<td>string</td>
<td>Name of the parent hashkey column inside the version 0 satellite. Would either be the hashkey of a hub or a link. Needs to be similar to the 'parent_hashkey' parameter inside the sat_v0 model.
</td>
</tr>
<tr>
<td>hashdiff</td>
<td>string</td>
<td> Name of the hashdiff column inside the underlying version 0 satellite. Needs to be similar to the 'src_hashdiff' pararmeter inside the sat_v0 model. Must include the ma_attribute in calculation.
</td>
</tr>
<tr>
<td>ma_attribute</td>
<td>string | list of strings</td>
<td>Name of the multi active attribute inside the v0 satellite. This needs to be identified under the requirement that the combination of hashkey + ldts + ma_attribute is unique over the entire stage / satellite.
</td>
</tr>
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
<tr>
<td>ledts_alias</td>
<td>string</td>
<td>Desired alias for the load end date column. Is optional, will use the global variable 'datavault4dbt.ledts_alias' if set here.  
</td>
</tr>
<tr>
<td>add_is_current_flag</td>
<td>boolean</td>
<td>Optional parameter to add a new column to the v1 sat based on the load end date timestamp (ledts). Default is false. If set to true it will add this is_current flag to the v1 sat. For each record this column will be set to true if the load end date time stamp is equal to the variable end of all times. If its not, then the record is not current and therefore it will be set to false.</td>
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

* <b>sat_v0:</b>
    * <i>contact_phonenumer_v0_mas:</i> This satellite would be the version 1 satellite of the underlying version 0 data satellite for contact phonenumber.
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