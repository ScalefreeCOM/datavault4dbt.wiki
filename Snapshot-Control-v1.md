This macro creates a view that extends an existing control_snap_v0 table by dynamically changing information. These information include a logic to implement logarithmic snapshots. That means that the further I look into the past, the more coarsely the snapshots should be granulated. For example, I want to keep daily snapshots for the past 30 days, but I am not interested in daily snapshots for the past 10 years, and therefore I only keep weekly snaphots for the past 6 months, monthly snapshots for the past 3 years, and yearly snapshots forever. This procedure strongly reduces the number of active snapshots, and therefore also the number of rows, and the required computation inside all PITs and Bridges. This logic is optional and would be captured in a boolean column called 'is_active'.

Whenever a logarithmic snapshot logic is used and picked up by PIT tables, a logic is required that deletes records out of PIT tables, that are no longer active. For this, a post_hook called "clean_up_pit" is provided in this package, that should be applied for each PIT table.


<u>In addition to that, a few other dynamic columns are generated:</u>

<table border = "1" cellpadding = "5">

<tr>
<th>Column</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>is_latest</td>
<td>boolean</td>
<td> Captures if a sdts is the latest one inside the snapshot table. There is always only one snapshot inside the view, that has TRUE here.
</td>
</tr>
<tr>
<td>is_current_year</td>
<td>boolean</td>
<td>Captures if a sdts is part of the current calender year.
</td>
</tr>
<tr>
<td>is_last_year</td>
<td>boolean</td>
<td>Captures if a sdts is part of the last calender year.
</td>
</tr>
<tr>
<td>is_rolling_year</td>
<td>boolean</td>
<td>Captures if a sdts is inside the past year, starting from the current date.
</td>
</tr>
<tr>
<td>is_last_rolling_year</td>
<td>boolean</td>
<td>Captures if a sdts is inside the range that starts two years ago (from the current date) and ranges until one year ago (from the current date).
</td>
</tr>

</table>

<table border = "1" cellpadding = "5">

<tr>
<th>Parameters</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>control_snap_v0</td>
<td>string</td>
<td>The name of the underlying version 0 control snapshot table. Needs to be available as a dbt model.
</td>
</tr>
<tr>
<td>log_logic</td>
<td>dictionary</td>
<td>Defining the desired durations of each granularity. Available granularities are 'daily', 'weekly', 'monthly', 'end_of_month', 'quarterly','yearly' and 'end_of_year'. For each granularity the duration can be defined as an integer, and the time unit for that duration.  The units include (in BigQuery): DAY, WEEK, MONTH, QUARTER, YEAR. Besides defining a duration and a unit for each granularity, there is also the option to set a granularity to 'forever'. E.g. reporting requires daily snapshots for 3 months, and after that the monthly snapshots should be kept forever.
<p>If log_logic is not set, no logic will be applied, and all snapshots will stay active. The other dynamic columns are calculated anyway. </p>

The duration is always counted from the current date.
</td>
</tr>

</table>

<h1>Example 1</h1>

        {{ config(materialized='view') }}

        {%- set yaml_metadata -%}
        control_snap_v0: 'control_snap_v0'
        log_logic: 
            daily:
                duration: 3
                unit: 'MONTH'
            weekly:
                duration: 1
                unit: 'YEAR'
            monthly:
                duration: 5
                unit: 'YEAR'
            yearly:
                forever: true
        {%- endset -%}    

        {%- set metadata_dict = fromyaml(yaml_metadata) -%}

        {%- set control_snap_v0 = metadata_dict['control_snap_v0'] -%}
        {%- set log_logic = metadata_dict['log_logic'] -%}

        {{ datavault4dbt.control_snap_v1(control_snap_v0=control_snap_v0,
                                        log_logic=log_logic) }}

<h2>Description</h2>

* <b>control_snap_v0:</b>
    * <i>control_snap_v0:</i> The name of the underlying version 0 control snapshot table.

* <b>log_logic:</b> For the selectable options of the granularity of the snapshots and the units of maintaining the snapshots, please look at the table above.
    * <b>daily:</b> Daily snapshots are kept 3 months.
    * <b>weekly:</b> Weekly snapshots are kept 1 years.
    * <b>monthly:</b> Monthly snapshots are kept 5 years.
    * <b>yearly:</b> Yearly snapshots are kept forever.
                              
