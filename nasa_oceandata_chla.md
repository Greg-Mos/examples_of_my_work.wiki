```python
>>> from datetime import datetime
>>> import cartopy.crs as ccrs

>>> chl = NasaOceandataChla.single_day_from_nasa_oceandata_opendap(date=datetime(2020, 4, 29), mission='VIIRSJ1', lat_min=55, lat_max=59, lon_min=-9, lon_max=-4)

>>> chl.data
<xarray.Dataset>
Dimensions:  (lat: 97, lon: 121, time: 1)
Coordinates:
  * lat      (lat) float32 59.020832 58.979164 58.9375 ... 55.0625 55.020832
  * lon      (lon) float32 -9.020828 -8.979161 ... -4.0624948 -4.0208282
  * time     (time) datetime64[ns] 2020-04-29
Data variables:
    chlor_a  (time, lat, lon) float32 nan nan 1.0637656 ... nan nan nan

>>> chl.plot_time_average_with_cartopy()
```

![Figure1](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/nasa_oceandata_chla/Figure_1.png)

```python
>>> chl2 = NasaOceandataChla.range_of_days_from_nasa_oceandata_opendap(end_date=datetime.today(), n_days=7, mission='MODISA', **NasaOceandataChla.swc_bounds)

>>> chl2.data
<xarray.Dataset>
Dimensions:  (lat: 97, lon: 121, time: 6)
Coordinates:
  * lon      (lon) float32 -9.020828 -8.979161 ... -4.0624948 -4.0208282
  * lat      (lat) float32 59.020832 58.979164 58.9375 ... 55.0625 55.020832
  * time     (time) datetime64[ns] 2020-05-08T12:43:00.038509 ... 2020-05-13T12:43:00.038509
Data variables:
    chlor_a  (time, lat, lon) float32 nan nan nan nan nan ... nan nan nan nan

>>> chl2.plot_time_average_with_cartopy()
```

![Figure_2](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/nasa_oceandata_chla/Figure_2.png)

```python
# Change the projection of the plot - example April chlorophyll dataset
chl_april.plot_time_average_with_cartopy(projection=ccrs.Orthographic(-3, 55), vmax_quantile=0.99)
```

![Figure_3](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/nasa_oceandata_chla/Figure_3.png)

