Yikes!  There are so many products and datasets, how does one keep track of things so that automated data harvesting can be realized? So many questions; these can be lumped into three groups: PRODUCTS, DATASETS and VARIABLES.  We use LUTs (look up tables) to keep track of these.  Some of the LUTS commingle elements from two or more groups.

# PRODUCTS 

What products are available and what datasets does each product contain?

This info comes from the [Marine Store Product Catalog](https://help.marine.copernicus.eu/en/articles/7970154-copernicus-marine-toolbox-cli-explore-the-catalogue-and-metadata) that we download as JSON and flatten to a CSV table.  We also manually amend this table to include `depth` (a keyword such as "bot", "sur", or "mld" or possible a depth value), `fetch` (a keyword as "yes" or "no"), `mindepth` and `maxdepth` (values used for subsetting for customized depths).   

```
> glimpse(lut)
$ product_id    <chr> "GLOBAL_MULTIYEAR_PHY_001_030", "GLOBAL_MULTIYEAR_PHY_001_03…
$ title         <chr> "Global Ocean Physics Reanalysis", "Global Ocean Physics Rea…
$ dataset_id    <chr> "cmems_mod_glo_phy_my_0.083deg-climatology_P1M-m", "cmems_mo…
$ dataset_name  <chr> "Monthly climatology fields for product GLOBAL_REANALYSIS_PH…
$ short_name    <chr> "bottomT", "mlotst", "siconc", "sithick", "so", "thetao", "u…
$ standard_name <chr> "sea_water_potential_temperature_at_sea_floor", "ocean_mixed…
$ units         <chr> "degrees_C", "m", "1", "m", "1E-03", "degrees_C", "m s-1", "…
$ depth         <chr> "bot", "mld", "sur", "sur", "sur", "sur", "sur", "sur", "sur…
$ fetch         <chr> "no", "no", "no", "no", "no", "no", "no", "no", "no", "no", …
$ mindepth      <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …
$ maxdepth      <dbl> 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, …
```

Use `copernicus::product_lut("GLOBAL_MULTIYEAR_PHY_001_030")` (using your own product_id) to retrieve the lut.  See `copernicus::create_lut(product_id)` for help creating the product lut. 

# DATASETS 

+ What variables does each dataset contain?

See [the section above](#PRODUCTS)

+ Over what time range (interval?) are datasets provided?

  A given product is said to cover a certain range in time, but a given dataset within that product family may or may not cover the full time range.  At this time, one must manually create a LUT such at this...

```
$ product_id <chr> "GLOBAL_ANALYSISFORECAST_BGC_001_028", "GLOBAL_ANALYSISFORECAST…
$ dataset_id <chr> "cmems_mod_glo_bgc-bio_anfc_0.25deg_P1D-m", "cmems_mod_glo_bgc-…
$ start_date <date> 2022-01-01, 2021-10-01, 2022-01-01, 2021-10-01, 2022-01-01, 20…
$ end_date   <date> NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA…
```
  
  As I understand the proposed work at Copernicus/CMEMS work is underway to provide a catalog that defines the time coverage for each dataset.  Until that happens we are stuck with manually crafting the above. Literally, we start with a two column table (product_id and dataset_id) and then visit the [product file browser](https://data.marine.copernicus.eu/product/GLOBAL_ANALYSISFORECAST_PHY_001_024/files?subdataset=cmems_mod_glo_phy_anfc_0.083deg_P1D-m_202406) and manually record the first and last date. Where the `end_date` is NA it means the product is likely a forecast and changes daily.

Use `copernicus::product_lut("dataset_metadata")` to retrieve this manually curated look up table.
 
# VARIABLES 

+ What depth(s) are the variables recorded?
  
  Hmmm.  You have to spend time with each dataset.  At this point we are only interested in surface, bottom and mixed-layer depths so we haven't tackled it.

+ What metadata are associated with each variable.

  See [PRODUCTS](#PRODUCTS) section above.  It has the short_name, standard_name and units for each.