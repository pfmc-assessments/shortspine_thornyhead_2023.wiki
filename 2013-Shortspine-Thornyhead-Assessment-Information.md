## Survey Information

| Survey Name      | Date Range      | Frequency | Depth Strata             | Latitudinal Strata   | Notes |
| :---             | :----           | :---      | :---                     | :--                  | :--   |
| NWFSCCombo       | 2003-2013       | 1         | Depth: 183m, 550, 1280m  | Latitude: 34.5, 40.5 | Shallow strata only used in strata north of 40.5N lat      |
| NWFSCSlope       | 1998-2002       | 1         | Depth: 500m              | Latitude: 40.5, 43   |       |
| AFSCSlope        | 1997, 1999-2001 | 1         | Depth: 500m              |                      |       |
| Triennial 1      | 1980-2004       | 3         | None                     |                      | Depths <350m only      |
| Triennial 2      | 1995-2004       | 3         | None                     |                      | Depths >350m only      |

Survey indices were derived both from design-based methods and using delta-GLMM methods. Both methodologies yielded very similar indices nd trends. GLMM results were used in the actual model. _Note that GLMM methods are no longer trusted to generate valid indices of abundance from survey data, and have been replaced by geostatistical methods._

## Landings Information

### Fleets 
* North (OR and WA) trawl 
* North (OR and WA) non-trawl
* South (CA) trawl
* South (CA) non-trawl

### PacFIN Data 
1981-2013, all states 
* All landings for shortspine and nominal shortspine categories
* Unidentified thorny heads were multiplied by coastwide ratio for `shortspine / (shortspine + longspine)` 
            
### Historical Landings Data 
Catches prior to 1981 were set equal to those used in the previous model, rather than to the reconstructed history provided by CDFW and ODFW for most West Coast assessments. 
* The California catch reconstruction did not split unspecified thornyheads into the two species. Recordings of longspine thornyhead prior to 1981 (e.g. 0.2 mt in 1977) are so low that the ratio of specified catch is not likely to be representative of the true ratio. The impact on the shortspine assessment of assuming all pre- PacFIN catch was shortspine is smaller than the impact of this assumption on the longspine assessment, but using the catch reconstruction for one species and the values from the previous assessment for another would risk double counting catch. 
* Therefore, the catch from the previous assessments, both of which had a thorough independent review, were used for both species in the current assessments for the years prior to 1981. 
* A sensitivity analysis indicated that the differences in these alternative assumptions about historical catch had very little impact on the model results.

## Fishery Length Compositions
Fishery size-composition data were obtained from randomly collected samples from PacFIN for 1978-2012 and expanded.

*Note: The length samples from the **Trawl North fleet in the years 1994 and 1995** showed a very different pattern than the surrounding years (and different from each-other). The sample sizes for these years was lower than most other years, so the observed differences are more likely due to non-representative than changes in the fishery or population. Therefore these two years were not included in the base model. This change made very little difference in model results.*

The **input sample sizes** were set to `Ninput = Nsampled^0.6`, which is an approximation to the pattern found by Stewart and Hamel (2013; their figure 4D). The input sample sizes were further tuned in the manner suggested by [Stewart and Hamel (2013)](https://doi.org/10.1139/cjfas-2013-0289). 
* This involved adjusting the input sample size so that the arithmetic mean of the input length composition sample sizes for each fleet was similar to the harmonic mean of the estimated effective sample sizes for that fleet (Table 7). The tuning was not updated after changes to the model were made in the review panel, but the resulting differences in adjusted input and effective samples sizes were viewed by the reviewers as small enough to remain present in the final base model.

## Discards Information
In the 2013 Assessment, discard rates were estimated from three periods. The first estimates for the years 1985–1987 were calculated from Oregon State University observer study (Pikitch et al., 1988), which included data from only the Trawl North fleet. The second set covered the years 1995–1999 using the Enhanced Data Collection Project (EDCP), which again only included data from the Trawl North fleet. The third and most precise set of estimates covered the years 2002–2011 using the ongoing West Coast Groundfish Observer Program (WCGOP), which included samples from all four fleets used in the base model.

Discard rates and associated uncertainty were newly calculated from the early discard study (J. Wallace, pers. comm.) and the WCGOP data (J. Jannot, pers. comm.). The EDCP discard rates and uncertainty intervals were retained from the previous assessment as the raw data were not obtained in time to do a reanalysis of these rates. For the other three fleets, discard rates were only available for the years 2002–2011 from the WCGOP database. 


## Biological Information

### Length-Weight Relationship
The 2013 assessment calculated the length-weight relationship from 10,787 fish collected in the NWFSC trawl survey over the years 1999-2012.  A single relationship was used for both sexes, and unsexed fish were excluded from the analysis. The unsexed fish were primarily small fish which have little influence on the conversion of numbers to biomass in the model, but including them in the estimation resulted in a reduction of fit to the larger fish. This may have been caused by less relative precision in the scale for weights below 0.05 kg. The estimated mean weight at length is 
	
W(L) = 4.771E-6 · L3.263, 

where L is the length in cm and W is the weight in kg. This is very similar to the values from Jacobson (1990) used in the previous assessment,
	
W(L) = 4.9E-6 · L 3.264.


### Maturity
The 2013 assessment used a length logistic regression curve for maturity from Pearson and Gunderson (2003), which estimated length at 50% maturity to be 18.2 cm on the West coast. This was modeled as,


M(L) = (1+ e<sup>-2.3(L - 18.2)</sup>)<sup>-1 </sup>

Updated maturity observations from the 2011 and 2012 NSWFSC trawl survey suggested spatial complexity in maturation that could not be resolved with the number of samples available. The 2013 assessment conducted a sensitivity to the empirical estimates of maturity in 2 cm length bins and also to an intermediate pattern developed by multiplying the logistic maturity ogive used in the 2005 assessment (Pearson and Gunderson 2003) by a maximum fraction of mature or spawning fish, which was assumed to increase linearly from 50% at 20 cm to 100% at 70 cm,

f(L) = 0.3 + 0.01 L

The maturity ogive used in this alternative was the product of the linear and logistic functions,

M(L) = (0.3 + 0.01 L) * (M(L) = (1+ e<sup>-2.3(L - 18.2)</sup>)<sup>-1 </sup>)

Sizes beyond 70 cm were assumed to be 100% mature.

It was noted that the slow but steady rate of growth for shortspine thornyheads, with growth still occurring at age 100, reduced the importance of assumptions about maturity because older individuals will have significantly higher spawning output due to their much larger size, regardless of the fraction spawning.


### Fecundity
The 2013 assessment assumed that spawning biomass was equivalent to spawning output. 

### Natural Mortality
The 2013 assessment set a prior on natural mortality based on a maximum age estimated at 100 years by Butler et al. (1995). The natural mortality prior had a mean of 0.0505 and a standard deviation on a log scale of 0.5361. This is cited in 2013 assessment as Hamel, pers. comm.. The 2013 base model fixed _M_ at the mean of this prior distribution. It was noted that _M_ may decrease with age as shortspine thornyhead migrate ontogenetically down the slope and into the oxygen minimum zone, which is largely devoid of predators for fish of their body size. An earlier 2005 assessment fixed _M_ at 0.05.

## Model Information
