The Nutrient Balance Calculation Service (NBCS) aims to provide a backend calculation service for Farm Management Information Systems (FMIS). The service is intended to introduce a centrally maintained and Switzerland-wide standardised calculation methodology for the SuisseBilanz (SuiBi) and to align the current calculation with the latest scientific findings.

The different functionalities of the calculation service can be called up by the FMIS via specific Rest API endpoints. 
The functionalities of the NBCS are the following:
1. Calculate a planning balance ("Extended Balance" & SuiBi)
2. Calculate a control balance ("Extended Balance" & SuiBi)
3. Retrieve master data for calculation input
4. Retrieve digiFLUX-core data for calculation input
5. Validate input data for calculation with transaction data from digiFLUX-core
6. Save results of control balance in digiFLUX-core
7. Change status of saved control balance in digiFLUX-core
8. View calculation results of saved control balance in digiFLUX-core

# Difference between planning balance and control balance

There are two different endpoints for calculating a planning balance and a control balance. The calculation methodology is made up of nutrient production and a nutrient requirement calculation. The nutrient production is calculated from the animal excrement via the farmyard manure cascade according to the Agramon model, the supply and removal of manure and the nitrogen utilisation rate of the recycled, mineral and farmyard manure produced on the pasture or applied to the field. The nutrient requirement, which is calculated using the basic forage balance and information on the basic forage, arable and specialised areas, is compared with the amount produced.

A distinction is also made between the "Extended Balance" and the SuiBi. The SuiBi corresponds to the calculation methodology, which is relevant to enforcement, while the "Extended Balance" corresponds to the full nutrient accumulation calculation, which is not relevant to enforcement. SuiBi is simplyfied by fixing certain constants and using default input values.  
