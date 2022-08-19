This macro creates a view that extends an existing control_snap_v0 table by dynamically changing information. These information include a logic to implement logarithmic snapshots. That means that the further i look into  the past, the more coarsely the snapshots should be granulated. For example i want to keep daily snapshots for the past 30 days, but i am not interested in daily snapshots for the past 10 years, and therefor i only keep weekly snaphots for the past 6 months, monthly snapshots for the past 3 years, and yearly snapshots for ever. This procedure strongly reduces the number of active snapshots, and therefor also the number of rows, and the required computation inside all PITs and Bridges. This logic is optional and would be captured in a boolean column called 'is_active'.

Whenever a logarithmic snapshot logic is used and picked up by PIT tables, a logic is required that deletes records out of PIT tables, that are no longer active. For this a post_hook called "clean_up_pit" is provided in this package, that should be applied for each PIT table.


<u>In addition to that, a few other dynamic columns are generated:</u>

<table border = "1" cellpadding = "5">

<tr>
<th>Column</th>
<th>Explanation</th>
</tr>
<tr>
<td>is_latest::boolean</td>
<td> Captures if a sdts is the latest one inside the snapshot table. There is always only one snapshot inside the view, that has TRUE here.


</td>
</tr>
<tr>
<td>is_current_year::boolean</td>
<td>Captures if a sdts is part of the current calender year.

</td>
</tr>
<tr>
<td>is_last_year::boolean  </td>
<td>Captures if a sdts is part of the last calender year.


</td>
</tr>
<tr>
<td>is_rolling_year::boolean </td>
<td>Captures if a sdts is inside the past year, starting from the current date.

</td>
</tr>
<tr>
<td>is_last_rolling_year::boolean</td>
<td>Captures if a sdts is inside the range that starts two years ago (from the current date) and ranges until one year ago (from the current date).

</td>
</tr>

</table>

<table border = "1" cellpadding = "5">

<tr>
<th>Parameters</th>
<th>Explanation</th>
</tr>
<tr>
<td>control_snap_v0::string</td>
<td>The name of the underlying version 0 control snapshot table. Needs to be
                                            available as a dbt model.

</td>
</tr>
<tr>
<td>log_logic::dictionary</td>
<td>
Defining the desired durations of each granularity. Available granularities are 'daily', 'weekly', 'monthly', and 'yearly'. For each granularity the duration can be defined as an integer, and the time unit for that duration.  The units include (in BigQuery): DAY, WEEK, MONTH, QUARTER, YEAR. Besides defining a duration and a unit for each granularity, there is also the option to set a granularity to 'forever'. E.g. reporting requires daily snapshots for 3 months, and after that the monthly snapshots should be kept forever.
<p>If log_logic is not set, no logic will be applied, and all snapshots will stay active. The other dynamic columns are calculated anyway. </p>

The duration is always counted from the current date. 

    Examples:
        {'daily': {'duration': 3,               This configuration would keep daily
                    'unit': 'MONTH',            snapshots for 3 months, weekly snapshots
                    'forever': 'FALSE'},        for 1 year, monthly snapshots for 5
        'weekly': {'duration': 1,               years and yearly snapshots forever. 
                    'unit': 'YEAR'},            If 'forever' is not defined here, it 
        'monthly': {'duration': 5,              is automatically set to 'FALSE'.
                    'unit': 'YEAR'},            Therefor it could have been left out
        'yearly': {'forever': 'TRUE'} }         in the configurtaion for daily snapshots.

        {'daily': {'duration': 90,              This would keep daily snapshots for 90
                    'unit': 'DAY'},              days, and monthly snapshots forever.
            'monthly': {'forever': 'TRUE'}}
</td>
</tr>

</table>
