# Cole-Cole tissue calculator

A web page, based on the Cole-Cole model, that gives the relative permittivity (Eps) and conductivity (S/m) of 99 human body parts, brain regions and fluids from 0.1 to 20 GHz, and shows how they change when edema fluid, blood, cerebrospinal fluid, fat, bile or your own material is added.

Live site: https://sarthak150.github.io/cole-cole-model/

It covers brain regions such as the frontal lobes, hippocampus and thalamus, nerves, bones and joints, chest and blood, skin, fat and muscle, eyes and mouth, digestion, kidneys and reproductive organs, glands and body fluids.

## What it does

- **Calculator:** normal, mild, severe and custom cases, a table over a range of amounts, charts and the working.
- **All body parts:** one searchable table at your frequency, with a CSV download.
- **Simulation material files:** a head model (58 materials, 0.1 to 20 GHz) or a whole body with lungs (132 materials, 1 MHz to 6 GHz), at one frequency or many in a ZIP, normal or with a chosen region changed.
- **Basics and data:** what the numbers mean, the Cole-Cole equation worked out pole by pole, and the original data beside the model.
- **Person and climate:** age, sex, air temperature and city humidity for skin; age, sex and height for lung.
- **Bulk data:** CSV upload, paste or combination builder (up to 20,000 rows), statistics, charts and downloads.

Everything runs in the browser. Data you enter is not sent to a server.

## Run it locally

Open `index.html` in a browser. There is nothing to install or build.

## Method

- Normal tissue values: Gabriel four-pole Cole-Cole parameters ([table](https://webnir.eu/04-Dosimetry/04-Gabriel.php?lang=gb)), kept in `data/tissues.csv`.
- Head model: 58 materials from the Department of Electrical Engineering, Imam Khomeini International University (IKIU), Qazvin, Iran (2008), given at 0.5 to 4.5 GHz. The Cole-Cole model reproduces those files to within 0.002%, except one row at 4.5 GHz (Fat/Frontal portion eyes) that appears to hold grey matter values by mistake. The parotid and lacrimal glands use the given values, interpolated, and stop at 0.5 and 4.5 GHz.
- Whole body: 132 materials from a CST voxel body material file (version 2009) given at 5.8 GHz. All rows are reproduced at 5.8 GHz. Lung, eye lens and retina follow Gabriel's curves scaled to pass through the file's values, which is an assumption. Materials 200 to 220 (pregnancy and fetus) keep the file's values at every frequency. Below about 100 MHz, treat values with more caution.
- Added material: mixed in proportion to volume.
- Lung: air is included with Maxwell's mixture formula, and resting air volume comes from the ECSC reference equation.
- Density and heat conductivity: mostly from [this published table](https://pmc.ncbi.nlm.nih.gov/articles/PMC4040525/table/T1). Body parts without a value are left blank.
- City humidity: [1961 to 1990 yearly averages](https://currentresults.com/Weather/India/humidity-annual.php).

## Limits

These are model estimates for research, not measurements or a diagnosis. The mild and severe percentages, and the size of the age, temperature and humidity effects on skin, are assumptions. Other body parts use average adult values. Several body parts share one set of values in the source table, and it has no tumour values. Edema fluid uses vitreous humour values as a stand-in.

## Data files

- `data/tissues.csv`: Cole-Cole parameters.
- `data/primary_head_0.5_to_4.5GHz.csv`: original head and brain values.
- `data/body_model.csv`: original 5.8 GHz body values and the model used for each row.
- `downloads/`: ready material files for the whole body and the head.
- `data/head_model.csv`, `data/gland_tables.json`: head model settings.

## Location and age tab

Shows permittivity and conductivity with location, temperature, humidity, age and sex ignored, and with them considered. Each factor can be switched on or off.

- All 99 body parts of the calculator are listed, ignored and considered, with a CSV download.
- Skin responds to all factors. Lung responds to age, sex and height, through the air it holds.
- Other solid, water-rich parts respond to age only, by the body water formula of Wang, Fujiwara and Watanabe (2006) with Watson's (1980) body water equation for a man of 170 cm and 70 kg. The formula was made for children; using it for adults and women is an assumption. Inside the body they stay near 37 °C, so location has no effect.
- Body fluids, fat, bone and other low-water parts, and wet skin, are left unchanged.
- If ignored: average of male and female, age 50, 25 °C, 44% humidity.
- The sizes of the humidity, temperature and age effects are assumptions.
- `data/city_climate.csv` holds 27 places: average daytime highs and yearly humidity for 1961 to 1990, from currentresults.com. Coordinates are approximate.

## Switches in the calculator

Humidity, air temperature, age, sex (and height for lung) and the added material each have an on/off switch beside the result. The table starts from the basic value and shows the running value after each part, so the last line is the actual value. A part that is off stays at its reference: average of male and female, age 50, 25 °C, 44% humidity, 170 cm, nothing added. For tissues other than skin and lung, only the added material has a switch.
