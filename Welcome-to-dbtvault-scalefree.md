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


# DV-Entities
***
## Hubs
***
## Links

***

### Non-Historised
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
