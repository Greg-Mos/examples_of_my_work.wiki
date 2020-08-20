Select and download a MODIS surface reflectance dataset from https://earthexplorer.usgs.gov/

![Picture1](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/modis_multispectral_hdf/Picture_1.png)

```python
>>> from mowi.data.modis_multispectral_hdf import ModisMultispectralHdf
>>> import cartopy.crs as ccrs

# read the hdf file
>>> d = ModisMultispectralHdf.from_hdf("MOD09A1.A2020145.h17v03.006.2020154051217.hdf")

# quasi true color image
>>> d.quick_plot_rgb_bands(rgb_bands=['sur_refl_b01', 'sur_refl_b04', 'sur_refl_b03'])
```

![Figure_1](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/modis_multispectral_hdf/Figure_1.png)

```python
# false color image - vegetation and bare ground
>>> d.quick_plot_rgb_bands(rgb_bands=['sur_refl_b07', 'sur_refl_b02', 'sur_refl_b01'])
```

![Figure_2](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/modis_multispectral_hdf/Figure_2.png)

```python
# false color image - vegetation and water
>>> d.quick_plot_rgb_bands(rgb_bands=['sur_refl_b01', 'sur_refl_b02', 'sur_refl_b01'], str_clip=None)
```

![Figure_3](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/modis_multispectral_hdf/Figure_3.png)

```python
# false color image - vegetation, snow, water
>>> d.quick_plot_rgb_bands(rgb_bands=['sur_refl_b03', 'sur_refl_b06', 'sur_refl_b07'])
```

![Figure_4](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/modis_multispectral_hdf/Figure_4.png)

```python
# cartopy plots - not quick, takes a few minutes
>>> d.plot_rgb_bands_with_cartopy(rgb_bands=['sur_refl_b01', 'sur_refl_b04', 'sur_refl_b03'])
>>> d.plot_rgb_bands_with_cartopy(rgb_bands=['sur_refl_b01', 'sur_refl_b04', 'sur_refl_b03'], projection=ccrs.Orthographic(-3, 55), global_axes=True)
```

![Figure_5](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/modis_multispectral_hdf/Figure_5.png)

![Figure_6](https://github.com/Greg-Mos/examples_of_my_work/blob/master/wiki_figures/modis_multispectral_hdf/Figure_6.png)
