## v1.1
### New Features
- [**Reference Data**](https://github.com/ScalefreeCOM/datavault4dbt/wiki/Reference-Data): By adding new macros for [Reference Hubs](https://github.com/ScalefreeCOM/datavault4dbt/wiki/Reference-Hubs), [Reference Satellites](https://github.com/ScalefreeCOM/datavault4dbt/wiki/Reference-Sat-v0), and [Reference Tables](https://github.com/ScalefreeCOM/datavault4dbt/wiki/Reference-Table), datavault4dbt finally supports your reference data!
- **Prejoining now supports other dbt Models**: Instead of prejoining only with dbt sources, it now also supports other dbt models!
- **Prejoin over multiple columns**: The JOIN condition of a Prejoin can now be based on multiple attributes!
- **Multi-Source entities can be loaded from different columns of the same source**: Thanks to a changed metadata structure, multi-source entities can now be loaded out of different columns coming from the same source, as many times as you want it! Check [this](https://github.com/ScalefreeCOM/datavault4dbt/wiki/Multi-Source-Models) new wiki page for more details!
- **Optional High-Water-Mark for Single-Source entities**: When an entity is loaded only from one source, a High-Water-Mark is now enabled automatically without any additional config required! Thus, this can be disabled per model via a new parameter "disable_hwm". 
- **Performance Boost for [NH-Links](https://github.com/ScalefreeCOM/datavault4dbt/wiki/Non-Historized-Link)**: Once you trust the staging data of a Non-Historized Link, you can now disable the de-duplication within the NH-Link laoding script to boost its performance!
- **Deduplication in  [NH-Satellites](https://github.com/ScalefreeCOM/datavault4dbt/wiki/Non-Historized-Satellite)**: An optional QUALIFY statement is now added to NH-Satellites to support multi-batch processing. It can be disabled with a new parameter similar to NH-Links!
- **v1 Satellites can exclude the payload**: It is now possible to configure v1 Satellites to not again include the payload of the v0 Satellite! 

### Changes
- The hash method (based on the [global variable](https://github.com/ScalefreeCOM/datavault4dbt/wiki/Global-variables) *hash*) is now based on a new macro, similar to the macros of *beginning_of_all_times* and *end_of_all_times*.

### Disclaimer
- **All Changes and new Features are untested on Exasol! Due to licensing problems we were not able to test the Exasol Adapter macros, but this does not affect the other adapters!**

### Contributors
- [bschlottfeldt](https://github.com/bschlottfeldt)
- [tkirschke](https://github.com/tkirschke)