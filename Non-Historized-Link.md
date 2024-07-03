This macro creates a non-historized (former transactional) link entity, connecting two or more entities, or an entity with itself. It can be loaded by one or
more source staging tables, if multiple sources share the same buisness definitions. If multiple sources are used, it is requried that they all have the same 
number of foreign keys inside, otherwise they would not share the same business definition of that non-historized link. Additionally, a multi-source nh-link needs a [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute) defined for each source. 

In the background a non-historized link uses exactly the same loading logic as a regular link, but adds the descriptive attributes as additional payload.

Features:
* Loadable by multiple sources
* Supports multiple updates per batch and therefore initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows source mappings for deviations between source column names and nh-link column names


<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Required</th>
<th>Default Value</th>
<th>Explanation</th>
</tr>
<tr>
<td>link_hashkey</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>Name of th non-historized link hashkey column inside the stage. Should got calculated out of all business keys inside the link. 
</td>
</tr>
<tr>
<td>foreign_hashkeys</td>
<td>list of strings</td>
<td>mandatory</td>
<th>-</th>
<td>List of all hashkey columns inside the non-historized link, that refer to other hub entities. All hashkey columns must be available inside the stage area. May contain one or multiple foreign hashkeys. 
</td>
</tr>
<tr>
<td>payload</td>
<td>list of strings</td>
<td>mandatory</td>
<th>-</th>
<td>A list of all the descriptive attributes that should be the payload of this non-historized link. If the names differ between source models, this list will define how the columns are named inside the result non historized link. The mapping which columns to use from which source model then need to be defined inside the parameter 'payload' inside the variable 'source_models'.                                          
</td>
</tr>
<tr>
<td>source_models</td>
<td>string | list of dictionaries | dictionary</td>
<td>mandatory</td>
<th>-</th>
<td>For a single source entity, a String with the name of the source staging model is required. For multi source entities, a list of dictionaries with information fo reach source is required. These dictionaries need to have the key 'name', and optionally the keys 'rsrc_static', 'hk_column', 'fk_columns' and 'payload'. Especially regarding multi-source metadate, please see <a href="https://https://github.com/ScalefreeCOM/datavault4dbt/wiki/Multi-Source-Models"> this </a> wiki page!

For further information about the rsrc_static attribute, please visit the following wiki page: [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute)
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
<td>See detailed explanation below.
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
    source_models: stage_creditcard_transactions
    {%- endset -%}    

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {{ datavault4dbt.nh_link(link_hashkey=metadata_dict.get('link_hashkey'),
                            foreign_hashkeys=metadata_dict.get('foreign_hashkeys'),
                            payload=metadata_dict.get('payload'),
                            source_models=metadata_dict.get('source_models')
                            ) }}


<h1>Example 2</h1>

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
        - name: stage_creditcard_transactions
          rsrc_static: '*/VISA/Transactions/*'
        - name: stage_purchases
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

    {{ datavault4dbt.nh_link(link_hashkey=metadata_dict.get('link_hashkey'),
                            foreign_hashkeys=metadata_dict.get('foreign_hashkeys'),
                            payload=metadata_dict.get('payload'),
                            source_models=metadata_dict.get('source_models')
                            ) }}


<h2>Description</h2>
With this example, a non-historized link is created. 

* <b>link_hashkey:</b> 
    * <i>hk_creditcard_transactions_nl:</i> This hashkey column belongs to the non-historized link between creditcard and transaction, and was created at the staging layer by the stage macro.
* <b>foreign_hashkeys:</b>
    * <i>['hk_creditcard_h']</i> List of all hashkey columns inside the non-historized link, that refer to other hub entities. All hashkey columns must be available inside the stage area. This example contains only one foreign hashkey. As a result, there is only one hub connected to the non-historized link.
* <b>source_models:</b>
    * This would create a link loaded from two sources, which is not uncommon. It uses the models 'stage_creditcard_transactions' and 'stage_purchases'. For further information about the rsrc_static attribute, please visit the following wiki page: [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute)

<h2>Performance Boosting</h2>

Especially Non-Historized Links tend to have a high volume of data. In such cases, you  might want to boost the loading performance of your Non-Historized Links. With the datavault4dbt macro you have two options for this, but be aware that they **should be used with caution and only when your data meets specific requirements** (more an that later): 

- Disabling the High-Water Mark for the Loading Process
- Disabling the Deduplication of the source data

Both steps would strongly reduce complexity of the SQL used for the loading process and therefore increase the performance. 

**But to ensure your NH Link data is still valid, the stage used for the NH Link must meet specific requirements!**:

<h3>Disabling Deduplication of the source data</h3>
 
 To safely disable the deduplication, you have to verify that the underlying staging model of the NH Link only holds one row per Link Hashkey. 
 
 We highly recommend setting up a uniqueness test within a yml file, covering the hashkey column of the staging model. 

 Once this is guaranteed, you just add the following parameter to your macro call: 

    source_is_single_batch=true

If this is set to true, this *QUALIFY* statement:

    earliest_hk_over_all_sources AS (
    {# Deduplicate the unionized records again to only insert the earliest one. #}

        SELECT
            lcte.*
        FROM {{ ns.last_cte }} AS lcte

        QUALIFY ROW_NUMBER() OVER (PARTITION BY {{ link_hashkey }} ORDER BY {{ src_ldts }}) = 1

        {%- set ns.last_cte = 'earliest_hk_over_all_sources' -%}

    ),

will not be activated! 

To contiously ensure data validity within your NH Link, we also recommend setting up a uniquess test across the Link Hashkey on your NH Links. 

<h3>Disabling High-Water Mark</h3>

The High-Water Mark can be disabled safely, but typically would decreasee the performance again. 

We recommend to **try a bit what works best in your environment**. You basically have three options: 
- **Keep HWM activated**, for multi-source NH Links this would require the [rsrc_static](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute) to be defined for each source. For single source NH Links, nothing needs to be done, the HWM is activated automatically. 
- **Disable the HWM entirely**. For multi-source NH Links you just need to not specify the rsrc_static attribute. For single-source NH Links you need to add the parameter *disable_hwm=true* to your NH Link macro call.
- **Move the HWM to a previous layer**: First, you apply the previous step to disable the HWM in the NH Link. Then you implement some kind of mechanism in previous dbt layers to ensure that only records newer than what you already processed are available there. This could be especially effective when combining with different materializations of these previous layers.


