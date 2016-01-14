The models will be placed in the corresponding folder depending on the model kind (risk or goal model). For each model, you need to upload:
* file containing the textual representaion of the model. Using iStarML, the i* mark-up language (the extension **must be istarml**) for goal models and RiskML for risk models. _[Mandatory]_
* file containing the graphical representatation of the model. _[Optional]_
* the source file (when a tool is used). _[Optional]_ 
* a brief description about how to used and the content in the README.md file _[Desirable]_

You can also create a new page in the wiki including a detailed description of the model and create a link to this page in one of the following Wiki Pages, that are included in the Navigation Panel on the right:
* [Goal Models](https://github.com/RISCOSS/riscoss-risk-modeling/wiki/Goal%20Models)
* [Risk Models](https://github.com/RISCOSS/riscoss-risk-modeling/wiki/Risk%20Models)

## Repository Structure
* **risk-models folder** contains the files corresponding to the Risk Models (using RiskML modelling language)
* **goal-models folder** contains the files corresponding to the Goal Models (using i* modelling language)
* **impact-models folder** contains the files that link the risk models with the goal models (using RiskML notation)

## Documenting
For the documentation, we use the Wiki provided by github for this respository. You can:
- Add some pages
- Add some direct links in the sidebar locate at the right

If you need to include some images in the wiki pages, we need to store them in the folder "images" for this wiki. For clonning the wiki repository, you can execute:

` git clone git@github.com:riscoss/riscoss-risk-modeling.wiki.git`

This repository contains a folder named `images`, where you can add the images you need. 

For using these images in the Wiki pages, you need to use a sentence like:

`![](https://github.com/RISCOSS/riscoss-risk-modeling/wiki/images/RISCOSSmodels.png)`