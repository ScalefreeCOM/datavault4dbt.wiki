This macro creates a non-historized satellite that should be materialized as an incremental table. It should be applied 'on top' of the staging layer, and is either connected to a Hub or a Link. Besides the missing hashdiff, a non-historized satellite applies the same loading logic as a regular version 0 satellite. Each satellite can only be loaded by one source model, since we typically recommend a satellite split by source system.

Features:
* High-Perfomance loading of non-historized satellite data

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
<td>src_payload::list of strings</td>
<td>
A list of all the descriptive attributes that should be included in this satellite.

    Examples:
        ['name', 'address', 'country', 'phone', 'email']    This satellite would hold the columns 'name',
                                                            'address', 'country', 'phone' and 'email', coming
                                                            out of the underlying staging area.
</td>
</tr>
<tr>
<td>source_model::string</td>
<td>
Name of the underlying staging model, must be available inside dbt as a model. 

    Examples:
        'stage_account'     This satellite is loaded out of the stage for account.

</td>
</tr>
<tr>
<td>src_ldts::string</td>
<td>
Name of the ldts column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_rsrc::string</td>
<td>
 Name of the rsrc column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>

</table>