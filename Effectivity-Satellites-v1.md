This macro calculates the effective_from and effective_to timestamps of relationships based on an effectivity satelliteversion 0. This model is best materialized as a view, because otherwise it would require updates. For each version 0 effectivity satellite for a link, one version 1 effectivity satellite should be created. 

Features:
* Calculates virtualized effectivity ranges based on a version 0 eff_sat_link
* Enforces insert-only-approach by view materialization
* Allows aliasing the effectivity range columns

<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Explanation</th>
</tr>
<tr>
<td>eff_sat_link_v0::string</td>
<td>The name of the underlying version 0 effectivity satellite model.
                                                
    Examples:
        'account_contact_sfdc_0_es'     The underlying v0 effectivity satellite for the
                                        link between account and contact is referenced.
</td>
</tr>
<tr>
<td>link_hashkey::string</td>
<td>Name of the hashkey column inside the v0 effectivity satellite. Must be the same as in the v0 effectivity satellite.</td>
</tr>
<tr>
<td>driving_key::string | list of strings</td>
<td>Name(s) of the driving key column(s) inside the v0 effectivity satellite. </td>
</tr>
<tr>
<td>secondary_fks::string | list of strings</td>
<td>Name(s) of the secondary foreign key(s) inside the v0 effectivity satellite.</td>
</tr>
<tr>
<td>src_ldts::string</td>
<td>Name of the ldts column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model.</td>
</tr>
<tr>
<td>src_rsrc::string</td>
<td>Name of the rsrc column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.</td>
</tr>
<tr>
<td>eff_from_alias::string</td>
<td>Desired alias of the effective_from column. Is optional, will use the global variable 'dbtvault_scalfree.eff_from_alias' if not set here.</td>
</tr>
<tr>
<td>eff_to_alias::string</td>
<td>Desired alias of the effective_to column. Is optional, will use the global variable 'dbtvault_scalfree.eff_to_alias' if not set here.
</td>
</tr>
</table>
