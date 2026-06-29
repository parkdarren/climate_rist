# Climate Risk Analysis with Python

Python 기반 기상 데이터 분석 포트폴리오입니다. ASOS 관측 자료와 GIS 데이터를 활용해 증발산량, 강수 시계열, 돌발가뭄, Flood Load를 분석했습니다.

## Projects

| Topic | Main Method | Notebook |
| --- | --- | --- |
| Evapotranspiration | Meteorological preprocessing, evapotranspiration calculation | `notebooks/01_evapotranspiration.ipynb` |
| Rainfall Time Series | AR / MA time-series modeling | `notebooks/02_ar_ma_rainfall_model.ipynb` |
| Flash Drought | ASOS daily data, spatial analysis, GIS visualization | `notebooks/03_flash_drought_analysis.ipynb` |
| Flood Load | GEV distribution, exceedance probability, return period | `notebooks/04_flood_load_analysis.ipynb` |

## Tech Stack

- Python
- pandas, numpy
- matplotlib
- scipy
- geopandas, shapely, pyogrio
- Jupyter Notebook / Google Colab

## Repository Structure

```text
notebooks/   Analysis notebooks
data/        Input datasets grouped by topic
gis/         GIS boundary files for spatial analysis
outputs/     Generated result tables
docs/        Notes about data sources and portfolio context
```

## How to Run

1. Install dependencies.

```bash
pip install -r requirements.txt
```

2. Open the notebooks in Jupyter or Colab.
3. If a notebook contains an old Google Drive path, replace it with the matching local folder under `data/`.

## Portfolio Notes

This project demonstrates climate-data preprocessing, statistical modeling, geospatial visualization, and risk-index calculation using real meteorological datasets.
