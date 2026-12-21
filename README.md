# SoyWeedTemp

## A Multi-Temporal UAV Dataset Linking Species-Level Weed Annotations and Vegetation Indices Across Soybean Growth Stages

[![License: CC0 1.0](https://img.shields.io/badge/License-CC0_1.0-green.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
![UAV](https://img.shields.io/badge/Imagery-RGB%20%2B%20Multispectral-blue)
![Annotations](https://img.shields.io/badge/Annotations-COCO-orange)
![Weed categories](https://img.shields.io/badge/Weed%20categories-13-brightgreen)

## 1. Overview

**SoyWeedTemp** is a multi-temporal UAV dataset developed for weed detection and soybean monitoring under field conditions. It combines high-resolution RGB imagery for individual-plant annotation with RGB and multispectral imagery for field-scale mapping and vegetation index analysis.

Data were acquired over a 10-ha soybean field in Dourados, Mato Grosso do Sul, Brazil, during the 2025/2026 growing season. The dataset supports computer vision, remote sensing, temporal generalization studies, and precision agriculture research.

| Dataset characteristic | Description |
|---|---|
| Experimental area | 10 ha |
| Geospatial surveys | 14 acquisition dates (3–96 days after sowing, DAS) |
| Low-altitude RGB collection | 14 acquisition dates (3–100 DAS) |
| Annotated subset | 7 acquisition dates (3–40 DAS) |
| Nominal flight altitudes | 5 m and 50 m |
| Annotated images | 536 |
| Bounding boxes | 10,527 |
| Weed categories | 13 |
| RGB orthomosaics | 14 |
| Multispectral reflectance maps | 14 |
| Vegetation indices | 11 |
| Vegetation index rasters | 154 |
| Annotation format | COCO JSON (bounding boxes) |
| Geospatial reference system | SIRGAS 2000 / UTM zone 21S (EPSG:31981) |
| License | CC0 1.0 Universal |

## 2. Study Area

The experimental site is located at Sítio Lobo, Dourados, Mato Grosso do Sul, Brazil. Soybean was sown on 20 October 2025.

<p align="center">
  <img src="figures/fig1.webp" width="100%" alt="Location of the soybean experimental field">
</p>
<p align="center"><em>Figure 1. Geographic location and aerial view of the 10-ha experimental field.</em></p>

## 3. Data Acquisition and Processing

Two complementary UAV acquisition protocols were adopted:

- **5 m:** high-resolution RGB imagery for individual-plant identification and manual weed annotation in CVAT, exported in COCO format.
- **50 m:** RGB and five-band multispectral imagery for photogrammetric processing, orthomosaic generation, reflectance mapping, and vegetation index computation in Agisoft Metashape.

<p align="center">
  <img src="figures/fig2.webp" width="100%" alt="SoyWeedTemp data acquisition and processing workflow">
</p>
<p align="center"><em>Figure 2. Overview of the SoyWeedTemp workflow.</em></p>

### 3.1 UAV Platforms

| DJI P4 Multispectral | DJI Phantom 4 Advanced |
|:---:|:---:|
| <img src="figures/fig3a.jpeg" width="340" alt="DJI P4 Multispectral"> | <img src="figures/fig3b.webp" width="340" alt="DJI Phantom 4 Advanced in flight"> |
| RGB + five multispectral bands at 50 m | High-resolution RGB imagery at 5 m |

| Characteristic | DJI Phantom 4 Advanced | DJI P4 Multispectral |
|---|---|---|
| Nominal altitude | 5 m | 50 m |
| Image dimensions | 4864 × 3648 px | 1600 × 1300 px |
| Effective resolution | 20 MP | 2.08 MP per sensor |
| Theoretical GSD | 1.54 mm/px | 2.70 cm/px |
| Spectral bands | RGB | RGB camera + B, G, R, RE, NIR |
| Main application | Weed annotation | Geospatial mapping |

Radiometric reference images are included in the dataset. The multispectral bands are blue (450 nm), green (560 nm), red (650 nm), red-edge (730 nm), and near-infrared (840 nm).

### 3.2 Temporal Coverage

The 14 surveys of the geospatial product series are listed below.

| Survey | Acquisition date | DAS |
|---|---|---:|
| F01 | 2025-10-23 | 3 |
| F02 | 2025-10-31 | 11 |
| F03 | 2025-11-09 | 20 |
| F04 | 2025-11-14 | 25 |
| F05 | 2025-11-22 | 33 |
| F06 | 2025-11-29 | 40 |
| F07 | 2025-12-06 | 47 |
| F08 | 2025-12-13 | 54 |
| F09 | 2025-12-21 | 62 |
| F10 | 2025-12-27 | 68 |
| F11 | 2026-01-03 | 75 |
| F12 | 2026-01-11 | 83 |
| F13 | 2026-01-17 | 89 |
| F14 | 2026-01-24 | 96 |

The low-altitude RGB collection follows a partly different acquisition schedule and extends to 100 DAS. Its 14 acquisition dates are 23, 25, 29, and 31 October; 4, 9, 14, 19, 22, and 29 November; 6 and 20 December 2025; and 27 and 28 January 2026.

## 4. Orthomosaics and Vegetation Indices

The geospatial collection comprises 14 RGB orthomosaics, 14 multispectral reflectance maps, and 154 vegetation index rasters (14 surveys × 11 indices). The following gallery illustrates representative products from a single survey.

| Orthomosaic | NDVI | GNDVI | NDRE |
|:---:|:---:|:---:|:---:|
| <img src="figures/fig4_ortomosaic.webp" height="235" alt="RGB orthomosaic"> | <img src="figures/fig4_NDVI.webp" height="235" alt="NDVI map"> | <img src="figures/fig4_GNDVI.webp" height="235" alt="GNDVI map"> | <img src="figures/fig4_NDRE.webp" height="235" alt="NDRE map"> |
| **SAVI** | **OSAVI** | **MTVI** | **LCI** |
| <img src="figures/fig4_SAVI.webp" height="235" alt="SAVI map"> | <img src="figures/fig4_OSAVI.webp" height="235" alt="OSAVI map"> | <img src="figures/fig4_MTVI.webp" height="235" alt="MTVI map"> | <img src="figures/fig4_LCI.webp" height="235" alt="LCI map"> |
| **VARI** | **ExG** | **ExGR** | **GRVI** |
| <img src="figures/fig4_VARI.webp" height="235" alt="VARI map"> | <img src="figures/fig4_ExG.webp" height="235" alt="ExG map"> | <img src="figures/fig4_ExGR.webp" height="235" alt="ExGR map"> | <img src="figures/fig4_GRVI.webp" height="235" alt="GRVI map"> |

| Index | Full name |
|---|---|
| NDVI | Normalized Difference Vegetation Index |
| GNDVI | Green Normalized Difference Vegetation Index |
| NDRE | Normalized Difference Red Edge Index |
| SAVI | Soil-Adjusted Vegetation Index |
| OSAVI | Optimized Soil-Adjusted Vegetation Index |
| MTVI | Modified Triangular Vegetation Index |
| LCI | Leaf Chlorophyll Index |
| VARI | Visible Atmospherically Resistant Index |
| ExG | Excess Green Index |
| ExGR | Excess Green minus Excess Red Index |
| GRVI | Green–Red Vegetation Index |

The gallery contains visualization images, not analysis-ready raster values. Quantitative analyses should use the original GeoTIFF products. The index formulations (particularly MTVI and LCI), reflectance scaling, and calibration settings require confirmation against processing records.

## 5. Weed Annotations

Weeds were manually annotated using the Computer Vision Annotation Tool (CVAT). Each object is represented by an axis-aligned bounding box and a category label. Annotations are provided in COCO JSON format.

<p align="center">
  <img src="figures/fig5.webp" width="100%" alt="Weed annotation example in CVAT">
</p>
<p align="center"><em>Figure 3. Example of individual weed annotations in a soybean field.</em></p>

### 5.1 Annotation Inventory

The original category labels are preserved as recorded in the COCO file. Volunteer maize (`milho`) is included because it acts as a weed in this soybean field.

| Category ID | Original COCO label | Instances |
|---:|---|---:|
| 1 | leitero | 209 |
| 2 | caruru | 25 |
| 3 | picao-preto | 103 |
| 4 | capim-massambara | 431 |
| 5 | capim-amargoso | 6,596 |
| 6 | milho | 455 |
| 7 | buva | 2,288 |
| 8 | poaia | 92 |
| 9 | gervao-roxo | 10 |
| 10 | rubim | 30 |
| 11 | feijao-bravo | 186 |
| 12 | corda-viola | 43 |
| 13 | nabo-forrageiro | 59 |
| | **Total** | **10,527** |

### 5.2 Temporal Distribution of Annotated Images

| Acquisition date | DAS | Images | Bounding boxes |
|---|---:|---:|---:|
| 2025-10-23 | 3 | 73 | 584 |
| 2025-10-25 | 5 | 98 | 3,300 |
| 2025-10-29 | 9 | 37 | 305 |
| 2025-11-09 | 20 | 12 | 273 |
| 2025-11-14 | 25 | 160 | 5,326 |
| 2025-11-22 | 33 | 86 | 304 |
| 2025-11-29 | 40 | 70 | 435 |
| **Total** | | **536** | **10,527** |

The current COCO export provides bounding boxes only, without instance segmentation masks. Annotation coverage beyond the seven dates listed above has not been verified.

## 6. Dataset Organization

The planned dataset structure is shown below. Raw images and processed products are organized by acquisition survey, with annotations, machine-learning subsets, and metadata stored separately.

```text
SoyWeedTemp/
├── 01_Raw_Data/
│   ├── RGB_5m/ (dated collections)
│   └── Flight_XX_YYYY-MM-DD/
│       ├── RGB_50m/
│       ├── Multispectral_50m/
│       └── Radiometric_Calibration/
├── 02_Processed_Data/
│   └── Flight_XX_YYYY-MM-DD/
│       ├── Orthomosaic/
│       ├── Reflectance_Maps/
│       └── Vegetation_Indices/
├── 03_Annotations/
│   └── instances_default.json
├── 04_ML_Dataset/
├── 05_Metadata/
├── figures/
├── README.md
└── LICENSE
```

The low-altitude RGB collection is identified separately because its dates do not fully coincide with the geospatial survey series. The final directory paths will be confirmed upon data upload.

## 7. Dataset Download

The repository is being prepared for data distribution. Download links for the large imagery and raster collections will be added here when available.

| Component | Contents | Download |
|---|---|---|
| Raw data | RGB, multispectral, and radiometric reference images | Pending |
| Processed data | RGB orthomosaics, reflectance maps, vegetation index rasters | Pending |
| Annotations | COCO JSON and category definitions | Pending |
| ML dataset | Training, validation, and test subsets, when available | Pending |
| Metadata | Acquisition and processing documentation | Pending |

## 8. Potential Applications and Usage Notes

SoyWeedTemp can support:

- Weed detection and recognition using deep learning;
- Evaluation of object detectors across acquisition dates;
- Multi-temporal soybean monitoring and remote sensing;
- Analysis of vegetation indices and field-scale spatial variability;
- Research on site-specific weed management and precision agriculture.

For reproducible experiments, partition annotated images by actual acquisition date for temporal evaluation, and keep spatially overlapping images in the same subset for spatial evaluation. Report per-category metrics because capim-amargoso and buva represent approximately 84.39% of annotated instances.

Joint analysis of individual weed annotations and geospatial rasters requires spatial registration and matching acquisition dates. The dataset does not provide a direct correspondence between individual bounding boxes and raster pixels. Preserve the original COCO annotation file and image identifiers when preparing experimental subsets.

## 9. Citation

If you use SoyWeedTemp in your research, please cite the dataset repository. The article citation and DOI will be added when available.

```bibtex
@misc{tetila2026soyweedtemp,
  author = {Tetila, Everton Castelão and Zhao, Liang and
            Castanheiro, Letícia Ferrari and Silveira, Franco da and
            Barbedo, Jayme Garcia Arnal and Sousa, Antonio Idêrlian Pereira de},
  title  = {SoyWeedTemp: A Multi-Temporal UAV Dataset Linking Species-Level
            Weed Annotations and Vegetation Indices Across Soybean Growth Stages},
  year   = {2026},
  url    = {https://github.com/EvertonTetila/SoyWeedTemp},
  note   = {Research dataset repository}
}
```

## 10. Research Team and Acknowledgements

This dataset was developed through collaboration among researchers affiliated with:

- Federal University of Grande Dourados (UFGD), Brazil;
- Embrapa Digital Agriculture, Brazil;
- University of São Paulo (USP), Brazil.

We thank the field and annotation teams for their contributions to UAV data acquisition, annotation, and processing.

### Funding

This work was partially supported by the São Paulo Research Foundation (FAPESP), grants 2022/09319-9, 2023/03870-8, 2023/12215-3, 2024/15430-5, 2025/05985-2, 2026/17089-4, and 2026/07433-0; and the National Council for Scientific and Technological Development (CNPq), grants 403307/2025-2 and 306788/2023-3.

## 11. License

SoyWeedTemp is dedicated to the public domain under the [Creative Commons Zero v1.0 Universal (CC0 1.0)](https://creativecommons.org/publicdomain/zero/1.0/) dedication. See the [LICENSE](LICENSE) file for details. Citation is encouraged for scientific attribution and reproducibility.

## 12. Contact

**Everton Castelão Tetila**  
Federal University of Grande Dourados (UFGD) / Embrapa Digital Agriculture  
Email: [evertontetila@ufgd.edu.br](mailto:evertontetila@ufgd.edu.br)

For questions, suggestions, or reports of data issues, please use the [GitHub Issues](https://github.com/EvertonTetila/SoyWeedTemp/issues) page.
