This macro calculates a virtualized load end date on top of a version 0 satellite. This column is generated for usage in the PIT tables, and only virtualized to follow the insert-only approach. Usually one version 1 sat would be created for each version 0 sat. A version 1 satellite should be materialized as a view by default. 

Features: 
* Calculating a virtualized load-end-date on top of a version 0 satellite
* Enforces insert-only approach without loosing time ranges for business vault entities


<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Explanation</th>
</tr>
<tr>
<td>sat_v0::string</td>
<td>Name of the underlying version 0 satellite. 

    Examples:
        'account_data_sfdc_0_s'     This satellite would be the version 1 satellite of the underlying
                                    version 0 data satellite for account.
</td>
</tr>
<tr>
<td>hashkey::string</td>
<td>Name of the parent hashkey column inside the version 0 satellite. Would either be the hashkey of a hub or a link. Needs to be similar to the 'parent_hashkey' parameter inside the sat_v0 model.

    Examples: 
        'hk_account_h'          The satellite would be attached to the hub account, which has the
                                column 'hk_account_h' as a hashkey column.

        'hk_account_contact_l'  The satellite would be attached to the link between account and contact,
                                which has the column 'hk_account_contact_l' as a hashkey column.
</td>
</tr>
<tr>
<td>hashdiff::string</td>
<td>Name of the hashdiff column inside the underlying version 0 satellite. Needs to be similar to the 'src_hashdiff' pararmeter inside the sat_v0 model. 

    Examples:
        'hd_account_data_sfdc_s'    Since we recommend naming the hashdiff column similar to the name
                                    of the satellite entity, just with a prefix, this would be the
                                    hashdiff column of the data satellite for account.
</td>
</tr>
<tr>
<td>src_ldts::string</td>
<td> Name of the ldts column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>src_rsrc::string</td>
<td>Name of the rsrc column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
</tr>
<tr>
<td>ledts_alias::string</td>
<td> Desired alias for the load end date column. Is optional, will use the global variable 'dbtvault_scalefree.ledts_alias' if set here.
</td>
</tr>
</table>