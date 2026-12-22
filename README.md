# Cole-Cole tissue calculator

A web page, based on the Cole-Cole model, that gives the relative permittivity (Eps) and conductivity (S/m) of 99 human body parts, brain regions and fluids from 0.1 to 20 GHz, and shows how they change when edema fluid, blood, cerebrospinal fluid, fat, bile or your own material is added.

Live site: https://sarthak150.github.io/cole-cole-model/

It covers brain regions such as the frontal lobes, hippocampus and thalamus, nerves, bones and joints, chest and blood, skin, fat and muscle, eyes and mouth, digestion, kidneys and reproductive organs, glands and body fluids.

## What it does

- **Calculator:** normal, mild, severe and custom cases, a table over a range of amounts, charts and the working.
- **All body parts:** one searchable table at your frequency, with a CSV download.
- **Head model file:** all 58 head and brain materials as a simulation material file, at one frequency or many in a ZIP, normal or with a chosen region changed.
- **Person and climate:** age, sex, air temperature and city humidity for skin; age, sex and height for lung.
- **Bulk data:** CSV upload, paste or combination builder (up to 20,000 rows), statistics, charts and downloads.

Everything runs in the browser. Data you enter is not sent to a server.

## Run it locally

Open `index.html` in a browser. There is nothing to install or build.

## Method

- Normal tissue values: Gabriel four-pole Cole-Cole parameters ([table](https://webnir.eu/04-Dosimetry/04-Gabriel.php?lang=gb)), kept in `data/tissues.csv`.
- Head model: 58 materials from the Department of Electrical Engineering, Imam Khomeini International University (IKIU), Qazvin, Iran (2008), given at 0.5 to 4.5 GHz. The Cole-Cole model reproduces those files to within 0.002%, except one row at 4.5 GHz (Fat/Frontal portion eyes) that appears to hold grey matter values by mistake. The parotid and lacrimal glands use the given values, interpolated, and stop at 0.5 and 4.5 GHz.
- Added material: mixed in proportion to volume.
- Lung: air is included with Maxwell's mixture formula, and resting air volume comes from the ECSC reference equation.
- Density and heat conductivity: mostly from [this published table](https://pmc.ncbi.nlm.nih.gov/articles/PMC4040525/table/T1). Body parts without a value are left blank.
- City humidity: [1961 to 1990 yearly averages](https://currentresults.com/Weather/India/humidity-annual.php).

## Limits

These are model estimates for research, not measurements or a diagnosis. The mild and severe percentages, and the size of the age, temperature and humidity effects on skin, are assumptions. Other body parts use average adult values. Several body parts share one set of values in the source table, and it has no tumour values. Edema fluid uses vitreous humour values as a stand-in.
