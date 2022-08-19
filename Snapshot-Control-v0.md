This macro creates a snapshot table to control snapshot-based tables like PITs and Bridges. The snapshot table will hold daily snapshots starting at a specific start_date and has a configurable daytime. Usual application would involve creating one snapshot table per Data Vault environment, and therefor creating one dbt model using this macro. The model needs to be scheduled daily, with a execution time that matches your desired snapshot time, since the macro automatically inserts all snapshots until the current day, no matter which time it is, and a snapshot for 08:00:00 should be calculated at that time. So if the snapshot table is configured to have a 'daily_snapshot_time' of '07:00:00', all snapshots in the table will have the timestamp '07:00:00'. Therefore you need to schedule the building of the snapshot table also to '07:00:00'.



<u>In addition to the actual snapshot-datetimestamp (sdts), the macro generates the following columns:</u>


<table border = "1" cellpadding = "5">

<tr>
<th>Column</th>
<th>Explanation</th>
</tr>
<tr>
<td>replacement_sdts::timestamp</td>
<td>Allows users to replace a sdts with another one, without having to update the actual sdts column. By default this column is filled with the regular sdts.
</td>
</tr>
<tr>
<td>caption::string</td>
<td>Allows users to title their snapshots. Examples would be something like: 'Christmas 2022', or 'End-of-year report 2021'. By default this is filled with 'Snapshot {sdts}', holding the respective sdts.
</td>
</tr>
<tr>
<td>is_hourly::boolean</td>
<td>Captures if the time of a sdts is on an exact hours, meaning minutes=0 and seconds=0. All sdts created by this macro are daily and therefor always hourly, but this column enables future inserts of custom, user-defined sdts.
</td>
</tr>
<tr>
<td>is_daily::boolean</td>
<td>Captures if the time of a sdts is on exactly midnight, meaning hours=0, minutes=0 and seconds=0. This depends on your desired daily_snapshot_time, but is not used by the downstream macros, and just generates additional metadata for potential future use.
</td>
</tr>
<tr>
<td>is_weekly::boolean</td>
<td>Captures if the day of the week of a sdts is monday.
</td>
</tr>
<tr>
<td>is_monothly::boolean</td>
<td>Captures if a sdts is the first day of a month.
</td>
</tr>
<tr>
<td>is_yearly::boolean</td>
<td>Captures if a sdts is the first day of a year
</td>
</tr>
<tr>
<td>comment::string</td>
<td>Allows users to write custom comments for each sdts. By default this column is set to NULL.
</td>
</tr>

</table>

<table border = "1" cellpadding = "5">

<tr>
<th>Parameters</th>
<th>Explanation</th>
</tr>
<tr>
<td>start_date::timestamp</td>
<td>Defines the earliest timestamp that should be available inside the snapshot_table. The time part of this timestamp needs to be set to '00:00:00'. The format of this timestamp must equal to the timestamp format defined in the global variable 'dbtvault_scalefree..timestamp_format'.

    Examples:
        '2015-01-01T00-00-00'   This snapshot table would hold daily snapshots beginning at 2015.
        
</td>
</tr>
<tr>
<td>daily_snapshot_time::time</td>
<td>
Defines the time that your daily snapshots should have. Usually this is either something right before daily business starts, or after daily business is over.

    Examples:
        '07:30:00'      The snapshots inside this table would all have the time '07:30:00'.
        '23:00:00'      The snapshots inside this table would all have the time '23:00:00'.
</td>
</tr>

</table>