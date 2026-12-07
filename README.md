# prince_george_infant_mortality 

### by [Kasturi Pananjady](mailto:kasturi.pananjady@thebanner.com)

- [Overview](#overview)
- [Methodology](#method)
- [Data](#data)
- [License](#license)

<a id="overview"></a>

## Overview

<a id="overview"></a>The data and analysis in this repository is for The Baltimore Banner's <a href='https://www.thebanner.com/community/public-health/prince-georges-county-infant-mortality-HMEKDD34U5EP5MRRSLZOTOHRCI/'>story</a> on infant deaths in Prince George's County, Maryland.</p>


## Methodology

<a id="method"></a>The Banner analyzed county-level infant mortality data from 2020-2024 obtained from the Centers for Disease Control and Prevention. The dataset included infant deaths and live births in 345 counties across the country, including Prince George’s County. The CDC did not release data for counties where one to nine deaths were reported in that five-year time frame. The agency’s other suppression criteria can be found <a href='https://wonder.cdc.gov/wonder/help/lbd-expanded.html'>here</a>. 

The infant mortality rate is defined as the number of infant deaths per 1,000 live births; stillbirths are not included in infant mortality statistics. Babies who are born alive but do not live to see their first birthday are counted as infant deaths in the data. 

In order to analyze the relationship between <a href='https://github.com/The-Baltimore-Banner/prince_george_infant_mortality/blob/main/analysis/scrolly_data.ipynb'>race, income and infant mortality</a>, The Banner pulled race and ethnicity data on the county level from the U.S. Census Bureau’s 2020-2024 American Community Survey. Black and white as referenced in the story refers to non-Hispanic Black and non-Hispanic white individuals. The Banner also analyzed county-level median household income data from the ACS to determine the typical level of affluence in each county.

To understand differences in household income by race in each county, The Banner analyzed Integrated Public Use Microdata Series samples for 2020-2024 from the University of Minnesota, which sources the data from the Census Bureau. This data is used to <a href='https://github.com/The-Baltimore-Banner/prince_george_infant_mortality/blob/main/analysis/urban_institute_analysis.ipynb'>generate median household incomes at the county level for non-Hispanic Black and non-Hispanic white residents</a>, using a methodology developed by the Urban Institute. 

Infant mortality rates by race are based on maternal race and ethnicity characteristics reported by the CDC. 

The Banner ran a <a href='https://github.com/The-Baltimore-Banner/prince_george_infant_mortality/blob/main/analysis/regression_final.ipynb'>county-level fixed effects regression</a> to examine the impact of income and race on infant mortality, finding a statistically significant racial disparity. Even after accounting for differences in income and characteristics of each county, Black babies had an estimated infant mortality rate nearly six deaths per 1,000 live births higher than white infants. 

To <a href='https://github.com/The-Baltimore-Banner/prince_george_infant_mortality/blob/main/analysis/outmigration_analysis.ipynb'>estimate</a> how many parents were leaving their home counties to give birth elsewhere in Maryland, The Banner requested hospital admission data for every hospital in Maryland from the Health Services Cost Review Commission, the state agency that regulates hospitals. The data contains de-identified records of every hospital visit from fiscal year 2025, with a unique ID assigned to each patient. 

The Banner worked with the HSCRC to develop criteria to identify all records associated with patients giving birth. The data includes each patient’s county of residence, which The Banner compared with the county where the patient received hospital care. Each hospital’s address was sourced from Maryland’s Open Data Portal. If a patient was treated at multiple hospitals and left their home county for care at any point, that is considered an instance of outmigration in The Banner’s analysis. The analysis does not capture Maryland patients who sought care outside the state’s borders, including in Washington, D.C. 

In order to dig deeper into infant mortality rates in Prince George’s County, The Banner requested <a href='https://github.com/The-Baltimore-Banner/prince_george_infant_mortality/blob/main/analysis/zip_data_analysis.ipynb'>ZIP code-level infant mortality data</a> from the Maryland Department of Health’s Vital Statistics Administration, which maintains birth and death records for state residents. The Banner requested data covering 2014-2024 to minimize suppression. The state health department also suppresses data for geographic areas where one to nine infants died during the requested period. This data was then analyzed in conjunction with income data on the ZIP Code Tabulation Area level from the Census Bureau, as well as Prince George’s County Council district maps.
</p>

## Data

<a id="data"></a>Data from CDC Wonder, the Census Bureau and the Maryland Department of Health Vital Statistics Administration are all available in the data folder. IPUMS data is too large to upload here, but instructions for generating the extract and available in the relevant notebook. State hospital records are not made public here, in accordance with the The Banner's data use agreement with the HSCRC. Users looking to replicate that analysis should contact the HSCRC directly for the source data.

## License

Copyright 2026, The Venetoulis Institute for Local Journalism

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions, and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions, and the following disclaimer in the documentation and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

