**Thursday November 11, 2020 -- 0 AC (After Covid)**
**Big Data Challenge**
**Lucia Belakova, Rayyan Chanda, Ngonidzashe Mandiveyi**
**Data Analysis Using R**

**Data sets used:**
COVID-19 Dataset, from December 2019 - Present, with a focus on March to June 2020 for the analysis of the first wave. 
- Obtained from: https://www.kaggle.com/bolkonsky/covid19

Pollution levels in India Dataset, from 2015 - 2020, with a focus on January 2019 - July 2020.
- Obtained from https://www.kaggle.com/rohanrao/air-quality-data-in-india

Country populations, updated for 2020.
- Obtained from: https://www.kaggle.com/tanuprabhu/population-by-country-2020

**Question:**
What are a few effects and relationships between countries going under lockdown vs ones that did not go on lockdown?

**Working definitions:**
Strict lockdown: Stay-at-home orders and total movement control (unless it is an emergency)
Moderate/mild lockdown: Some sort of restrictive measure on human-human interaction across different families.
No Lockdown: Did not actively conduct a lockdown protocol where they insisted on people staying in their residences at all times unless necessary. (They may have done other things but no lockdown protocol)



**Part 1 - The effect of lockdown policy on infection rate:**
A part of our project looked at how lockdown levels affected the COVID-19 infection rate. As usual, the first step was to visualize the data. Here, we used the time series plots to show the fluctuations in cases over time. The plots did not give a lot of insight. Next, we conceptualized a measure for the degree of exposure or risk of infection for each country. One can think of this as a measure of the total number of active and closed cases, but this number alone does not paint the full picture as larger countries tend to have more COVID-19 cases. Hence, we divided the values by the country populations. But there is still work to do. These values will be very small because country populations are large, so finally, we take the negative log (base 10) of the values to get a variable we named the Risk Index (RI) for a country.
We obtained RI values for countries with minimal, intermediate, and strict lockdown policies, and ran an ANOVA test for these samples. We rejected the null hypothesis as our F-statistic was greater than 1. Since our result was significant, we went ahead and did our post hoc test, and found that all pair-wise comparisons were not significant. Hence, with the data we had, we can infer that the lockdown policy affected the infection rate. We won’t say, with confidence, what this effect was, as it was beyond the means of the data we had and our method.

**Part 2 - COVID-19 mortality numbers:**
            In this part of the Project 2 data files were utilized. The first consisted of a variety of COVID-19 related data and the other is of the current populations of all nations of the world. The data spanned from 2020-01-22 to 2020-07-27, and for the file with many variables the mortality numbers were solely analyzed. The question that was being analyzed was whether there is a difference between the percentage of the population of a country that died from COVID-19 for a country that went under full lockdown, intermediate lockdown, or no lockdown at all. The purpose of a lockdown is to reduce the fatality toll of this disease, so it is important to see whether the countries that have made the sacrifices involved with locking down fared better than those that did less or nothing at all. The economies of many of these countries collapsed, many small businesses were shut down, countless people lost their jobs, but it was all for a good cause – to save lives. There was the saying everyone heard: “stay home, save lives”, and the purpose of this project is to see if staying home had that effect compared to countries which didn’t. This is of course not all encompassing of whether or not lockdown is effective or not, but it will show whether the ratio of Covid deaths to the entire population (essentially the percentage of deaths from covid) countries that went or didn’t go under lockdown experience and how that compares. In my Analysis I found that the mean ratio of Covid Mortality:Population was higher for the countries that went under strict lockdown, than those that didn’t. The Direct order of most % of death of the population by covid was in this order (from highest to lowest): 1. Countries that went under strict lockdown, 2. Countries that went under moderate lockdown, and countries that went under no lockdown. The exact numbers were: Strict (0.0170630), Moderate (0.0153158), and None (0.01078008) -- as you can see the number goes down with the strictness of the lockdown.

**Part 3 - Pollution levels before and after lockdown:**
The third part of the project was concerned with pollution as it relates to the emergence of lockdown policies that came into effect in many countries around the world. An article written by Ellis-Petersen et al for The Guardian, titled “’It’s positively alpine!’: Disbelief in big cities as air pollution falls”, asserts that Delhi is one of many capitals around the world that is “enjoying improved air quality since restrictions were introduced due to the coronavirus”. But is it this effect truly being observed due to the pandemic or is the improved air quality the result of annual fluctuations in emissions? We set out to examine this question through the lens of India, as the pollution data for this country is meticulously documented and widely available without an application process to obtain it. The analysis of the pollution levels in India was done through graphing mean AQI levels for five different states in India over the period of two years, from 2019-01-01 to 2020-07-01, as that was the time frame with the most consistent data availability and it also allowed for a clear side-by-side comparison of the AQI levels. The results were unclear, as the graphs showed states that did, in fact, enjoy lower pollution levels, yet other states suffered higher pollution levels than in 2019 during the same time period. No conclusions can be drawn from the analysis.

**List of factors:**
Effect of lockdown on infection rate
Percentage of whole country population that died (How many people died)
Change in Pollution Level

**List of countries, sorted according to lockdown stringency:**

_Went Under Strict Lockdown_

* India
* Singapore
* Italy
* New Zealand
* South Africa
* Netherlands

_Went Under Moderate/Mild Lockdown_

* Canada
* Poland
* Australia
* The UK
* Malaysia
* Czech Republic

_Didn’t Go Under Lockdown_

* Sweden
* Japan
* South Korea
* Taiwan
* Tajikistan
* Brazil
