The models will be placed in the corresponding folder depending on the model kind (risk or goal model). For each model, you need to upload:
* file containing the textual representaion of the model using iStarML, the i* mark-up language (the extension **must be istarml**). _[Mandatory]_
* file containing the graphical representatation of the model. _[Optional]_
* the source file (when a tool is used). _[Optional]_ 

Beside the file[s] containing the model, the model should be documented in this repository Wiki. There is 2 options to include the model in the wiki:
_Option 1:_
* adding a new wiki page describing the content of the model, using the image uploaded if available.
* adding a new link to the new wiki page in the wiki Sidebar, in the Section *Risk/Goal Models*.
_Option 2:_
* adding a new link to the model image in the goal-model folder in the wiki Sidebar, in the Section *Risk/Goal Models*.

## Repository Structure
* **risk-models folder** contains the files corresponding to the Risk Models (using RiskML modelling language)
* **goal-models folder** contains the files corresponding to the Goal Models (using i* modelling language)

## Documenting
For the documentation, we use the Wiki provided by github for this respository. You can:
- Add some pages
- Add some direct links in the sidebar locate at the right

If you need to include some images in the wiki pages, we need to store them in the folder "images" for this wiki. For clonning the wiki repository, you can execute:

` git clone git@github.com:riscoss/riscoss-risk-modeling.wiki.git`

This repository contains a folder named "images", where you can add the images you need. 

For using these images in the Wiki pages, you need to use a sentence like:

`![](https://github.com/RISCOSS/riscoss-risk-modeling/wiki/images/RISCOSSmodels.png)`