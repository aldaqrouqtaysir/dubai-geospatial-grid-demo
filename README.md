# Dubai geospatial grid demo

A companion to the [Dubai PM₂.₅ cross-site forecasting study](https://github.com/aldaqrouqtaysir/dubai-pm25-cross-site-forecasting).

How much location detail does a coarse weather grid provide for four neighborhood sites? With nearest-grid-point sampling on the 0.25° ERA5 grid, **three study sites share one grid point and one site uses its eastern neighbor**. The three sites assigned to the same point receive the same hourly ERA5 temperature series. The [executed notebook](Dubai_Geospatial_Grid_Demo.ipynb) shows the two series and demonstrates how to sample a finer elevation raster using two illustrative points.

The study sites are represented by counts per ERA5 grid point. The two illustrative points are independently chosen locations for demonstrating the coordinate transform and raster sampling. The analysis covers two days of historical reanalysis and describes the inputs available for a local modeling exercise. Evaluating forecasts would require matched air-temperature observations, held-out sites and times, and weather inputs available at forecast issue time.

## Run the notebook

Open the [saved notebook](Dubai_Geospatial_Grid_Demo.ipynb) on GitHub to see the figures and results. To rerun it locally, use an environment with Python 3.11 or newer and run these commands from the repository folder. Open the notebook in JupyterLab and select **Run All**. The data files are included.

```shell
python -m pip install -r requirements.txt
python -m jupyter lab
```

## Data and credits

| File | Contents |
| --- | --- |
| `data/era5_cell_counts.csv` | Counts of the four study sites at each occupied ERA5 grid point, derived from the study's archived OpenAQ metadata. |
| `data/era5_dubai_48h.nc` | Native 2 m air-temperature values for December 2–3, 2025 (Dubai time), extracted from the Google Research ARCO-ERA5 archive and saved to NetCDF. |
| `data/copernicus_glo30_dubai.tif` | A pixel-aligned GLO-30 crop over a fixed Dubai bounding box, with one arc-second spacing and the source values preserved. |

The [ERA5 source](https://doi.org/10.24381/cds.adbb2d47) is distributed through [Google Research ARCO-ERA5](https://github.com/google-research/arco-era5). Contains modified Copernicus Climate Change Service information 2025.

Produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved. [Copernicus GLO-30 dataset and license](https://doi.org/10.5270/ESA-c5d3d65).

[OpenAQ](https://openaq.org/) was the source of station metadata for the underlying study. Provider and license details are documented in the [study's attribution file](https://github.com/aldaqrouqtaysir/dubai-pm25-cross-site-forecasting/blob/main/ATTRIBUTION.md).
