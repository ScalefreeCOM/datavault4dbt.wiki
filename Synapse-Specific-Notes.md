# Handling NVARCHAR MAX Columns in Synapse
When working with Synapse, it's important to address how the system manages NVARCHAR MAX columns, as this aspect significantly impacts the utilization of column store indexes. Unlike some other platforms, Synapse cannot use NVARCHAR MAX columns directly as an index within column store indexes. This limitation arises due to the way Synapse handles large object (LOB) data, which includes NVARCHAR MAX types.

### Key Considerations:
* **Source System Data Types:** Often, source systems define columns as NVARCHAR(MAX). While this allows for flexibility in storing varying lengths of character data, it poses challenges for indexing and performance optimization in Synapse.
* **Column Store Index Compatibility:** To leverage the full capabilities of Synapse's column store indexes, it's crucial to avoid using NVARCHAR MAX columns directly. These columns are not supported for indexing due to their potential size and storage requirements.

### Recommended Workarounds:
* **Use Alternative Data Types:** Where possible, consider using specific NVARCHAR lengths instead of NVARCHAR(MAX). Defining a maximum length that suits your data requirements can ensure compatibility with column store indexes while maintaining efficient data storage and access.
* **Convert Columns in Staging:** For cases where NVARCHAR(MAX) columns are unavoidable, perform a conversion in a staging area. This involves creating [derived columns](https://github.com/ScalefreeCOM/datavault4dbt/wiki/Derived-Columns) with a defined NVARCHAR length that is suitable for your data but within the limits that Synapse supports for indexing. 

