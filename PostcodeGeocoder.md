[Latest version of the script](https://github.com/Greg-Mos/examples_of_my_work/blob/master/geospatial/postcode_geocoder/Postcode_geocoder_v2.R)

```R
# download the latest NSPL dataset and unzip into a local directory
```
![Figure1](https://github.com/Greg-Mos/examples_of_my_work/blob/5411106497984092e33556753a1addf9e138c147/wiki_figures/PostcodeGeocoder/Figure1.png)

```R
# (optional) move the file NSPL_{MON}_{YEAR}_UK.csv to your cwd

# create a new PostcodeGeocoder object
post <- PostcodeGeocoder$new() # if the NSPL CSV is in your cwd or if you want to select file interactively
post <- PostcodeGeocoder$new("pathto/NSPL_{MON}_{YEAR}_UK.csv") # if the NSPL file is elsewhere
post <- PostcodeGeocoder$new(add_nspl_cols = c("oseast1m", "osnrth1m", "ctry")) # specify argument add_nspl_cols if you want to add additional columns from NSPL. 

# geocode address/postcode column | Note: avoid using "pcds", "pcd", or "pcd2" as column names in your data file
results <- post$geocode_pcds("Addresses", "pathto/data_file.csv") # if you data is in a CSV
results <- post$geocode_pcds("postcodes", df) # if your data is in a dataframe/tibble
results <- post$geocode_pcds("postcodes") # if you want to select file interactively

results[,post$nspl_cols] # the columns that are added to the original dataset
```