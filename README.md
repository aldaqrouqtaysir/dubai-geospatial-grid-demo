# Dubai Geospatial Grid Demo

[**Open the executed notebook**](Dubai_Geospatial_Grid_Demo.ipynb) · [Original PM₂.₅ study](https://github.com/aldaqrouqtaysir/dubai-pm25-cross-site-forecasting) · [Run locally](#run-the-notebook)

How much location detail can a coarse weather grid provide? On the **0.25° ERA5 grid**, three Dubai study sites share one grid point and the fourth uses its eastern neighbor. The three sites in the same cell receive the same hourly temperature series. The notebook plots both 48-hour series from NetCDF. It then uses xarray for nearest-grid selection and transforms two illustrative points from WGS 84 to the raster CRS before sampling **30 m Copernicus GLO-30** elevation with Rasterio.

The study sites are represented by counts per ERA5 grid point. The two illustrative sampling points are independent of the study sites. The elevation raster adds local terrain detail to the example, while ERA5 temperature retains its native grid resolution. Evaluating forecasts would require matched air-temperature observations, held-out sites and times, and weather inputs available at forecast issue time.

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
