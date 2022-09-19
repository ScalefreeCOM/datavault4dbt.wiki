This macro creates a non-historized satellite that should be materialized as an incremental table. It should be applied 'on top' of the staging layer, and is either connected to a Hub or a Link. Besides the missing hashdiff, a non-historized satellite applies the same loading logic as a regular version 0 satellite. Each satellite can only be loaded by one source model, since we typically recommend a satellite split by source system.

Features:
* High-Perfomance loading of non-historized satellite data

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
<td>src_payload</td>
<td>string | list of strings</td>
<td>A list of all the descriptive attributes that should be included in this satellite.
</td>
</tr>
<tr>
<td>source_model</td>
<td>string</td>
<td>Name of the underlying staging model, must be available inside dbt as a model. 
</td>
</tr>
<tr>
<td>src_ldts</td>
<td>string</td>
<td>Name of the ldts column inside the source models. Is optional, will use the global variable 'datavault4dbt.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.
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

        {{ config(materialized='incremental',
                unique_key='hk_creditcard_transactions_nl') }}

        {%- set yaml_metadata -%}
        parent_hashkey: 'hk_creditcard_transactions_nl'
        src_payload:
            - invoice_address
            - vendor_name
        source_model: 'stage_creditcard_transactions'
        {%- endset -%}    

        {%- set metadata_dict = fromyaml(yaml_metadata) -%}

        {%- set parent_hashkey = metadata_dict['parent_hashkey'] -%}
        {%- set src_payload = metadata_dict['src_payload'] -%}
        {%- set source_model = metadata_dict['source_model'] -%}


        {{ datavault4dbt.nh_link(link_hashkey=link_hashkey,
                                foreign_hashkeys=foreign_hashkeys,
                                payload=payload,
                                source_model=source_model) }}          


<h2>Description</h2>
With this example, a non-historized Satellite is created. Under normal circumstances, all descriptive attributes of a transaction are integrated into a non-historized link. In this example, there are some attributes that contain personal identifiable information (PII), which has to be treated differently than the other attributes. For that split, the non-historized satellite comes into play: all PII-attributes are integrated into a non-historized satellite, which is attached to the corresponding non-historized link.                       

* <b>parent_hashkey:</b> 
    * <i>hk_creditcard_transactions_nl:</i>  The satellite would be attached to the non-historized link creditcard_transaction, which has the column 'hk_creditcard_transactions_nl' as a hashkey column.
* <b>src_payload:</b>
    * <i>['invoice_address','vendor_name']:</i> This satellite would hold the columns 'invoice_address' and 'vendor_name' out of the underlying staging area.
* <b>source_model:</b>
    * <i>stage_creditcard_transactions:</i> This satellite is loaded out of the stage for creditcard_transactions
