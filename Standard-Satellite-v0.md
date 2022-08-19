This macro creates a standard satellite version 0, meaning that it should be materialized as an incremental table. It should beapplied 'on top' of the staging layer, and is either connected to a Hub or a Link. On top of each version 0 satellite, a version 1 satellite should be created, using the sat_v1 macro. This extends the v0 satellite by a virtually calculated load end date. Each satellite can only be loaded by one source model, since we typically recommend a satellite split by source system.

Features:
* Can handle multiple updates per batch, without loosing intermediate changes. Therefor initial loading is supported.
* Using a dynamic high-water-mark to optimize loading performance of multiple loads

<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Explanation</th>
</tr>
<tr>
<td>parent_hashkey::string</td>
<td>Name of the hashkey column inside the stage of the object that this satellite is attached to.

    Examples:
        'hk_account_h'          The satellite would be attached to the hub account, which has the
                                column 'hk_account_h' as a hashkey column.

        'hk_account_contact_l'  The satellite would be attached to the link between account and contact,
                                which has the column 'hk_account_contact_l' as a hashkey column.
</td>
</tr>
<tr>
<td>src_hashdiff::string</td>
<td>Name of the hashdiff column of this satellite, that was created inside the staging area and is
    calculated out of the entire payload of this satellite. The stage must hold one hashdiff per
    satellite entity.

    Examples:
        'hd_account_data_sfdc_s'    Since we recommend naming the hashdiff column similar to the name
                                    of the satellite entity, just with a prefix, this would be the
                                    hashdiff column of the data satellite for account.
</td>
</tr>
<tr>
<td>src_payload::list of strings</td>
<td>A list of all the descriptive attributes that should be included in this satellite. Needs to be the
    columns that are feeded into the hashdiff calculation of this satellite.

    Examples:
        ['name', 'address', 'country', 'phone', 'email']    This satellite would hold the columns 'name',
                                                            'address', 'country', 'phone' and 'email', coming
                                                            out of the underlying staging area.
</td>
</tr>
<tr>
<td>source_model::string</td>
<td>Name of the underlying staging model, must be available inside dbt as a model. 

    Examples:
        'stage_account'     This satellite is loaded out of the stage for account.
</td>
</tr>
<tr>
<td>src_ldts::string </td>
<td>Name of the ldts column inside the source model. Is optional, will use the global variable 'dbtvault_scalefree.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_rsrc::string</td>
<td>Name of the rsrc column inside the source model. Is optional, will use the global variable 'dbtvault_scalefree.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
</table>
