This tutorial presents technical details of the setup required to deploy a **Bayesian Network (BN)** risk model to be incorporated on the RISCOSS Platform. The purpose of the document is to provide implementation steps for data preparation and creation of the BNs which will comprise a risk model. The tools invoked in the setup process are also documented and the terminology used is in line with the RISCOSS general ontology.  
The graphical tool used to create the BNs in xdsl format is GeNIe (Graphical Network Interface). This tool is the graphical interface to SMILE (Structural Modelling, Inference, and Learning Engine), a fully portable Bayesian inference engine developed by the Decision Systems Laboratory and thoroughly field tested since 1998. GeNIe can be freely downloaded from [http://genie.sis.pitt.edu](http://genie.sis.pitt.edu) with a user guide and related documentation.

[[images/BN/BNToolSetup_steps.jpg]]

# Data Sources
## Identify Data Repositories
Identify relevant data repositories (e.g. _bugs and release information from [http://jira.xwiki.org](http://jira.xwiki.org)_)

## Determine Data Elements
* Determine relevant **data elements** (**measurements**) for each data repository (e.g. ‘_bug fix time_’ or ‘_Number of Unique Licenses_’)
* Initial retrieval of all data elements from all relevant data sources

## Additional Information
* Social Network Analysis (SNA)
  * Determine relevant **SNA metrics** (e.g. ‘_Density_’)
  * Obtain initial data from email or chat logs (e.g. _IRC chat archive_ from [http://dev.xwiki.org/xwiki/bin/view/IRC/WebHome](http://dev.xwiki.org/xwiki/bin/view/IRC/WebHome)
  * Perform social network analysis (e.g. _NodeXL_ [https://nodexl.codeplex.com/](https://nodexl.codeplex.com/))
* Additional information
  * Determine required **contextual indicators** (e.g. ‘_Business Strategy_’)
  * Define possible values for each contextual information
  * Prepare online questionnaires

# Define risk model structure
The structure is based on the 3-layer approach (see [[Home]])
[[images/BN/BNToolSetup_steps.jpg]]

## Risk Drivers Distribution Groups (Layer 1)
The distribution levels of each data element or SNA metrics (e.g. ‘_Commit Frequency_’ or ‘_Licenses and IP_’)

For each data element and SNA metrics, define its distinct **distribution groups**. Use any of the following methods:
* Statistically: basic (mean, median, standard deviation) or advanced statistics, or use of Bayesian discretization function (see **GeNIe** [https://dslpitt.org/genie/](https://dslpitt.org/genie/))
* Expert assessment based on knowledge and experience

The result of this step is illustrated thusly: data element ‘_Mail Per Day_’ is grouped into 5 distribution levels: 0, 1 to 7, 8 to 25, 26 to 100, 101 and up

## Define Risk Indicators (Layer 2)
The aggregated effect of related risk drivers (e.g. ‘_Activeness_’ or ‘_Quality_’).

* Identify all risk drivers that affect a risk indicator. Note: typically all SNA metrics are aggregated into one risk indicator (e.g. ‘_Community Indicator_’)
* Define number of levels for risk indicators (i.e. _low_, _medium_, _high_)

## Define Business Risks (Layer 3)
The result effect of all risk indicators and contextual indicators (e.g. ‘_Strategic_’)
* Define business risks
* Define number of levels for business risks (i.e. _very low_, _low_, _medium high_, _very high_)

**Note**: contextual indicators directly affect business risks. They do not have distribution level per se since they can be set to one value at a time

#Create layer-2 scenarios
The basis for the creation of indicator Bayesian networks (BN). Initially, create about 50 scenarios per risk indicator.

## Layer-2 Use Cases (~50)
* Scenario is a collection of values of all data elements per risk indicator. They can be either:
  * Real data scenarios: built based on real data (e.g. _OW2 EasyBeans_ or _Joram_), or
  * Simulated scenarios: randomly built based on range of possible values per data element
* Risk driver and risk indicator names: use only letters and numbers, substitute spaces with an underscore (_)

## Scenario Assessment Risk Indicator Value
For each layer-2 scenario, determine its outcome risk indicator value. Use any of the following methods:
* **Tactical Workshop**: several experts assess indicator level for each scenario.
* **Calculate**: based on expert assignment of weights for each distribution group (i.e. its relative impact on the risk indicator)

#Create layer-3 scenarios
we also create about 50 scenarios.
## Layer-3 Use Cases (~50)
* Scenario is a collection of simulated values of all risk indicators and contextual indicators
* Business risks and contextual names: use only letters and numbers, substitute spaces with an underscore (_)
* Risk indicator names should be identical to names used for layer-2

## Scenario Assessment Business Risk Values
For each layer-3 scenario, determine its outcome business risk indicator. We use the following method:
* **Strategic Workshop**: several experts assess indicator level for each scenario

## Bayesian Networks (using GeNIe)
* Discretize input data elements based on previously determined distribution groups. **Note**:  make sure all levels exists (e.g. use Uniform method and manually adjust to-from values)
* Discretize output risk indicator based on previously determined levels. **Note**: make sure all levels exist
* Create simple network: arcs should to go only from input risk drivers to output risk indicator
* Large output **xdsl** files (consult system administrator) can be made smaller by creating a ‘reduced model’ by removing nodes based on one of the following analyses:
  * ‘Sensitivity analysis’ with ‘target’ risk indicator
  * ‘Influence’ analysis, with one of the available strength/distance combinations
* Set ‘User Property’
  * Network: Type=INDICATOR
  * Input risk driver nodes: Type=INPUT
  * Output risk indicator: Type=INDICATOR

**Note**: Risk indicator node must have the same **node id** on indicator and risk BN's

## Deployment
* All out xdsl files should be placed in the same folder
* The analysis tool loads all BN files and requests values for all Type=INPUT nodes (risk drivers and contextual indicators)
* Values should be provided as list of distribution levels, totaling 1 (100%) per risk driver or contextual indicator
* Values are applied to the Bayesian networks as ‘virtual evidence’
  * The analysis process is performed following these steps:
  * Obtain input risk driver and contextual indicator values from the RISCOSS platform (which will run the necessary data collectors)
  * Apply risk driver values to indicator networks
** Obtain interim output risk indicator distribution levels
  * Apply input contextual indicator and interim risk indicator levels to business risk network
  * Obtain output business risk levels
  * Return risk indicator and business risk levels for rendering by the RISCOSS platform

