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
<tr>
<td>stg_alias</td>
<td>Record Tracking Satellite</td>
<td>The name of the column, that holds info about the staging model of each record. </td>
</tr>
<tr>
<td>is_current_col_alias</td>
<td>Version 1 Satellites</td>
<td>The name of the column that indicates the current row per hashkey. </td>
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

### Stage Configuration
<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Usage</th>
<th>Explanation</th>
</tr>
<tr>
<td>copy_rsrc_ldts_ input_columns</td>
<td>Stage</td>
<td>Whether the columns that are used for ldts and rsrc should also be inside the stage, or not. If true, the stage would hold the ldts- & rsrc-alias columns, and the original columns. If false, only the aliased columns are kept. </td>
</tr>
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
<td>beginning_of_all_times</td>
<td>Stage, Satellites, PIT</td>
<td>The timestamp that represents your earliest technical timestamp. </td>
</tr>
<tr>
<td>end_of_all_times</td>
<td>Stage, Version 1 Satellites, PIT</td>
<td>The timestamp that represents your latest technical timestamp. We recommend to not use the maximum possible timestamp of your database. </td>
</tr>
<tr>
<td>timestamp_format</td>
<td>Stage, Version 1 Satellites, PIT</td>
<td>The timestamp format of the two previous variables. </td>
</tr>
<tr>
<td>beginning_of_all_times_date</td>
<td>Stage</td>
<td>The date that represents your earliest technical date. Used for ghost-record creation of columns with the date-datatype </td>
</tr>
<tr>
<td>end_of_all_times_date</td>
<td>Stage</td>
<td>The date that represents your latest technical date. Used for ghost-record creation of columns with the date-datatype </td>
</tr>
<tr>
<td>date_format</td>
<td>Stage</td>
<td>The date format of the two previous variables. </td>
</tr>
<tr>
<td>default_unknown_rsrc</td>
<td>Stage</td>
<td>The default unknown value for the record source column you want to use. </td>
</tr>
<tr>
<td>default_error_rsrc</td>
<td>Stage</td>
<td>The default error value for the record source column you want to use. </td>
</tr>
<tr>
<td>rsrc_default_dtype</td>
<td>Stage</td>
<td>The default datatype that should be used for the two variables above. </td>
</tr>
<tr>
<td>stg_default_dtype</td>
<td>Record Tracking Satellite</td>
<td>The default datatype for the 'stg_alias' column inside a record tracking satellite . </td>
</tr>
<tr>
<td>derived_columns_ default_dtype</td>
<td>Stage</td>
<td>The default datatype for derived columns, if no other datatype can be detected automatically. </td>
</tr>
</table>

### Datatype specific default values
For each datatype there is a default unknown and error value defined. Additionally, an alternative, usually much shorter value is defined. See the applied default values in the table below.
<table border="1" cellpadding = "5">

<tr>
<th>Datatype</th>
<th>Error Value</th>
<th>Error Value alt.</th>
<th>Unknown Value</th>
<th>Unknown Value alt.</th>
</tr>
<tr>
<td>STRING</td>
<td>(error)</td>
<td>e</td>
<td>(unknown)</td>
<td>u</td>
<tr>
<td>Numeric</td>
<td>-2</td>
<td></td>
<td>-1</td>
<td></td>
</table>
Those values are best changed by adding a global variable inside your dbt project, that is called following this pattern: `datavault4dbt.<error|unknown>_value_<(alt)>__<datatype>`. If you want to change the default alternative error value for datatype STRING, you would need to set the global variable `datavault4dbt.error_value_alt__STRING` to your desired value.