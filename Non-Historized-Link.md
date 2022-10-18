This macro creates a non-historized (former transactional) link entity, connecting two or more entities, or an entity with itself. It can be loaded by one or
more source staging tables, if multiple sources share the same buisness definitions. If multiple sources are used, it is requried that they all have the same 
number of foreign keys inside, otherwise they would not share the same business definition of that non-historized link. Additionally, a multi-source nh-link needs a [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute) defined for each source. 

In the background a non-historized link uses exactly the same loading logic as a regular link, but adds the descriptive attributes as additional payload.

Features:
* Loadable by multiple sources
* Supports multiple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows source mappings for deviations between source column names and nh-link column names


<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>link_hashkey</td>
<td>string</td>
<td>Name of th non-historized link hashkey column inside the stage. Should got calculated out of all business keys inside the link. 
</td>
</tr>
<tr>
<td>foreign_hashkeys</td>
<td>list of strings</td>
<td>List of all hashkey columns inside the non-historized link, that refer to other hub entities. All hashkey columns must be available inside the stage area. May contain one or multiple foreign hashkeys. 
</td>
</tr>
<tr>
<td>payload</td>
<td>list of strings</td>
<td>A list of all the descriptive attributes that should be the payload of this non-historized link. If the names differ between source models, this list will define how the columns are named inside the result non historized link. The mapping which columns to use from which source model then need to be defined inside the parameter 'payload' inside the variable 'source_models'.                                          
</td>
</tr>
<tr>
<td>source_models</td>
<td>string | dictionary</td>
<td>For a single source entity, a String with the name of the source staging model is required. For multi source entities, a dictionary with information about the source models is required. The keys of the dict are the names of the source models, and the value of each source model is another dictionary.This inner dictionary optionally has the keys 'rsrc_static', 'hk_column', 'fk_columns' and 'payload'.

For further information about the rsrc_static attribute, please visit the following wiki page: [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute)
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
</table>

<h1>Example 1</h1>

    {{ config(materialized='incremental') }}

    {%- set yaml_metadata -%}
    link_hashkey: 'hk_creditcard_transactions_nl'
    foreign_hashkeys: 
        - 'hk_creditcard_h'
    payload:
        - transactionid
        - amount
        - currency_code
        - is_canceled
        - transaction_date
    source_models:
        stage_creditcard_transactions:
            rsrc_static: '*/VISA/Transactions/*'
        stage_purchases:
            link_hk: 'transaction_hashkey'
            fk_columns: ['creditcard_hkey']
            payload: 
                - id
                - amount_CUR
                - currency
                - status_flag
                - date
            rsrc_static: '*/SHOP/Creditcard_Purchases/*'
    {%- endset -%}    

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {%- set link_hashkey = metadata_dict['link_hashkey'] -%}
    {%- set foreign_hashkeys = metadata_dict['foreign_hashkeys'] -%}
    {%- set payload = metadata_dict['payload'] -%}
    {%- set source_models = metadata_dict['source_models'] -%}


    {{ datavault4dbt.nh_link(link_hashkey=link_hashkey,
                            foreign_hashkeys=foreign_hashkeys,
                            payload=payload,
                            source_models=source_models) }}


<h2>Description</h2>
With this example, a non-historized link is created. 

* <b>link_hashkey:</b> 
    * <i>hk_creditcard_transactions_nl:</i> This hashkey column belongs to the non-historized link between creditcard and transaction, and was created at the staging layer by the stage macro.
* <b>foreign_hashkeys:</b>
    * <i>['hk_creditcard_h']</i> List of all hashkey columns inside the non-historized link, that refer to other hub entities. All hashkey columns must be available inside the stage area. This example contains only one foreign hashkey. As a result, there is only one hub connected to the non-historized link.
* <b>source_models:</b>
    * This would create a link loaded from two sources, which is not uncommon. It uses the models 'stage_creditcard_transactions' and 'stage_purchases'. For further information about the rsrc_static attribute, please visit the following wiki page: [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute)

     