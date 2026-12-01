# Nemeth_FinalProject
This repository holds all of the materials for my MBIO 612 final project. 

## Purpose
This project seeks to address the impact that marine megafauna has on guest tipping behavior on boat tours in one of the busiest marine tourism locations worldwide: Oahu, Hawaii. Specifically, do encounters with marine megafauna increase the tips earned on a trip? I collected these data between October 2024 and November 2026, during my employment as a deckhand at a company on the island of Oahu. These data should not be shared or published elsewhere without prior consent.

## Repository structure

```
Nemeth_FinalProject/
├── README.md                          # Project overview and reproduction instructions
├── Nemeth_FinalProject.Rproj          # RStudio project file (should be opened first)
├── Data/
│   ├── Raw/
│   │   └── TourTips_Redacted.csv      # Redacted raw data (captain names are replaced with numbers)
│   └── DataDictionary.csv             # Column descriptions
├── Scripts/
│   ├── Nemeth_FinalProject.qmd        # Main analysis with data cleaning, figures, and interpretation
│   └── Nemeth_FinalProject.html       # Rendered report
└── Output/                            # Figures saved by the .qmd
    ├── Plot_TPG_NumGuests_Density.png
    ├── Plot_TipsPerGuest_Captain.png
    ├── Plot_TipsPerGuest_MMPresence.png
    ├── Plot_TipsPerGuest_MegafaunaGroup.png
    ├── Plot_TipsPerGuest_SpeciesVariety.png
    ├── Plot_TipsPerGuest_TurtleAbundance.png
    ├── Plot_TipsPerGuest_DolphinGroupSize.png
    ├── Plot_TipsPerGuest_EncounterDuration.png
    ├── Plot_TipsPerGuest_EncounterDistance.png
    ├── Plot_TipsPerGuest_EncounterTimePercentage.png
    └── Plot_FourPanel_TipsPerGuest_EncounterMetrics.png
```

## Reproducing the analysis
This script runs inside RStudio and requires the packages tidyverse, ggpmisc, here, ggExtra and patchwork.

To reproduce the main outputs, you should open the .Rproj and render the .qmd file (found inside the "Scripts" folder). The raw data may serve as a template for anyone who wishes to conduct a similar study, but the data themselves should not be reused or published without my permission. You may contact me at ncnemeth@hawaii.edu. A data dictionary is attached to this repository outlining the meaning and expected inputs of all columns. It should be noted that I originally used names for the "Captain" column, but have switched to numbers for this public repository to protect their identities. All figures will appear in the "Output" folder. 

This project was completed in R studio version 4.4.2. 
