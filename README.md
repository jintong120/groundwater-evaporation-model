## Dataset and GUI Contents

The complete simulation dataset and the associated graphical user interface (GUI) application are provided in this repository.

### 1. Simulation Dataset

The complete simulation dataset is provided in the Excel file:

`Groundwater_evaporation_coefficient_data.xlsx`

The dataset contains **393,216 simulation records and 11 variables**. Each record represents one numerical simulation scenario.

#### Data Description

| Variable | Description | Unit / Format |
|---|---|---|
| city | City representing the climatic condition | Categorical |
| P | Annual precipitation | cm |
| PE | Annual potential evaporation | cm |
| mat1 | Soil texture of the first layer | Categorical |
| mat2 | Soil texture of the second layer | Categorical |
| mat3 | Soil texture of the third layer | Categorical |
| mat4 | Soil texture of the fourth layer | Categorical |
| mat5 | Soil texture of the fifth layer | Categorical |
| mat6 | Soil texture of the sixth layer | Categorical |
| GWTD | Groundwater table depth | cm |
| Kgw | Groundwater evaporation coefficient | Dimensionless (-) |

#### Soil Texture Codes

Each simulated soil profile consists of six layers with thicknesses of 20, 40, 80, 120, 200, and 240 cm from top to bottom.

The soil texture variables use the following abbreviations:

- S: Sand
- L: Loam
- SI: Silt
- C: Clay

The variables `mat1`–`mat6` represent the soil textures assigned to the first through sixth soil layers, respectively.

#### Climatic Conditions

Six cities were selected to represent different climatic environments:

| City | Climatic Classification |
|---|---|
| Guangzhou | Humid |
| Wuhan | Humid |
| Kunming | Semi-humid |
| Harbin | Semi-humid |
| Shijiazhuang | Semi-arid |
| Korla | Arid |

The corresponding annual precipitation (P) and potential evaporation (PE) values are included in the dataset for each climatic condition.

#### Groundwater Table Depths

Sixteen groundwater table depths (GWTDs) were considered:

10, 20, 30, 40, 50, 70, 90, 120, 150, 200, 250, 300, 400, 500, 600, and 700 cm.

#### Simulation Scenario Design

The dataset covers a total of **393,216 simulation scenarios**, generated from the following combinations:

16 groundwater table depths × 6 climatic conditions × 4⁶ soil texture combinations = 393,216 scenarios.

### 2. Graphical User Interface (GUI)

A graphical user interface (GUI) application is also provided in this repository to facilitate the practical application of the developed CatBoost prediction model.

The GUI allows users to:

- Select a climatic condition or use the All-Climate model.
- Specify the groundwater table depth (GWTD).
- Define soil profiles with different numbers of layers and soil texture combinations.
- Automatically calculate the thickness of the final soil layer based on the specified groundwater table depth and the thicknesses of the preceding layers.
- Predict the groundwater evaporation coefficient (Kgw).

The GUI provides a convenient tool for estimating Kgw under different climatic and soil profile conditions without requiring users to run the original numerical simulations or machine learning scripts.

For Windows users, a standalone executable is available on the **Releases** page (`KgwPredictor.zip`). Extract it and double-click `KgwPredictor.exe`; no Python installation is required.
