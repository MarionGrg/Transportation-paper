# Code and data for: "Distribution of life cycle impacts for transportation in Denmark"
## Overview
This repository contains the code and sharable data allowing to reproduce the figures 3 to 5 of the paper: "Distribution of life cycle impacts for transportation in Denmark".

The raw dataset of transportation data is based on the Danish National Travel survey, obtained from DTU Management, Department of Technology, Management and Economics, Transport Division (https://www.man.dtu.dk/english/scientific-advice/the-danish-national-travel-survey). Graph data is shared here, along with associated code. The rest of the code can be shared upon communication with the authors, it is not publicly shared here as it relies on the raw data restricted.

The repository includes Python scripts and all corresponding CSV and Excel files.

## System requirements
The scrips rely on the following packages and libraries:

For **Python** (version 3.13.9):
- `ipython`: version 8.30.0
- `matplotlib`: version 3.10.0
- `pandas`: version 2.2.3
- `numpy`: version 2.1.3

## Repository contents
- `code_fig_3_4.py` : a Python script to reproduce Fig. xx
- `code_fig_5.py` : a Python script to reproduce Fig. 5
- `README.md`: this file
- Data files to reproduce Fig. 3 and 4:
  * `climate_change_data.csv`
  * `Fossil_and_nuclear_energy_data.csv`
  * `Freshwater_ecotoxicity_data.csv`
  * `Land_occupation_biodiversity_data.csv`
  * `Particulate_matter_formation_data.csv`
  * `Terrestrial_acidification_data.csv`
  * `Particulate_matter_formation_endpoint_data.csv`

## Note on the data files
The 6 csv files provide the environmental impacts of the respondents for the 6 main impact categories selected, both total and separated per mode of transportation. The columns 2 to 12 of the files refer to the modes according to the following correspondence:
1: "Walk or run"
2: "Bicycle"
9: "Motorcycle"
10: "Electric cars"
11: "Other cars"
12: "Van"
27: "Bus"
30: "S-train or Metro"
33: "Other train"
37: "Tram"
70: "Others"

## Steps to follow to reproduce the figures

### 1. Download the repository
Download the contents of this repository as a ZIP file on your computer. UnZip the file; you obtain a folder with all the necessary files.

### 2. Run the scripts
#### 2.1. Install the packages
If the required Python libraries are not already imported on your computer, import them.

Use the following command: `pip install name_of_the_package` in a Python terminal replacing `name_of_the_package` by the 4 Python libraries mentioned above.   

#### 2.2. Run the first Python script
1. In your Python software, open the file `code_fig_3_4.py`.

2. Make sure that your working directory is the folder exported from this repository. You can use the following command replacing `path/to/script/directory` with the relevant path.

```
import os 
os.chdir('path/to/script/directory')
```

3. Run the entire script.

4. Check for outputs, either embedded in your Python software on the plot window or opened as separate windows. 

#### 2.4. Run the second Python script
Repeat the step 2.2 for the file `code_fig_5.py`.
