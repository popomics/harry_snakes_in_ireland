No Snakes in Ireland: Environmental Drivers of Herpetofauna Biogeography of the British Isles

Overview:

This repository will document the development of species distribution models investigating reptile distributions across their native ranges from the LGM to modern day.
The project uses present-day and palaeoclimatic data to examine changes in climatic suitability through time, focussing on the absence of native snakes in Ireland.

Present-day climatic suitability models are being developed for three reptile species:

Natrix helvetica

Vipera berus

Coronella austriaca

(1) Data preparation

Occurrence records were downloaded from GBIF and filtered to remove duplicate records, unsuitable coordinates and records outside the study extent. Records were then spatially thinned to reduce clustering, before background points were sampled and climatic variables extracted.

(2) Modelling

Climatic predictors were selected using a combination of variable importance comparisons and published literature. Species distribution models were fitted using GLM, Random Forest, Gradient Boosting and Maxent algorithms, with spatial block cross-validation used to assess model performance.
Ensemble predictions were generated to produce continuous and binary maps of climatic suitability.

Present-day modelling has been completed for Natrix helvetica and Coronella austriaca. 

Model predictions

The following figures show the predicted present-day climatic suitability for each species.

Natrix helvetica

<img width="726" height="642" alt="N  helvetica continuos modern" src="https://github.com/user-attachments/assets/44d40027-ff12-4740-8a6c-25610f7e4508" />

Coronella austriaca

<img width="726" height="642" alt="C  austriaca continous modern" src="https://github.com/user-attachments/assets/8aca3ca2-34b5-45a0-9db4-b497682fca3f" />

(3) Historical Modelling

Historical modelling is still underway. Once completed, historical climatic suitability will allow comparisons between present-day distributions and conditions over approximately the last 50,000 years, including the Last Glacial Maximum (LGM) and subsequent postglacial period.

(4) Analysis

All data processing, modelling and visualisation are being conducted in RStudio.




