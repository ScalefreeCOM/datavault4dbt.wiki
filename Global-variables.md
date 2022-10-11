# Global Variables

datavault4dbt is highly customizable by using many global variables. Since they are applied on multiple levels, a high rate of standardization across your data vault 2.0 solution is guaranteed.

---

## Prerequisites

 The default values of those variables are set inside the packages `dbt_project.yml` under `<your_dbt_project>/dbt_packages/datavault4dbt/dbt_project.yml` and should be copied to your own `dbt_project.yml`. Copy all variables defined under the keyword `vars`, and paste them under the keyword `vars`in your file. 

---

## Variables and their usages
All the following variables are __prefixed with *datavault4dbt.*__

### Column aliases

<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Usage</th>
<th>Explanation</th>
</tr>
<tr>
<td>ldts_alias</td>
<td>Stage, DV entities</td>
<td>The name of the load-date column in all DV entities. Is generated in the staging area. </td>
</tr>
<tr>
<td>rsrc_alias</td>
<td>Stage, DV entities</td>
<td>The name of the record-source column in all DV entities. Is generated in the staging area. </td>
</tr>
<tr>
<td>ledts_alias</td>
<td>Version 1 Satellites</td>
<td>The name of the load-end date column in version 1 Satellites and MA-Satellites. </td>
</tr>
<tr>
<td>sdts_alias</td>
<td>Snapshot Table, PITs</td>
<td>The name of the snapshot-date column in the snapshot table (+view) and all PITs. </td>
</tr>
<tr>
<td>snapshot_trigger_ column</td>
<td>Snapshot Table, PITs, Post-Hook</td>
<td>The name of the column that shows the activation state of single snapshots. </td>
</tr>
</table>

### Hash Configuration
<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Usage</th>
<th>Explanation</th>
</tr>
<tr>
<td>hash</td>
<td>Stage</td>
<td>What hash algorithm should be used for generating hash values. MD5, SHA1 or SHA2. </td>
</tr>
<tr>
<td>hash_datatype</td>
<td>Stage</td>
<td>The datatype that hash columns should have. Needs to fit the output of the used hash algorithm. </td>
</tr>
<tr>
<td>hashkey_input_ case_sensititve</td>
<td>Stage</td>
<td>Whether the input business keys for hashkey calculation should be case sensitive or not. </td>
</tr>
<tr>
<td>hashdiff_input_ case_sensititve</td>
<td>Stage</td>
<td>Whether the input descriptive attributes for hashdiff calculation should be case sensitive or not. </td>
</tr>
</table>

### Ghost Record and Zero Key Configuration
<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Usage</th>
<th>Explanation</th>
</tr>
<tr>
<td>beginning_of_ all_times</td>
<td>Stage</td>
<td>What hash algorithm should be used for generating hash values. MD5, SHA1 or SHA2. </td>
</tr>
<tr>
<td>end_of_all_times</td>
<td>Stage</td>
<td>The datatype that hash columns should have. Needs to fit the output of the used hash algorithm. </td>
</tr>
<tr>
<td>timestamp_format</td>
<td>Stage</td>
<td>Whether the input business keys for hashkey calculation should be case sensitive or not. </td>
</tr>
<tr>
<td>hashdiff_input_ case_sensititve</td>
<td>Stage</td>
<td>Whether the input descriptive attributes for hashdiff calculation should be case sensitive or not. </td>
</tr>
</table>