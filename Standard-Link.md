This macro creates a link entity, connecting two or more entities, or an entity with itself. It can be loaded by one or more source staging tables, if multiple sources share the same buisness definitions. Typically a link would only be loaded by multiple sources, if those multiple sources also share the business defintions of the hubs, and therefor load the connected hubs together aswell. If multiple sources are used, it is requried that they all have the same number of foreign keys inside, otherwise they would not share the same business definition of that link. Additionally, a multi-source link needs a [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute) defined for each source. 

Features:
* Loadable by multiple sources
* Supports multiple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows source mappings for deviations between source column names and hub column names


<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>link_hashkey</td>
<td>string</td>
<td>Name of the link hashkey column inside the stage. Should got calculated out of all business keys inside the link. 
</td>
</tr>
<tr>
<td>foreign_hashkeys</td>
<td>list of strings</td>
<td>List of all hashkey columns inside the link, that refer to other hub entities. All hashkey columns must be available inside the stage area.
</td>
</tr>
<tr>
<td>source_models</td>
<td>string | list of dictionaries | dictionary</td>
<td>For a single source entity, a String with the name of the source staging model is required. For multi source entities, a list of dictionaries with information about the source models is required. For more information see <a href="https://https://github.com/ScalefreeCOM/datavault4dbt/wiki/Multi-Source-Models"> this </a> wiki page! The dictionaries need to have the keys 'name' and optionally the keys 'rsrc_static', 'hk_column' and 'fk_columns'.

For further information about the rsrc_static attribute, please visit the following wiki page: [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute)
</td>
</tr>
<tr>
<td>disable_hwm</td>
<td>boolean</td>
<td>Whether the automatic application of a High-Water Mark (HWM) should be disabled or not. By default this is set to false, so the HWM is enabled.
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
</table>

<h1>Example 1</h1>

    {{ config(materialized='incremental') }}

    {%- set yaml_metadata -%}
    link_hashkey: 'hk_opportunity_account_l'
    foreign_hashkeys: 
        - 'hk_opportunity_h'
        - 'hk_account_h'
    source_models: stage_opportunity
    {%- endset -%}    

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {%- set link_hashkey = metadata_dict['link_hashkey'] -%}
    {%- set foreign_hashkeys = metadata_dict['foreign_hashkeys'] -%}
    {%- set source_models = metadata_dict['source_models'] -%}


    {{ datavault4dbt.link(link_hashkey=link_hashkey,
            foreign_hashkeys=foreign_hashkeys,
            source_models=source_models) }}


<h2>Description</h2>
With this example, a regular standard link is created. The created link represents a single source link because there is only one underlying source model defined in the metadata.

* <b>link_hashkey:</b> 
    * <i>hk_opportunity_account_l:</i> This hashkey column belongs to the link between opportunity and account, and was created at the staging layer by the stage macro.
* <b>foreign_hashkeys:</b>
    * <i>['hk_opportunity_h', 'hk_account_h']</i> The link between opportunity and account needs to containt both the hashkey of account and contact to enable joins the the corresponding hub entities.
* <b>source_models:</b>
    * This would create a link loaded from only one source, which is not uncommon. It uses the model 'stage_account'. The rsrc_static attribute is not set, because it is not required for single source entities. For further information about the rsrc_static attribute, please visit the following wiki page: [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute).


<h1>Example 2</h1>

    {{ config(materialized='incremental') }}

    {%- set yaml_metadata -%}
    link_hashkey: 'hk_opportunity_account_l'
    foreign_hashkeys: 
        - 'hk_opportunity_h'
        - 'hk_account_h'
    source_models:
        - name: stage_opportunity
          rsrc_static: '*/SALESFORCE/Opportunity/*'
        - name: stage_account
          rsrc_static: '*/SAP/Account/*'
          link_hk: 'hashkey_account_opportunity'
          fk_columns: 
              - hashkey_opportunity
              - hashkey_account
    {%- endset -%}    

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {%- set link_hashkey = metadata_dict['link_hashkey'] -%}
    {%- set foreign_hashkeys = metadata_dict['foreign_hashkeys'] -%}
    {%- set source_models = metadata_dict['source_models'] -%}


    {{ datavault4dbt.link(link_hashkey=link_hashkey,
            foreign_hashkeys=foreign_hashkeys,
            source_models=source_models) }}



<h2>Description</h2>
With this example, a regular standard link is created. The created link represents a multi source link because there are multiple underlying source models defined.

* <b>link_hashkey:</b> 
    * <i>hk_opportunity_account_l:</i> This hashkey column belongs to the link between opportunity and account, and was created at the staging layer by the stage macro.
* <b>foreign_hashkeys:</b>
    * <i>['hk_opportunity_h', 'hk_account_h']</i> The link between opportunity and account needs to containt both the hashkey of account and contact to enable joins the the corresponding hub entities.
* <b>source_models:</b>
    * This would create a link loaded from two sources, which is also not uncommon. With "link_hk" and "fk_columns" defined differently for stage_account, a source mapping is enabled, that allows users to use different input columns for different source models. 
    * For further information about the rsrc_static attribute, please visit the following wiki page: [rsrc_static Attribute](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute)


<h2>Disabling High-Water Mark</h2>

The High-Water Mark can be disabled safely, but typically would decreasee the performance again. 

We recommend to **try a bit what works best in your environment**. You basically have three options: 
- **Keep HWM activated**, for multi-source Links this would require the [rsrc_static](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute) to be defined for each source. For single source Links, nothing needs to be done, the HWM is activated automatically. 
- **Disable the HWM entirely**. For multi-source Links you just need to not specify the rsrc_static attribute. For single-source Links you need to add the parameter *disable_hwm=true* to your Link macro call.
- **Move the HWM to a previous layer**: First, you apply the previous step to disable the HWM in the Links. Then you implement some kind of mechanism in previous dbt layers to ensure that only records newer than what you already processed are available there. This could be especially effective when combining with different materializations of these previous layers.