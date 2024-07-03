This macro creates a Record Tracking Satellite and is most commonly used to track the appearances of hashkeys (calculated out of business keys) inside one or multiple source systems. This can either be the hashkey of a hub, or the hashkey of a link. Therefore Record Tracking Satellites can be build both for Hubs and Links. Typically if a hub is loaded from three sources, the corresponding Record Tracking Satellite would track the same three sources, since they apparently share the same business definition. If the record tracking satellite is loaded by multiple sources, for each source a rsrc_static must be defined, and optionally the name of the hashkey column inside that source, if it deviates between sources.

Features:
* Tracks the appearance of a specific hashkey in one or more staging areas
* Allows source mappings for deviations between the hashkey name inside the stages and the target
* Supports mutliple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Can either track link- or hub-hashkeys

<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Required</th>
<th>Default Value</th>
<th>Explanation</th>
</tr>
<tr>
<td>tracked_hashkey</td>
<td>string</td>
<td>mandatory</td>
<th>-</th>
<td>The name of the hashkey column you want to track. Needs to be available in the underlying staging layer. If you want to track multiple hashkeys out of one stage, you need to create one record tracking satellite for each hashkey. 
</td>
</tr>
<tr>
<td>source_models</td>
<td>string | list of dictionaries | dictionary</td>
<td>mandatory</td>
<th>-</th>
<td>For a single source entity, a String with the name of the source staging model is required. For multi source entities, please see:
<a href="https://github.com/ScalefreeCOM/datavault4dbt/wiki/Multi-Source-Models"> Multi-Source-Models</a>. The inner dictionaries need to have 'name' as a key, and 
optionally the keys 'rsrc_static' and 'hk_column'.
</td>
</tr>
<tr>
<td>disable_hwm</td>
<td>boolean</td>
<td>optional</td>
<td>False</td>
<td>Whether the automatic application of a High-Water Mark (HWM) should be disabled or not. By default this is set to false, so the HWM is enabled.
</td>
</tr>
<tr>
<td>src_ldts</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.ldts_alias</td>
<td>Name of the ldts column inside the source models. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_rsrc</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.rsrc_alias</td>
<td>Name of the rsrc column inside the source models. Is optional, will use the global variable 'datavault4dbt.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_stg</td>
<td>string</td>
<td>optional</td>
<td>datavault4dbt.stg_alias</td>
<td> Name of the column containing information about the source stage model. </td>
</tr>
</table>

<h1>Example 1</h1>

    {{ config(materialized='incremental') }}

    {%- set yaml_metadata -%}
    tracked_hashkey: hk_customer_h
    source_models: stg_customers
    {%- endset -%}    

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {{ datavault4dbt.rec_track_sat(tracked_hashkey=metadata_dict.get('tracked_hashkey'),
                                    source_models=metadata_dict.get('source_models'),
                                    src_ldts=metadata_dict.get('src_ldts'),
                                    src_rsrc=metadata_dict.get('src_rsrc'),
                                    src_stg=metadata_dict.get('src_stg'),
                                    disable_hwm=metadata_dict.get('disable_hwm')) }}

<h2>Description</h2>
With this example, a record tracking satellite for the hashkey <i>hk_customer_h</i> inside the stage <i>stg_customers</i> is created. 

* <b>tracked_hashkey:</b>
  * <i>hk_customer_h: </i>This hashkey column belongs to the customer hub and is available inside the defined staging model.
* <b>source_models:</b>
  * <i>stg_customers:</i> Since the customer_h is only loaded from one source, the corresponding record tracking satellite is also only loaded from one source. rsrc_static is not defined, because it is not required for single source entities.

<h1>Example 2</h1>

    {{ config(materialized='incremental') }}

    {%- set yaml_metadata -%}
    tracked_hashkey: hk_customer_h
    source_models:
        - name: stg_customers
          rsrc_static: 'TPC_H_SF1.Customer'
        - name: stg_suppliers
          hk_column: hk_supplier_h
          rsrc_static: 'TPC_H_SF1.Supplier'
    {%- endset -%}    

    {%- set metadata_dict = fromyaml(yaml_metadata) -%}

    {{ datavault4dbt.rec_track_sat(tracked_hashkey=metadata_dict.get('tracked_hashkey'),
                                    source_models=metadata_dict.get('source_models')) }}

<h2>Description</h2>
With this example, a record tracking satellite for the customer hub, which is loaded by two stages. The customer hashkey inside the hub is appearently named differently across both source stage models. 

* <b>tracked_hashkey:</b>
  * <i>hk_customer_h: </i>This hashkey column belongs to the customer hub and is used as a column name inside the record tracking satellite.
* <b>source_models:</b>
  * Since the customer_h is loaded from two source models, the record tracking satellite should track exactly the same sources. Inside <i>stg_supplier</i> the column used for the customer hashkey is called unlike inside <i>stg_customer</i>. Therefore the actual name inside the stage is defined as <i>hk_column</i> for <i>stg_suppliers</i>.


<h2>Disabling High-Water Mark</h2>

The High-Water Mark can be disabled safely, but typically would decreasee the performance again. 

We recommend to **try a bit what works best in your environment**. You basically have three options: 
- **Keep HWM activated**, for multi-source Record-Tracking-Satellites this would require the [rsrc_static](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute) to be defined for each source. For single source Record-Tracking-Satellites, nothing needs to be done, the HWM is activated automatically. 
- **Disable the HWM entirely**. For multi-source Record-Tracking-Satellites you just need to not specify the rsrc_static attribute. For single-source Record-Tracking-Satellites you need to add the parameter *disable_hwm=true* to your Record-Tracking-Satellite macro call.
- **Move the HWM to a previous layer**: First, you apply the previous step to disable the HWM in the Record-Tracking-Satellites. Then you implement some kind of mechanism in previous dbt layers to ensure that only records newer than what you already processed are available there. This could be especially effective when combining with different materializations of these previous layers.