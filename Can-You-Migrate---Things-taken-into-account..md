## US Immigration laws:

  * 675,000 permanent resident visas / year.
    * No more than 7% From any singular country.
  * Unlimited admission of U.S. citizens' spouses, parents, children under 21 (Immediate Relatives).
  * 18,000 refugee cap for 2020 (should be updatable?).
    * Caps for different regions of the world. Don't know for 2020 but for 2019 (30k total)
      * 11,000 Africa (36.7%)
      * 4,000 East Asia (13.3%)
      * 3,000 Europe and Central Asia (10%)
      * 3,000 Latin American/Caribbean (10%)
      * 9,000 Near East/South Asia (30%)
  * Of the 675,000 permanent residents / year:
    * 140,000 employment-based immigrants.
      * 9,940 "special immigrants" - religious, u.s government employees, foreign service posts
      * 9,940 "investors" - people investing 900K - 1.8 mil, creating 10 full time jobs.
      * 40,000 (plus unused above slots) "persons of extraordinary ability" - athletes, researchers, comedians, etc.
      * 40,040 (plus unused slots) "professionals" - people with advanced degrees.
      * 40,040 (plus unused slots) "skilled workers" - 2 years training / college degrees. Includes up to 5,000 "other" workers for unskilled labor.
    * 226,000 - 480,000 Family-based immigration
      * 23,400 unmarried adult children of US Citizen
      * 87,900 spouses and minor children of LPRs
      * 26,300 unmarried adult children of LPRs
      * 23,400 married adult children of US Citizens
      * 65,000 brothers and sisters of U.S. Citizens

## Important Notes:
  Seems to be only 4 ways to move - Employment, Family, asylum/refugee, and diversity program. If you don't fall in one of those categories are you just SOL?

## Implementation Ideas:
### 675,000 per year cap is already in place.
### No more than 7% from any country already in place.

### Family Migration Portions:
  * Currently make up about 66% of immigrants.
  * Currently 13.7% of US Residents are foreign-born.
  * Can set up a differential equation to model this growth?
  * (This page)[https://www.migrationpolicy.org/programs/data-hub/charts/immigrant-population-over-time?width=1000&height=850&iframe=true] and its sources look helpful.

### Emplyment Based Migrations:
  Need to have a way to parse historical data into these categories. Will involve a mapping. There aren't nice mappings between categories in preference and historical - will need to have historical categories feed into multiple preference categories. Something like the following.

| Source Column                	| Legal Classification                	|
|------------------------------	|-------------------------------------	|
| No Occupation                	| ???                                 	|
| Technical Workers            	| Professionals/Extaordinary          	|
| Farmers/Managers             	| SKilled/Farm/Investors              	|
| Managers/Officials           	| Professionals/Investors             	|
| Clerical, sales              	| Skilled Workers/Professionals       	|
| Craftsmen, foremen           	| Skilled/Extaordinary?               	|
| Household Workers            	| Unskilled Workers                   	|
| Service Workers              	| Unskilled Workers                   	|
| Farm/Mine Laborers, Foremen  	| Unskilled Workers                   	|
| Laborers excluding Farm/Mine 	| Unskilled Workers                   	|
| Professionals                	| Profesionals/Extraordinary          	|
| Commercial                   	| Professionals/Skilled/Extraordinary 	|
| Skilled                      	| Skilled                             	|
| Farmers                      	| Skilled                             	|
| Servants                     	| Unskilled                           	|
| Laborers                     	| Unskilled                           	|
| Misc                         	| Extraordinary                       	|

### Refugees

Refugees is probably the hardest one - will need to either use historical events to inform when an individual can qualify for refugee or have a "reason for moving" be available that includes things like "fleeing persecution"

### Diversity Program

If somebody is coming from an uncommon country, can auto-accept them in this category. This will be pretty simple. Important thing will be to subtract out the visas given for diversity from the ones given out for the 675K Total.

### Closing notes:
 At end of the year - if there are still people on the waitlist that don't qualify for any position, just give them a slot? This will take research to know what happens with leftover visas.

