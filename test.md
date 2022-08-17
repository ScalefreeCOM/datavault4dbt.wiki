The following documentation sheds some light on the dbt-macros that have been developed to make your DataVault-Experience more comfortable!


Lorem ipsum dolor sit amet, consectetur adipiscing elit. Proin dictum scelerisque leo nec varius. Curabitur nulla ante, tempus in egestas sed, eleifend in odio. Duis id nibh at felis imperdiet ultricies ac ut nunc. Maecenas in mi vitae eros venenatis bibendum. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Mauris et tincidunt magna. Donec posuere erat vitae purus convallis, in porttitor ex finibus. Proin id libero at turpis porttitor tempus nec eu libero. Quisque vel aliquet sem, condimentum mattis nunc. Ut vitae purus posuere, condimentum mi luctus, posuere mauris.

<img src="https://user-images.githubusercontent.com/108857158/185056464-508d0dd2-c0d7-46b7-8859-f9d0e679fb22.svg" width=50% align=right>

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Proin dictum scelerisque leo nec varius. Curabitur nulla ante, tempus in egestas sed, eleifend in odio. Duis id nibh at felis imperdiet ultricies ac ut nunc. Maecenas in mi vitae eros venenatis bibendum. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Mauris et tincidunt magna. Donec posuere erat vitae purus convallis, in porttitor ex finibus. Proin id libero at turpis porttitor tempus nec eu libero. Quisque vel aliquet sem, condimentum mattis nunc. Ut vitae purus posuere, condimentum mi luctus, posuere mauris.

Donec sed porttitor nibh. Donec rutrum felis sit amet orci sodales faucibus et nec mauris. Etiam ut eros pellentesque, auctor ante id, mattis turpis. Sed dignissim interdum sem at sodales. Morbi a justo leo. Vivamus scelerisque ac elit sed sodales. Pellentesque venenatis aliquet nunc, in cursus elit. Sed sit amet tempor eros. Mauris scelerisque, diam vel egestas aliquam, turpis lorem ultrices massa, id dictum orci magna in neque.

Duis viverra ligula nunc, id finibus diam lacinia nec. Curabitur nec sem non sapien rutrum commodo a et libero. Nulla luctus mi et facilisis tincidunt. Aliquam justo dolor, vestibulum vitae pretium a, pellentesque sit amet sem. Mauris posuere sagittis est, placerat feugiat risus euismod condimentum. Pellentesque imperdiet, metus quis viverra semper, massa massa ultrices augue, eget finibus quam felis in metus. Cras ut laoreet nunc, quis finibus lacus. Integer lobortis mattis porta. Pellentesque semper nibh vel sapien pellentesque rhoncus. Donec elementum lectus sit amet varius lobortis. Donec a imperdiet diam.

***
# Staging
***
[This macro](https://github.com/ScalefreeCOM/dbt-public-release/blob/pre-release/macros/staging/stage.sql) creates the staging layer for the Data Vault model. This layer is mainly for hashing, and additionally gives the option to create derived columns, conduct prejoins and add NULL values for missing columns. Always create one stage per source table that you want to add to the Data Vault model. The staging layer is not to harmonize data. That will be done in the later layers.

    {%- macro stage(ldts, rsrc, source_model, include_source_columns=true, hashed_columns=none, derived_columns=none, sequence=none, prejoined_columns=none, missing_columns=none) -%}
    
    {{ return(adapter.dispatch('stage', 'dbtvault_scalefree')(include_source_columns=include_source_columns,
                                        ldts=ldts,
                                        rsrc=rsrc, 
                                        source_model=source_model, 
                                        hashed_columns=hashed_columns, 
                                        derived_columns=derived_columns,
                                        sequence=sequence,
                                        prejoined_columns=prejoined_columns,
                                        missing_columns=missing_columns)) }}

    {%- endmacro -%}

<table style="border="1" cellpadding="5px">
<tr>
<th>Parameter</td>
<th>Explanation</th>
</tr>
<tr>
<td>ldts::string</td>
<td>Name of the column inside the source data, that holds information about the Load Date Timestamp. Can also be a SQL expression.

    Examples: 
        'edwLoadDate'                                           Uses the column called 'edwLoadDate' as it is from the source model.
        'PARSE_TIMESTAMP('%Y-%m-%dT%H-%M-%S', edwLoadDate)'     Applies the SQL function 'PARSE_TIMESTAMP' on the input column 'edwLoadDate'.
</td>
</tr>
<tr>
<td>rsrc::string</td>
<td>Name of the column inside the source data, that holds information about the Record Source. Can also be a SQL expression or a static string. A static string must begin with a '!'.

    Examples:
        'edwRecordSource'                                       Uses the column called 'edwRecordSource' as it is from the source model.
        '!SAP.Accounts'                                         Uses the static string 'SAP.Customers' as rsrc.
        'CONCAT(source_system, '||', source_object)'            Applies the SQL function 'CONCAT' to concatenate two source columns.
</td>
</tr>
<tr>
<td>source_model::string | dictionary</td>
<td>Can be just a string holding the name of the refered dbt model to use as a source. But if the 'source' functionality inside the .yml file is used, it must be a dictionary with 'source_name': 'source_table'.

    Examples:
        'source_account'                                        The source model that you want to use for the stage is available as another dbt model with the name 'source_contract'.
         {'source_data': 'account'}                             The source model that you want to use for the stage is available as a source defined inside the .yml file with the name 'source_date', and you select the table 'contract' out of that source.
</td>
</tr>
<tr>
<td>include_source_columns::boolean</td>
<td> Defines if all columns from the refered source table should be included in the result table, or if only the added columns should be part of the result table. By default the source columns should be included.</td>
</tr>
<tr>
<td>hashed_columns::dictionary</td>
<td> Defines the names and input for all hashkeys and hashdiffs to create. The key of each hash column is the name of the hash column. The value for Hashkeys is a list of input Business Keys, for Hashdiffs another dictionary with the pairs 'is_hashdiff:true' and 'columns: <list of columns>'.

    Examples:
        {'hk_account_h': ['account_number', 'account_key'],                         A hashkey called 'hk_account_h' is defined, that is calculated out of the two business keys 'account_number' and 'account_key'.
        'hd_account_s': {'is_hashdiff': true,                                       A hashdiff called 'hd_account_s' is calculated out of the descriptive attributes 'name', 'address', 'phone', and 'email'. More hashkeys and hashdiffs would be added as other keys of the dictionary.
                         'columns': ['name', 'address', 'phone', 'email']}}         
</td>
</tr>
<tr>
<td>derived_columns::dictionary</td>
<td>Defines values and datatypes for derived ('added' or 'calculated') columns. The values of this dictionary are the desired column names, the value is another dictionary with the keys 'value' (holding a column name, a SQL expression, or a static string beginning with '!') and 'datatype' (holding a valid SQL datatype for the target database).

    Examples:
        {'conversion_duration': {'value': 'TIMESTAMP_DIFF(conversion_date, created_date, DAY)',     Creates three derived columns. The column 'conversion_duration' calculates the amount of days between two columns available inside the source data.
                                 'datatype': 'INT64'},                                               
         'country_isocode':     {'value': '!GER',                                                   The column 'country_isocode' inserts the static string 'EUR' for all rows. 
                                 'datatype': 'STRING'},                                            
         'account_name':        {'value': 'name',                                                   The column 'account_name' duplicates an already existing column and gives it another name. More derived columns can be added as other keys of the dictionary.
                                 'datatype': 'String'}}                                             
</td>
</tr>
<tr>
<td>sequence::string</td>
<td>Name of the column inside the source data, that holds a sequence number that was generated during the data source extraction process. 
    Optional and not required.

    Example: 
        'edwSequence'       Uses the column 'edwSequence' that is available inside the source data.
</td>
</tr>
<tr>
<td>prejoined_columns::dictionary</td>
<td>Defines information about information that needs to be prejoined. Most commonly used to create links, when the source data does not  hold the Business Key, but the technical key of the refered object. The values of the dict are the aliases you want to give the prejoined columns. Typically, but not always, this should be the same as the name of the prejoined column inside the prejoined entity. For each prejoined column a few things need to be defined inside another dictionary now. 'src_name' holding the name of the source of the prejoined entity, as defined in the .yml file. 'src_table' holds the name of the prejoined table, as defined inside the .yml file. 'bk' Holds the name of the business key column inside the prejoined table. 'this_column_name' holds the name of the column inside the original source data, that refers to the prejoined table. 'ref_column_name' holds the name of the column, that is refered by 'this_column_name' inside the prejoined table.

    Example:
        {'contractnumber':    {'src_name': 'source_data',                  Prejoins with two other entities to extract one Business Key each. Creates a
                               'src_table': 'contract',                    column called 'contractnumber' that holds values of the column with the same
                               'bk': 'contractnumber',                     name (specified in 'bk') from the source table 'contract' in the source 'source_data'
                               'this_column_name': 'ContractId',           by joining on 'this.ContractId = contract.Id'. In this case the prejoined
                               'ref_column_name': 'Id'},                   column alias equals the name of the original business key column, which should be 
        'master_account_key': {'src_name': 'source_data',                  the case for most prejoins. But sometimes the same object is prejoined multiple times
                               'src_table': 'account',                     or a self-prejoin happens, and then you would have to rename the final columns to not
                               'bk': 'account_key',                        have duplicate column names. The column 'master_account_key' holds values of the column
                               'this_column_name': 'master_account_id',   'account_key' inside the source table 'account'. If this prejoin is done inside account,
                               'ref_column_name': 'Id'}}                   we would now have a self-prejoin ON 'account.master_account_id = account.Id'. Because                                                                   
                                                                           the table 'account' already has a column 'account_key', we rename the prejoined column                                            
                                                                           to 'master_account_key'. More prejoined columns can be added as other keys of the dictionary.


</td>
</tr>
<tr>
<td>missing_columns::dictionary</td>
<td>If the schema of the source changes over time and columns are disappearing, this parameter gives you the option to create additional columns holding NULL values, that replace columns that were previously there. By this procedure, hashdiff calculations and satellite payloads wont break. The dictionary holds the names of those columns as keys, and the SQL datatypes of these columns as values. 

    Example:
        {'legacy_account_uuid': 'INT64',        Two additional columns are added to the source table holding NULL values. The column 'legacy_account_uuid' will
         'shipping_address'   : 'STRING'}       have the datatype 'INT64' and the column 'shipping_address' will have the datatype 'STRING'.
</td>
</tr>
</table>

# DV-Entities
***
## Hubs
This macro creates a Hub entity based on one or more stage models. The macro requires an input source model similar to the output of the dbtvault-scalefree stage macro. So by default the stage models would be used as source models for hubs.

Features:
* Loadable by multiple sources
* Supports multiple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows source mappings for deviations between source column names and hub column names


        {%- macro hub(hashkey, business_keys, source_models, src_ldts=none, src_rsrc=none) -%}
    
        {%- set src_ldts = dbtvault_scalefree.replace_standard(src_ldts, 'dbtvault_scalefree.ldts_alias', 'ldts') -%}
        {%- set src_rsrc = dbtvault_scalefree.replace_standard(src_rsrc, 'dbtvault_scalefree.rsrc_alias', 'rsrc') -%}

        {{ return(adapter.dispatch('hub', 'dbtvault_scalefree')(hashkey=hashkey,
                                                            business_keys=business_keys,
                                                            src_ldts=src_ldts,
                                                            src_rsrc=src_rsrc,
                                                            source_models=source_models)) }}

        {%- endmacro -%} 

<table border = "1" cellpadding = "5">
<tr>
<th>Parameter</td>
<th>Explanation</td>
</tr>
<tr>
<td>hashkey::string</td>
<td>Name of the hashkey column inside the stage, that should be used as PK of the Hub.

    Examples:
        'hk_account_h'      This hashkey column was created before inside the corresponding staging area, using the stage macro.
</td>
</tr>
<tr>
<td>business_keys::string|list of strings</td>
<td>Name(s) of the business key columns that should be loaded into the hub and are the input of the hashkey column. Needs to be available inside the stage model. If the names differ between multiple sources, you should define here how the business keys should be called inside the final hub model. The actual input column names need to be defined inside the 'source_model' parameter then. 

     Examples: 
        'account_key'                       This hub only has one business key and therefor only one is defined here.

        ['account_key', 'account_number']   This hub has two business keys which are both defined here.</td>
</tr>
<tr>
<td>source_models::dictionary</td>
<td> Dictionary with information about the source models. The keys of the dict are the names of the source models, and the value of each source model is another dictionary. This inner dictionary requires to have the keys 'rsrc_static', and optionally the keys 'hk_column' and 'bk_columns'.

    Examples: 
        {'stage_account': {'bk_columns': ['account_number', 'account_key'],     This would create a hub loaded from only one source, which is not uncommon.
                           'rsrc_static': '*/SAP/Accounts/*'}}                  It uses the model 'stage_account', and defines the same columns as 'bk_columns'
                                                                                that were used to calculate the hashkey for the hub 'hk_account_h'.

        {'stage_account': {'rsrc_static': '*/SAP/Accounts/*'},                  This would create a hub loaded from two sources, which also is not uncommon.
                           'stage_partner': {'bk_columns': 'partner_key',       It uses the stage model 'stage_account' and since the parameter 'bk_columns'
                           'rsrc_static': '*/SALESFORCE/Partners/*',            is not set, it will use the value defined in the upper level parameter 'business_keys'.
                           'hk_column': 'hk_partner_h'}}                        Additionally the model 'stage_partner' is used, with the assumption that both sources
                                                                                share the same definition of an account, just under different names. Therefor
                                                                                a different business key column is defined as 'bk_columns', but the number of
                                                                                business key columns must be the same over all sources, which is the case here. 
                                                                                The hashkey column inside this stage is called 'hk_partner_h' and is therefor defined
                                                                                under 'hk_column'. If it would not be defined, the macro would always search for
                                                                                a column called similar to the 'hashkey' parameter defined one level above.

                                                                                The 'rsrc_static' attribute defines a STRING that will be always the same over all
                                                                                loads of one source. Something like this needs to be identified for each source system,
                                                                                and strongly depends on the actual content of the rsrc column inside the stage.
                                                                                Sometimes the rsrc column includes the ldts of each load and could look something
                                                                                like this: 'SALESFORCE/Partners/2022-01-01T07:00:00'. Obviously the timestamp part
                                                                                inside that rsrc would change from load to load, and we now need to identify parts of
                                                                                it that will be static over all loads. Here it would be 'SALESFORCE/Partners'. This static
                                                                                part is now enriched by wildcard expressions (in BigQuery that would be '*') to catch
                                                                                the variable part of the rsrc values.
                                                                                If my rsrc would be the same over all loads, then it might look something like
                                                                                this: 'SAP/Accounts/'. Here everything would be static over all loads and
                                                                                therefor I would set rsrc_static to 'SAP/Accounts/' without any wildcards in place.</td>
</tr>
<tr>
<td>src_ldts::string</td>
<td> Name of the ldts column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.ldts_alias'. Needs to use the same column name as defined as alias inside the staging model</td>
</tr>
<tr>
<td>src_rsrc::string</td>
<td>Name of the rsrc column inside the source models. Is optional, will use the global variable 'dbtvault_scalefree.rsrc_alias'. Needs to use the same column name as defined as alias inside the staging model.
</td>
    </tr>
</table>

***
## Links

This macro creates a link entity, connecting two or more entities, or an entity with itself. It can be loaded by one or more source staging tables, if multiple sources share the same buisness definitions. Typically a link would only be loaded by multiple sources, if those multiple sources also share the business defintions of the hubs, and therefor load the connected hubs together aswell. If multiple sources are used, it is requried that they all have the same number of foreign keys inside, otherwise they would not share the same business definition of that link.

Features:
* Loadable by multiple sources
* Supports multiple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows source mappings for deviations between source column names and hub column names

<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Explanation</th>
</tr>
<tr>
<td>link_hashkey::string</td>
<td>Name of the link hashkey column inside the stage. Should got calculated out of all business keys inside the link. 

    Examples: 
        'hk_account_contact_l'      This hashkey column belongs to the link between account and contact, and
                                    was created at the staging layer by the stage macro.
</td>
</tr>
<tr>
<td>foreign_hashkeys::list of strings</td>
<td>List of all hashkey columns inside the link, that refer to other hub entities. All hashkey columns must be available inside the stage area.

    Examples:
        ['hk_account_h', 'hk_contact_h']    The link between account and contact needs to containt both the
                                            hashkey of account and contact to enable joins the the corresponding
                                            hub entities. </td>
</tr>
<tr>
<td>source_models::dictionary</td>
<td>Dictionary with information about the source models. The keys of the dict are the names of the source models, and the value of each source model is another dictionary. This inner dictionary requires to have the keys 'rsrc_static', and optionally the keys 'hk_column'and 'fk_columns'.

    Examples: 
        {'stage_account': {'fk_columns': ['hk_account_h', 'hk_contact_h'],      This would create a link loaded from only one source, which is not uncommon.
                           'rsrc_static': '*/SAP/Accounts/*'}}                  It uses the model 'stage_account', and defines the same columns as 'fk_columns'
                                                                                that were defined in the attribute 'foreign_hashkeys'. Therefor it could have 
                                                                                been left out here.

        {'stage_account': {'rsrc_static': '*/SAP/Accounts/*'},                  This would create a link loaded from two sources, which also is not uncommon.
         'stage_partner': {'fk_columns': ['hk_partner_h', 'hk_customer_h'],     The source model 'stage_account' has no 'fk_columns' and 'link_hk' defined, 
                           'rsrc_static': '*/SALESFORCE/Partners/*',            therefor it uses the values set in the upper-level variables 'link_hashkey'
                           'link_hk': 'hk_partner_customer_l'}}                 and 'foreign_hashkeys'. Aditionally the model 'stage_partner' is used, with 
                                                                                the assumption that both sources share the same definition of an account, just 
                                                                                under different names. Therefor a different link hashkey column is defined as 
                                                                                'link_hk', but the number of foreign key columns defined in 'fk_columns' must be 
                                                                                the same over all sources, which is the case here. 

                                                                                The 'rsrc_static' attribute defines a STRING that will be always the same over all
                                                                                loads of one source. Something like this needs to be identified for each source system,
                                                                                and strongly depends on the actual content of the rsrc column inside the stage.
                                                                                Sometimes the rsrc column includes the ldts of each load and could look something
                                                                                like this: 'SALESFORCE/Partners/2022-01-01T07:00:00'. Obviously the timestamp part
                                                                                inside that rsrc would change from load to load, and we now need to identify parts of
                                                                                it that will be static over all loads. Here it would be 'SALESFORCE/Partners'. This static
                                                                                part is now enriched by wildcard expressions (in BigQuery that would be '*') to catch
                                                                                the variable part of the rsrc values.
                                                                                If my rsrc would be the same over all loads, then it might look something like
                                                                                this: 'SAP/Accounts/'. Here everything would be static over all loads and
                                                                                therefor I would set rsrc_static to 'SAP/Accounts/' without any wildcards in place.</td>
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
</table>


***

### Non-Historised

This macro creates a non-historized (former transactional) link entity, connecting two or more entities, or an entity with itself. It can be loaded by one or
more source staging tables, if multiple sources share the same buisness definitions. If multiple sources are used, it is requried that they all have the same 
number of foreign keys inside, otherwise they would not share the same business definition of that non-historized link.

In the background a non-historized link uses exactly the same loading logic as a regular link, but adds the descriptive attributes as additional payload.

Features:
* Loadable by multiple sources
* Supports multiple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows source mappings for deviations between source column names and nh-link column names

<table border = "1" cellpadding = "5">
<tr>
<th>Parameters</th>
<th>Explanation</th>
</tr>
<tr>
<td>link_hashkey::string</td>
<td>Name of th non-historized link hashkey column inside the stage. Should got calculated out of all business keys inside the link. 

    Examples: 
        'hk_transaction_account_nl'      This hashkey column belongs to the non-historized link between transaction and account, and
                                         was created at the staging layer by the stage macro.
</tr>
<tr>
<td>foreign_hashkeys::list of strings</td>
<td>List of all hashkey columns inside the non-historized link, that refer to other hub entities. All hashkey columns must be available inside the stage area.

    Examples:
        ['hk_transaction_h', 'hk_account_h']    The non-historized link between transaction and account needs to containt both the
                                                hashkey of transaction and account to enable joins to the corresponding hub entities. 
</td>
</tr>
<tr>
<td>payload::list of strings </td>
<td>A list of all the descriptive attributes that should be the payload of this non-historized link. If the names differ between source models, this list will define how the columns are named inside the result non historized link. The mapping which columns to use from which source model then need to be defined inside the parameter 'payload' inside the variable 'source_models'.

    Examples:
        ['currency_isocode', 'amount', 'purpose', 'transaction_date']           The non-historized link will be enriched by the descriptive attributes 'currency_isocode',
                                                                                'amount', 'purpose' and 'transaction_date'.                                              
</td>
</tr>
<tr>
<td>source_models::dictionary</td>
<td>Dictionary with information about the source models. The keys of the dict are the names of the source models, and the value of each source model is another dictionary. This inner dictionary requires to have the keys 'rsrc_static', and optionally the keys 'hk_column', 'fk_columns' and 'payload'.

    Examples: 
        {'stage_account': {'fk_columns': ['hk_account_h', 'hk_contact_h'],      This would create a link loaded from only one source, which is not uncommon.
                           'rsrc_static': '*/SAP/Accounts/*'}}                  It uses the model 'stage_account', and defines the same columns as 'fk_columns'
                                                                                that were defined in the attribute 'foreign_hashkeys'. Therefor it could have 
                                                                                been left out here.

        {'stage_account': {'rsrc_static': '*/SAP/Accounts/*'},                  This would create a link loaded from two sources, which also is not uncommon.
         'stage_partner': {'fk_columns': ['hk_partner_h', 'hk_customer_h'],     The source model 'stage_account' has no 'fk_columns' and 'link_hk' defined, 
                           'rsrc_static': '*/SALESFORCE/Partners/*',            therefor it uses the values set in the upper-level variables 'link_hashkey'
                           'link_hk': 'hk_partner_customer_l',                  and 'foreign_hashkeys'. Aditionally the model 'stage_partner' is used, with 
                           'payload': ['currency_code', 'amount',               the assumption that both sources share the same definition of an account, just 
                                       'intended_use', 'date']}}                under different names. Therefor a different link hashkey column is defined as 
                                                                                'link_hk', but the number of foreign key columns defined in 'fk_columns' must be 
                                                                                the same over all sources, which is the case here. 'payload' is also set to names
                                                                                that differ from the payload defined in the upper level. Important here is that the
                                                                                number of columns inside each source models payload definition needs to equal the
                                                                                number of columns defined in the upper level payload definition. 

                                                                                The 'rsrc_static' attribute defines a STRING that will be always the same over all
                                                                                loads of one source. Something like this needs to be identified for each source system,
                                                                                and strongly depends on the actual content of the rsrc column inside the stage.
                                                                                Sometimes the rsrc column includes the ldts of each load and could look something
                                                                                like this: 'SALESFORCE/Partners/2022-01-01T07:00:00'. Obviously the timestamp part
                                                                                inside that rsrc would change from load to load, and we now need to identify parts of
                                                                                it that will be static over all loads. Here it would be 'SALESFORCE/Partners'. This static
                                                                                part is now enriched by wildcard expressions (in BigQuery that would be '*') to catch
                                                                                the variable part of the rsrc values.
                                                                                If my rsrc would be the same over all loads, then it might look something like
                                                                                this: 'SAP/Accounts/'. Here everything would be static over all loads and
                                                                                therefor I would set rsrc_static to 'SAP/Accounts/' without any wildcards in place.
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
</table>

## Satellites

***

### Effectivity
### Multi-active
### Record-tracking
### Non-Historised
## BusinessVault

***

### PIT
### Snapshot
