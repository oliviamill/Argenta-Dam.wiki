Web Page Outline
a.	current problem(s), 
b.	stakeholder objectives, 
c.	stakeholder’s type(s) of water uses, available data on stakeholder water demands in the basin,
d.	and results of an institutional analysis,
e.	the proposed management alternative, and
f.	quantitative metric(s) to be used to evaluate the extent to which a management alternative meets Conjunctive use will balance the effects of environmental/recreational impacts with objectives of water supply/storage
g.	model results, 
h.	tradeoffs among quantitative metrics and stakeholder objectives,
i.	major findings
j.	management recommendations

Still needs work

The final webpage must include electronic copies of model input data, modeling files, and results so that the reader can replicate the work done. The final webpage must synthesize all the work done on the project for the semester.

# Evaluating Methods to Improve Reliability of Big Cottonwood Creek Water Supply

## Current Problems and Stakeholder Objectives
Salt Lake City Department of Public Utilities, a stakeholder in the Jordan River basin, aims to maintain an adequate supply of high quality drinking water to citizens. The City sources water from surface water, groundwater, and water rights through the MWDSLS (Salt Lake City Department of Public Utilities, 2009). Maintaining high water quality requires environmental protections, management, and restoration. Salt Lake City Department of Public Utilities “provides culinary water to over 326,000 residential customers, and serves nearly 92,000 connections within Salt Lake City, Cottonwood Heights, Holladay, Millcreek Township, and portions of Murray, Midvale, and South Salt Lake, a service area of 135 square miles". Included in the customer base are an international airport, two universities, numerous hospitals, public schools, and over 1400 acres of irrigated public parks and golf courses” (SLC Public Utility, 2009). 

The City is also concerned with water quality, and maintains a goal of achieving excellent to superior water quality (Bear West, 1999). The City prioritizes water quality over multiple uses of the watershed (Bear West, 1999). The Public Utilities Water Rights and Watershed Purchase Fund, established in 1989, is used to purchase land to protect the watershed (Bear West, 1999). The Fund is supported by a $0.25 customer surcharge on monthly water bills, and generates approximately $250,000 annually (Bear West, 1999). 

Additional concerns include impacts of global climate change on water supply (SLC Public Utilities, 2009). The 2014 SLC Water Conservation Master Plan describes one hypothetical climate change scenario, and we plan to expand on this to see how warming may impact stream flow (Figure 1). 

![Figure 1: SLC Public Utilities, 2009](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%201.png)

Figure 1: SLC Public Utilities, 2009
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%201.png

### Current Water Use
The average use per capita in Utah is about 270 gallons per day (gpcd) (Bear West, 1999). The most significant use is outdoor irrigation. In Salt Lake City, 49% of water use goes to lawn watering (Bear West, 1999), or about 132 gpcd. Residential water use is the largest single category, followed by commercial and industrial, institutional, and city accounts (Figure 2). 

![Figure 2: Comparison of water use trends in Salt Lake City. Salt Lake City Department of Public Utilities, 2009](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%202.png  )

Figure 2: Comparison of water use trends in Salt Lake City. Salt Lake City Department of Public Utilities, 2009
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%202.png 

Data on stakeholder water demands in the basin 
Salt Lake City Department of Public Utilities presents the following water use data and demand projections in the 2009 Water Conservation Master Plan (Table 1): 

Table 1: Salt Lake City Department of Public Utilities, 2009
![Table 1: Salt Lake City Department of Public Utilities, 2009  ](https://github.com/oliviamill/Argenta-Dam/blob/master/Table%201.png)

 https://github.com/oliviamill/Argenta-Dam/blob/master/Table%201.png

Salt Lake City has a conservation goal of reducing per capita water use by 25% from use in 2000 by 2050. The 2014 Salt Lake City Water Conservation Plan presents demand projections developed for the Major Conveyance Study with and without water conservation efforts (Table 2 and 3): 

Table 2: Salt Lake City Department of Public Utilities, 2009
![Table 2: Salt Lake City Department of Public Utilities, 2009  ](https://github.com/oliviamill/Argenta-Dam/blob/master/Table%202.png)

https://github.com/oliviamill/Argenta-Dam/blob/master/Table%202.png

Table 3: Salt Lake City Department of Public Utilities, 2009
![Table 3: Salt Lake City Department of Public Utilities, 2009  ](https://github.com/oliviamill/Argenta-Dam/blob/master/Table%203.png)

https://github.com/oliviamill/Argenta-Dam/blob/master/Table%203.png

For this particular study the demand was based off of the urban water demand in Salt Lake City. In order to quantify this a value, 285,000 people were used in the demand for “Annual Activity Level” along with an ‘Annual Water Use Rate’ of 100 cubic meters for a base year of 1980. In order to project this number into the future and over the years of our analysis, a growth rate of 1.2% was given to the population. These demand numbers can be seen below in Figure 3.

![Figure 3: Demand data used in WEAP model.]( https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%203.png ) 

Figure 3: Demand data used in WEAP model.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%203.png


## Study Area
To meet future demand, the City plans to develop new wells, additional surface water sources, wastewater reuse, and Utah Lake system water (Salt Lake City Department of Public Utilities, 2009, Bowen, Collins & Associates, 2007). To expand surface water supplies, the City is investigating in development of water treatment facilities to treat water from Mill Creek Canyon or other surface water sources, which are estimated to provide an additional 3,300 ac-ft during dry years and 3,967 ac-ft during average water years (Salt Lake City Department of Public Utilities, 2009). For this project, we investigated methods to improve water supply from Big Cottonwood Creek as it supplies approximately 25% of the municipal water for Salt Lake City (Salt Lake County, 2009).

Big Cottonwood Canyon contains 50 square miles of drainage area (Bear West, 1999). The upper basin creeks of the canyon and two reservoirs (Lake Mary and Twin Lakes) form the headwaters of Big Cottonwood Creek. Big Cottonwood Canyon is a popular recreation area with two ski resorts, cross country skiing facilities, back country skiing and hiking trails, camping and picnicking, and full and part time residencies. The US Forest Service manages a majority of the land in Big Cottonwood Canyon (78%), followed by private parties (20%), Salt Lake City (1%) and Salt Lake County (<1%) (Bear West, 1999). 

The projected average yield (based on historic flow records, available storage, and available treatment capacity) of the Big Cottonwood Water Treatment Plant, located at the base of Big Cottonwood Canyon, is 26,050 ac-ft/year, and in a dry year it is 18,182 ac/ft (Bowen, Collins & Associates, 2007). Big Cottonwood Creek has an annual water yield of 51,238 ac-ft, the highest of the seven major Wasatch Mountain Creeks from City Creek south through Little Cottonwood Creek (Bear West, 1999). 

For use in our study, the stream flow values from Big Cottonwood creek were acquired from a monitoring site on the creek as it enters Big Cottonwood Canyon (Site 10168499). Due to the lack of information provided, discharge rates were only available up until 1991, thus our projects data focuses on the time period of 1985 to 1991 (water years). These discharge rates can be seen below in Figure 4.
 
![Figure 4: Flows in Big Cottonwood Creek used for WEAP model.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%204.JPG )

Figure 4: Flows in Big Cottonwood Creek used for WEAP model.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%204.JPG

## Climate Change
To assess the effects of climate change on our system we used sensitivity values determined by the Mountain Accord that directly relate to decreases in streamflow within Big Cottonwood Creek based on increases in temperature (Mountain Accord, 2014). For this study our group chose to analyze the effects of global warming based on a warming of 1 degree and 3 degrees F and their related decreases in stream flows seen in Figure 5 below.
 
![Figure 5. Sensitivity as Percentage Change in Flow per Degree Fahrenheit Increase for City Creek, Parleys Creek, Big Cottonwood Creek, and the Four Creeks Combined (Mountain Accord, 2014)](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%205.png)
Figure 5. Sensitivity as Percentage Change in Flow per Degree Fahrenheit Increase for City Creek, Parleys Creek, Big Cottonwood Creek, and the Four Creeks Combined (Mountain Accord, 2014)  https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%205.png

## Management Alternatives
Three management alternatives related to Big Cottonwood Creek were evaluated for reliability of meeting the water demand of Salt Lake City and cost: 1) the proposed Argenta Dam, surface storage tanks, and aquifer storage and recovery.  Alternatives were evaluated based on several metrics: improved reliability and cost. 

### Argenta Dam
The Argenta Dam, recommended by the 1928 Water Advisory Board to develop a firm stored water supply for Salt Lake City, was proposed to store 12,000 ac-ft of water (Hooton, 1999). The reservoir would have been located about 11 miles up from the mouth of Big Cottonwood Canyon, and would store water from 26 square miles of watershed ranging from 7,200 to 11,500 ft. At the time, the dam was estimated to cost $2.3 million. The City estimated that the dam would provide water for an additional 80,000 people. The proposed dam would have stood 220 ft above the creek bed and 67 feet below the creek bed. The dam would have been 67 ft thick at the base, 47 ft thick at the creek bed, and 8 ft thick at the top. The resulting reservoir would have stretched 1.5 miles up Big Cottonwood Canyon, causing relocation of the road (Hooton, 1999). 

Ultimately a bond election was held but despite the efforts of the city, the bond was overwhelmingly defeated with claims to the lack of water needed to fill the dam as well as claims of the project being too costly (Hooton, 1999). Because this dam was proposed in 1928, these oppositions may not be the same today with water supply becoming a more imminent threat. The idea of resurrecting the Argenta Dam plan and representing its presence in WEAP is shown in Figure 6. 

![Figure 6. WEAP model of Argenta Dam on Big Cottonwood Creek.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%206.png ) 

Figure 6. WEAP model of Argenta Dam on Big Cottonwood Creek. https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%206.png

The dam was modeled by placing a reservoir node on Big Cottonwood Creek. The reservoir data was modeled after the original plans for the Argenta Dam. Due to the lack of physical and operational data for the historic dam, the new dam was modeled to operate similarly to other reservoirs within the area. The physical data of the Argenta Dam built in WEAP can be seen in Table x, where the elevation curve is used to model the evaporation from the surface of the reservoir. The amount of evaporation varies monthly and therefore monthly evaporation rates seen in Table 4 were used. These values are were taken from the Bureau of Reclamation and are representative of a location similar to Salt Lake City.

Table 4: Physical data of Argenta Dam and evaporation rates for reservoir surface
![Table 4: Physical data of Argenta Dam and evaporation rates for reservoir surface  ](https://github.com/oliviamill/Argenta-Dam/blob/master/Table%204.png)

https://github.com/oliviamill/Argenta-Dam/blob/master/Table%204.png

Like the physical properties of the reservoir, the dam’s operational data were modeled after Little Dell and Mountain Dell Reservoirs which are located near the Argenta Dam site. The operations of a reservoir manage when water is released, stored, spilled and how much space is left for flood prevention. The data used is based on the height of four zones on the dams surface which can be seen in Figure 7. The data used for the new reservoir can be found above in Table 4. To test different operational scenarios the dam was tested using buffer coefficients ranging from .5 to 1. This is a measure of how fast the water within the buffer zone is depleted to meet demand. A higher coefficient (1) allows the reservoir to empty all water within the buffer zone to meet demands, where a lower coefficient (0.5) limits the amount of water released in order to preserve water within the buffer zone.

![Figure 7. Operational data used in reservoir construction.]( https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%207.png )

Figure 7. Operational data used in reservoir construction.  https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%207.png

### Surface Storage Tanks
Surface water storage tanks were considered as a means to increase the capacity of the Salt Lake County water distribution system as an alternative to the traditional means of reservoir storage as with Argenta in Big Cottonwood Creek Canyon.  Tanks are commonly used within water distribution systems to provide a consistent delivery of water for the fluctuating of a daily demand.  Although untreated water can be stored in surface water tanks they are more suitable for treated water storage that is connected directly to the distribution system after the treatment plant.  One of the primary considerations of water tank storage is to meet the demand for disaster or fire protection.  Water storage at the volume of the Argenta Reservoir would not be feasible with storage tanks to provide a level of reliability during seasonal low creek flow periods.  As a result of the cost of the estimated 782 tanks 200 feet in diameter and the required real estate surface water tanks were dismissed as a potential proposal. 

### Aquifer storage and recovery (ASR)
ASR is a water storage technique that involves increasing the volume of water entering a groundwater reservoir through a variety of methods including injection wells, canals, or sprinkler systems, and later extracting stored water for use. Benefits of ASR include minimal land use and reduced evaporative water loss. The Salt Lake valley is an appropriate site for ASR due to its supply of high quality surface water from the Wasatch Mountains, permeable aquifer containing high quality water, and existing infrastructure for groundwater extraction and use. The major additional infrastructure necessary include a conveyance system to deliver water from Big Cottonwood Creek to an injection well.  Uncertainties associated with ASR include the effects of injecting large volumes of water subsurface, particularly adjacent to the Wasatch Fault, recovery efficiency of additional water, and environmental effects of reduced stream flow. 

ASR was represented in WEAP as shown in Figure 8. Artificial groundwater recharge was modeled by adding a groundwater node and a transmission link to the demand site and changing the groundwater outflow from Big Cottonwood Creek (5-25%). All of the groundwater was available for extraction at any time (no storage occurred).  First, the effects of different recharge volumes on stream flow, water supply, and reliability were compared. The effects of reduced stream flows due to increased temperatures (1 and 3⁰F) were observed on the best scenario (25% of stream flow to groundwater). 

![Figure 8. WEAP model of ASR of Big Cottonwood Creek water.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%208.JPG  )

Figure 8. WEAP model of ASR of Big Cottonwood Creek water.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%208.JPG 

### Conjunctive Use 
Conjunctive use is the coordinated management of both surface and groundwater resources in order to produce a greater yield than the sum of the separate components (Coe, 1989). In this particular application the combined use of both aquifer storage recharge and surface water storage were modeled in order to increase the yield, reliability of supply and general efficiency of the system. By combining the these two management alternatives, we determined that a smaller reservoir could be built in place of the original Argents Dam, which would reduce costs, lessen the environmental impacts and drop evaporation losses. It was determined that for this model, a reservoir approximately half the size of the original Argenta Dam would be used and named Little Argenta Dam. The physical and operational data as well as the WEAP schematic can be seen below in Table 5 and Figure 9, respectively. Because of the scenario tests done on both the reservoir and ASR separately, a buffer coefficient of 1 and 25% streamflow to groundwater were used for the analysis.

Table 5: Physical data of Little Argenta Dam

![Table 5: Physical data of Little Argenta Dam ]( https://github.com/oliviamill/Argenta-Dam/blob/master/Table%205.png)
 
https://github.com/oliviamill/Argenta-Dam/blob/master/Table%205.png
 
![Figure 9. WEAP model of Conjunctive Use in Big Cottonwood Creek.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%209.png )

Figure 9. WEAP model of Conjunctive Use in Big Cottonwood Creek.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%209.png

## Institutional Analysis
Salt Lake City Public Utilities has partnerships with surrounding local, state, and federal land and water management agencies. They take a broad perspective in maintaining water quantity and quality. The City considers watershed protection as a significant component of maintaining high water quality. There are also multiple efforts to promote water conservation through education. To increase water supply, the City must balance multiple methods including conservation, and developing new supplies. One opportunity to further promote water conservation could be revising water use rates.
The Argenta Dam may provide additional water for a growing population. However, concerns about environmental degradation, impact on transportation and recreation in Big Cottonwood Canyon, and cost need to be considered. Additionally, expansion of the Big Cottonwood Water Treatment Plan and associated costs may need to be considered. Surface storage tanks may reduce evaporative loss, however, they require a large area to store water, and they can be expensive to purchase and maintain. The geologic conditions in the Salt Lake Valley are conducive to ASR, which would reduce evaporative losses that a reservoir would face. Further, the City already relies on groundwater wells to supply water. However, maintaining groundwater quality in the Salt Lake aquifer may be challenging as the population grows. A balance of these alternatives, or conjunctive use, may be the best option as it provides multiple storage capabilities which may have benefits to one another. An example would be the ability to pump water when no water is available in a storage reservoir.

## Model results
The water supply requirement for Salt Lake City increases over time as the population increases and water use remains constant as shown in Figure 10. As the supply requirement increases, so does the need to improve water supply. The results of analysis of three different management scenarios are presented below. 

![Figure 10. Supply Requirement over time used in WEAP modeling.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2010.JPG ) 

Figure 10. Supply Requirement over time used in WEAP modeling.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2010.JPG

### Argenta Dam
Reservoir Buffer Coefficient Scenarios:
As mentioned earlier in the report the Big Cottonwood System was analyzed with the installation of the Argenta Dam using WEAP. In order to select the optimal operational vales for the reservoir the system was modeled using five different buffer coefficients. These coefficients are responsible for limiting the amount of water released in the buffer zone to meet demand. The five buffer coefficients that were tested were 1, 0.8, 0.75, 0.6 and 0.5. As seen in the unmet demand results below (Figure 11), it was not immediately clear by the graphs which coefficient provided the best results as each fluctuated monthly and yearly. It was apparent that the addition of the reservoir on Big Cottonwood Creek reduced the unmet demand on the system as can be seen by the “No Reservoir” line being well above all of the dam scenarios in both the average monthly and yearly results.
 
![Figure 11. Unmet demand on an annual (a) and monthly (b) basis for different reservoir operating scenarios. ]( https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2011.JPG )

Figure 11. Unmet demand on an annual (a) and monthly (b) basis for different reservoir operating scenarios.
 https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2011.JPG
 

In order to determine the best operational values the site reliability was determined for each coefficient using WEAP and can be seen in Figure 12. By analyzing the reliability it was apparent that both the 1 and 0.8 buffer coefficient provided over 64 percent reliability, well above the reliability of the system without a reservoir which was just over 30 percent.. For the remainder of the reservoir tests a buffer coefficient of 1 was used, meaning all of the water was released from the buffer zone to meet downstream demand, as it created the highest reliability for the system.

![Figure 12. Reliability of different reservoir release scenarios.]( https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2012.JPG )

Figure 12. Reliability of different reservoir release scenarios.
 https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2012.JPG

 
Climate Change Scenarios: As mentioned earlier in the report each of the management alternatives were modeled to show the results of climate change. Based on the study conducted by the Mountain Accord, reduced stream flows in Big Cottonwood Creek were calculated based on average increases in the air temperature. With these reduced flows applied to the WEAP model, the Big Cottonwood Creek system with the addition of Argenta Dam produced the following reliability results (Figure 13). With climate change resulting in a 1 degree increase in air temperature the system does not become less reliable but does result in a higher amount of unmet demand as seen in Figure 14. With a 3 degree increase the system drops from 64 percent to 62 percent and results in even more unmet yearly demand. These results can be expected as less flows would most likely result in less reliability of a system to meet water demands. 

![Figure 13. Effect of temperature increase on reliability (Reference refers to reservoir operating with a buffer coefficient of 1).](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2013.JPG )

Figure 13. Effect of temperature increase on reliability (Reference refers to reservoir operating with a buffer coefficient of 1).
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2013.JPG

![Figure 14. Annual unmet water demand for different climate scenarios.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2014.JPG ) 

Figure 14. Annual unmet water demand for different climate scenarios.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2014.JPG

Based on these results it can be determined that the addition of the Argenta Dam would both increase the reliability of the system as well as reduce the amount of unmet demand. Table 6 below shows the total unmet demand of the system over this time period. The amounts may be alarmingly high and this may be due to the fact that the system was analyzed with Big Cottonwood Creek being the only source trying to meet the urban water demand for Salt Lake City. This may be ambitious for the demand but the results clearly show that the addition of a reservoir would increase the reliability and reduce unmet demands. This does not take into consideration of the negative impact that the reservoir may have on the land, recreation etc. which will be discussed later.

Table 6. Total unmet demand for different scenarios between October 1984 and September 1991.

![Table 6. Total unmet demand for different scenarios between October 1984 and September 1991.]( https://github.com/oliviamill/Argenta-Dam/blob/master/Table%206.JPG)

https://github.com/oliviamill/Argenta-Dam/blob/master/Table%206.JPG


### Artificial Recharge
Recharge Volume Scenarios:
Increasing the volume of water artificially recharged reduces the stream flow (Figure 15). Greater volumes of water used for artificial recharge leads to greater reductions in stream flow. These reductions can have environmental implications. However, the state of Utah has not set minimum flow requirement for Big Cottonwood Creek, or any other tributaries to the Jordan River (Salt Lake County, 2009). The Stairs Gulch Hydroelectric Project is required, by Article 401 of the Federal Energy Regulatory Commission (FERC) license, to maintain a minimum flow of 4.0 cfs (3,573,937 m3/year) in the bypassed reach of Big Cottonwood Creek. No pumping scenario reduces annual flow that low. 

![Figure 15. Comparison of stream flow with different volumes of water used for artificial recharge.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2015.JPG ) 

Figure 15. Comparison of stream flow with different volumes of water used for artificial recharge.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2015.JPG

Increasing recharge volume reduces unmet demand on an annual and monthly basis (Figure 16). The monthly unmet demand is lowest in the summer months because water has been taken from wetter parts of the year and saved for use during the dry summer periods. 

![Figure 16: Unmet demand on an annual (a) and monthly (b) basis for different artificial recharge scenarios.]( https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2016_2.JPG )

Figure 16: Unmet demand on an annual (a) and monthly (b) basis for different artificial recharge scenarios.
 https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2016_2.JPG


Artificial recharge improves the reliability of the water supply to Salt Lake City (Figure 17). Larger volumes of water artificially recharged have greater reliability. 

![Figure 17: Reliability of different ASR scenarios.]( https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2017.JPG )

Figure 17: Reliability of different ASR scenarios.
 https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2017.JPG


To meet water demand best, 25% of the stream flow should be artificially recharged for use in drier periods. This scenario reduces unmet demand the most on an annual and monthly basis, improves reliability the most, and does not reduce flows to the FERC limit determined for the Stairs Gulch Hydroelectric Project. 

Climate Change Scenarios:
The effect of reduced stream flow, due to increased temperature, on water supply reliability and unmet demand were assessed for the best ASR scenario, shown in Figure 18 (25% of stream flow used for ASR). Similar to the reservoir results, the results of air temperature warming of 1 degree and 3 degrees slightly decreases reliability of the system.

![Figure 18. Effect of temperature increase on reliability with ASR (25% of stream flow to groundwater).](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2018_b.JPG  )

Figure 18. Effect of temperature increase on reliability with ASR (25% of stream flow to groundwater).
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2018_b.JPG 

Similarly to the reliability, the unmet demand was also affected by temperature changes. Both the 1 degree and 3 degrees of warming and ASR (25% of stream flow to groundwater) resulted in slight decreases in the reliability of the system (Table 7). 

![Figure 19. Unmet water demand for different scenarios over the study period.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2019_b.JPG  )

Figure 19. Unmet water demand for different scenarios over the study period.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2019_b.JPG 

Table 7. Total unmet demand for different scenarios between October 1984 and September 1991.
![Table 7. Total unmet demand for different scenarios between October 1984 and September 1991. ](https://github.com/oliviamill/Argenta-Dam/blob/master/Table%207_b.JPG)

https://github.com/oliviamill/Argenta-Dam/blob/master/Table%207_b.JPG

### Conjunctive Use
In order to try and improve the yield and reliability, reduce the unmet demand and negative environmental and physical effects of a large reservoir we tested the system by implementing conjunctive use. This was done combining both surface water storage and groundwater recharge with a reservoir half the size of the proposed Argenta Dam (Buffer Coefficient=1) and by taking 25% of the stream flow in Big Cottonwood Creek and using it for aquifer recharge. The WEAP model was run using this conjunctive use as well as each water storage method separately. The results shown below in Figure 21 clearly show the benefit of Conjunctive us as there is a large reduction in yearly and monthly unmet demand. 
 
![Figure 20: Unmet demand on an annual (a) and monthly (b) basis for conjunctive use.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2020.JPG )

Figure 20: Unmet demand on an annual (a) and monthly (b) basis for conjunctive use.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2020.JPG

Beyond looking at the unmet demands the conjunctive use of the smaller Agenta Dam along with the groundwater recharge increased the systems reliability to 95 percent as seen in Figure 21. This result was quite impressive seeing that the model was set up to meet the entire urban water demand for Salt Lake City, and this creek alone is close to meeting the demand with conjunctive use.

![Figure 21: Reliability of conjunctive use.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2021.JPG  )

Figure 21: Reliability of conjunctive use.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2021.JPG 

Climate Change Scenarios:
Like both of the separate storage alternatives before it, conjunctive use was analyzed based on the effects of climate change. Just as the results of the previous scenarios, the system saw a slight decrease in both the 1 and 3 degree warming, with additional unmet demands due to these reduced flows (Figures 22 & 23).

![Figure 22. Effect of temperature increase on reliability with conjunctive use.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2022.JPG )

Figure 22. Effect of temperature increase on reliability with conjunctive use.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2022.JPG

![Figure 23. Monthly unmet water demand for different scenarios.](https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2023.JPG  )

Figure 23. Monthly unmet water demand for different scenarios.
https://github.com/oliviamill/Argenta-Dam/blob/master/Figure%2023.JPG 

To further the support that conjunctive use provides the best results for the system, Table 8 clearly shows the reduction of unmet demand by using both surface storage as well as groundwater recharge. The total unmet demand over the time period for the system is reduced by more than 10 times compared to using each storage type separately. 

Table 8. Total unmet demand for different scenarios between October 1984 and September 1991.

![Table 8. Total unmet demand for different scenarios between October 1984 and September 1991. ](https://github.com/oliviamill/Argenta-Dam/blob/master/Table%208.JPG)
https://github.com/oliviamill/Argenta-Dam/blob/master/Table%208.JPG




## Tradeoffs among quantitative metrics and stakeholder objectives
The scenario that reduces unmet demand and improves reliability the most, while keeping costs low is injecting 25% of streamflow to ASR and constructing a small reservoir. However, this is more expensive than using ASR alone as the cost of water from a reservoir is much higher than the cost of water from ASR. A comparison of the best scenarios under current climate is shown in Table 9, and costs of a reservoir, surface storage tanks, and ASR is shown in table 10.  The next best scenario is diverting 25% of the streamflow to groundwater without a reservoir. This scenario has lower costs than the conjunctive use scenario, although the unmet demand increases by 20,833,683 m3 (over the 6 year period) and reliability decreases by 24%. The third most effective scenario is to build a reservoir with a buffer coefficient of 1. However, this is a more costly option than ASR alone, and has greater unmet demand and lower reliability. 

Table 9. Comparison of unmet demand and reliability of the best scenarios of each management alternative. 

![Table 9. Comparison of unmet demand and reliability of the best scenarios of each management alternative.  ](https://github.com/oliviamill/Argenta-Dam/blob/master/Table%209.JPG)
https://github.com/oliviamill/Argenta-Dam/blob/master/Table%209.JPG



Table 10. Cost comparison of a reservoir, above ground storage tanks, and aquifer recharge. 

![Table 10. Cost comparison of a reservoir, above ground storage tanks, and aquifer recharge.  ](https://github.com/oliviamill/Argenta-Dam/blob/master/Table%2010.JPG)
https://github.com/oliviamill/Argenta-Dam/blob/master/Table%2010.JPG


## Major findings
Salt Lake City has a significant challenge in the future to meet the growing water demand, and to deal with the effects of climate change. However, structural changes, in addition to non-structural changes not addressed in this study, are available to improve water supply. Further, based on this modeling effort, climate change may improve water supply under certain scenarios (1 degree of warming). 

While WEAP has capabilities to model groundwater use, it may not be the ideal software for modeling ASR. There does not seem to be a way to observe storage over time with the scenarios developed. 

## Management recommendations
This study compared three structural management alternatives to improve water supply from, Big Cottonwood Canyon. Based on the reduced unmet demand, improved reliability, and relatively modest cost, we recommend a conjunctive use strategy involving a small reservoir and ASR. This will improve reliability from 33% to 95%, and reduce unmet demand, as from 90 million m3 to 1.3 million m3. The cost increase above ASR alone is worth the improved reliability and reduced unmet demand. This system will respond positively to small temperature increases associated with climate change as well. 

The reservoir should have a buffer coefficient of 1, and the ASR system should use 25% of the Big Cottonwood Creek Stream water. This solution reduces the impacts of a larger reservoir on transportation, the environment, and recreation in Big Cottonwood Canyon, while still achieving a greater water supply. Further investigation of the broader impacts is necessary. ASR has the benefit of reduced evaporative loss of water, and requires little infrastructure. As Salt Lake City already relies on groundwater for some of its water supply, ASR could be easily integrated into the current system. 


## References
Bear West, 1999.Salt Lake City Watershed Management Plan. http://www.townofalta.com/pdf/SLC_Watershed_Management_Plan.pdf

Bowen, Collins & Associates, 2007. Salt Lake County Demand and Supply Study. http://utahwater.net/wp-content/uploads/2008/02/1-salt-lake-city-projected-average-2010-production-existing-151172-acre-feet-with-future-source-168994-acre-feet-73760-af-of-preferred-right-in-mwdsl.pdf

Coe, Jack J., 1989. Conjunctive Use-Advantages, Constraints, and Examples. PDF. http://www.engr.usu.edu/cee/faculty/derosenberg/classes/cee5460/Coe-1989-ConjunctiveUseAdsConstraintsExamples.pdf 

Hooton, LeRoy, W. 1999. Argenta: The Dam That Wasn’t. http://www.slcdocs.com/utilities/NewsEvents/news1999/news091399.html 

Loucks, D.P., van Beek, E., 2005. Water Resources Systems Planning and Management: An Introduction to Methods, Models, and Applications, UNESCO Publishing. 

Mountain Accord. 2014. Existing Conditions & Future Trendlines of the Environment System: System Group Recommendation. PDF. http://mountainaccord.com/wp-content/uploads/2015/06/MA_Env_Existing_Conditions_Future_Trends_FINAL.pdf 

Salt Lake City Department of Public Utilities, 2009. Water Conservation Master Plan. http://www.slcdocs.com/utilities/PDF%20Files/2009%20Water%20Conservation%20Master%20Plan%20-%2011-03-2009.pdf 

Salt Lake County, 2009. Salt Lake Countywide Watershed – Water Quality Stewardship Plan. http://slco.org/watershed/pdf/WaQSPinstreamflows080803.pdf 
# 