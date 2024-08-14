The Nutrient Balance Calculation Service (NBCS) aims to provide a backend calculation service for Farm Management Information Systems (FMIS). The service is intended to introduce a centrally maintained and Switzerland-wide standardised calculation methodology for the SuisseBilanz (SuiBi) and to align the current calculation with the latest scientific findings.

The different functionalities of the calculation service can be called up by the FMIS via specific Rest API endpoints. 
The functionalities of the NBCS are the following:
1. Calculate a planning balance 
2. Calculate a control balance 
3. Retrieve master data for calculation input
4. Retrieve digiFLUX-core data for calculation input
5. Validate input data for calculation with transaction data from digiFLUX-core
6. Save results of control balance in digiFLUX-core
7. Change status of saved control balance in digiFLUX-core
8. View calculation results of saved control balance in digiFLUX-core

# Main architectural properties
NBCS persists only of a backend layer. There is neither a frontend nor a database layer allowing FMIS to provide frontend solutions for customers. Subsequently NBCS does not store any calculation results. However, dontrol balances can be transmitted from NBCS to the digiFLUX-core service via API-endpoint, in order to be persisted. 




# Calculate a Planning Balance
A planning balance can be calculated with both calculation methods "Extended Balance" (ExBi) and SuiBi. 

## 1. The Difference between ExBi & SuiBi

While SuiBi corresponds to the calculation methodology, which is relevant to enforcement, ExBi corresponds to the full nutrient accumulation calculation, which is not relevant to enforcement. Thus ExBi methodology can only be used to calculate a planning balance. SuiBi methodology is simplyfied by fixing certain constants and using default input values. The proof of SuiBi makes it possible to check whether parts of the requirements of the Proof of Ecological Performance (PEP) are fulfilled and thus whether the associated direct payments to the farms are released or not. 

**Important:**

This document does not define the mandatory SuiBi inputs which are specified by the Ordinance on direct payments. This document solely describes the functions of the NBCS, its API-endpoints and the required request body arrays, objects and fields which are necessary for the correct funtionality. 


## 2. Request Structure 

The main structure of a planning balance request depicts the calculation process and is divided into the following main objects:

**Main JSON Object Structure**

```yaml
{
    "nutrientCycle": {
        "animalStock": [{
        "storage": {
        "fieldSpreading": {
        "lifetimePerformance": {
        "farmManureTrading": {
        "fodder": {
        "fieldCultivation": {
        "generateReport": "boolean"
    },
    "additionalModules": {
        "impex": [{
        "linearCorrection": {
    }
}
```
The request is divided in `nutrientCycle` and `additionalModules`. While the objects of `nutrientCycle `calculate the main part of the Nutrient Cycle (NC), `additionalModules` can be used for an upstream "Import/Export Balance" (IMPEX) and Linear Correction (LC) calculation. IMPEX and LC results can subsequently used for `nutrientCycle` calculations, as described in the Chapter [`nutrientCycle.animalStock`](#nutrientCycleanimalStock).

### `nutrientCycle`
The nutrient cycle shows the cycle of nutrients inside and outside a farm. With regard to the subsequent nutrient balance (ExBi & SuiBi), the number of nutrients produced and reused within the farm is analysed, taking numerous factors into account. Nutrients are generally balanced per farm. 

**Object Structure Description**

|     name                                                       |        type |     description                                                                                                                                                               |     ExBi required |     SuiBi required |     dependency    |
|----------------------------------------------------------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|--------------------|-------------------|
|     [`animalStock`](#nutrientCycleanimalStock)                 |     array   |     Animal livestock   properties. For each animal an object inside the array `animalStock` needs to   exist. Array can be left empty if business has no animal livestock.    |     no            |     no             |     none          |
|     [`storage`](#nutrientCyclestorage)                         |     object  |     Manure and slurry storage   properties Object can be left empty if business has no manure or slurry   storage.                                                            |     no            |     no             |     none          |
|     [`fieldSpreading`](#nutrientCyclefieldSpreading)           |     object  |     Field spreading and   application of farm manure, recycling and mineral fertiliser properties.   Object can be left empty if business has no specific spreading measures. |     no            |     no             |     none          |
|     [`lifetimePerformance`](#nutrientCyclelifetimePerformance) |     object  |     Lifetime Performance   properties of `animalStock`. Object can be left empty if `animalStock` has no   specific Lifetime Performance measurement.                         |     no            |     no             |     none          |
|     [`farmManureTrading`](#nutrientCyclefarmManureTrading)     |     object  |     Manure and slurry trading   information Object can be left empty if business has no manure or slurry   trading.                                                           |     no            |     no             |     none          |

Based on the number of animals present, their duration of stay on the farm including absences NBCS calculates for each `animalCategoryPRIF` the entirely excreted total nitrogen (NTOT) and the amount of soluble nitrogen (NLOS) as well as the nutrients phosphorus pentoxide (P2O5), potassium oxide (K2O5) and magnesium (MG). Ammonia Emission (NH3) is calculated based on the inputs of `nutrientCycle.animalStock.formOfDetention`, `nutrientCycle.storage` and `nutrientCycle.fieldSpreading` The input of emission modifying factors (EMF) for the correction of the calculated nitrogen and NH3 emissions are optional. The following objects in `nutrientCycle` have optional input fields correcting nutrients by EMF:

* [`nutrientCycle.animalStock.formOfDetention.stall`](#nutrientCycleanimalStockformOfDetentionstall)
* [`nutrientCycle.animalStock.feeding`](#nutrientCycleanimalStockfeeding)
* `nutrientCycle.storage.manurePit`
* `nutrientCycle.storage.slurryTank`
* `nutrientCycle.fieldSpreading.slurry`
* `nutrientCycle.fieldSpreading.manure`
* `nutrientCycle.lifetimePerformance`

#### `nutrientCycle.animalStock`
The array `animalStock` inside `nutrientCycle ` is needed to percieve informaiton regarding general information of animal livestock, form of animal detention and feeding, and also provides the connecting point between `additionalModules `and `nutrientCycle`.

**JSON Object Structure**

```yaml
        "animalStock": [{
                "order": "string",
                "animalCategoryPRIF": "id",
                "livestockReportViaAnimalTracingOriginal": {
                    "quantityTotal": 0,
                    "surveyFarmDetails": {
                        "quantity": 0,
                        "durationSum": 0
                    }
                },
                "livestockReportedViaAnimalTracingFinal": {
                    "quantityTotal": 0,
                    "surveyFarmDetails": {
                        "quantity": 0,
                        "durationSum": 0
                    }
                },
                "selfReportedLivestock": {
                    "averageQuantity": 0,
                    "durationSum": 0
                },
                "daysAbsent": 0,
                "utilisation": "id",
                "formOfDetention": {
                    "hasGrazing": "boolean",
                    "pasture": {
                        "days": 0,
                        "hoursPerDay": 0
                    },
                    "stall": {
                        "stableSystem": "String",
                        "stableCapacity": 0,
                        "stableVentilationType": "id",
                        "stableAirPurificaiton": "id",
                        "hasStableDeepLitter": "boolean",
                        "hasStableManureBeltDrying ": "boolean",
                        "stableManureRemovalFrequency": "id",
                        "stableWaterSupply": "id",
                        "hasStableManureAndSlurryProduction": "boolean",
                        "hasStableFeedingStationElevated": "boolean",
                        "hasStableFloorSlopedUrineDrainage": "boolean",
                        "hasYard": "boolean",
                        "yardFeeding": "id",
                        "yardFloorType": "id",
                        "yardDays": 0,
                        "yardHoursPerDay": 0
                    }
                },
                "impexLinearCorrectionDerivedExcretion": [{
                        "quantity": 0,
                        "substance": "NTOT"
                    }
                ],
                "hasImpexDerivedExcretion": "boolean",
                "hasLinearCorrectionDerivedExcretion": "boolean",
                "feeding": {
                    "fodderConsumption": 0,
                    "concentratedFeedStuffConsumption": 0,
                    "winterFeeding": {
                        "feedingRoutine": [{
                                "feedstuffProductType": "string",
                                "quantityTotal": 0
                            }
                        ],
                        "dailyConcentratedFeedStuff": {
                            "quantity": 0
                        }
                    },
                    "summerFeeding": {
                        "feedingRoutine": [{
                                "feedstuffProductType": "string",
                                "quantityTotal": 0
                            }
                        ],
                        "dailyConcentratedFeedStuff": {
                            "quantity": 0
                        }
                    },
                    "linearCorrection": {
                        "phaseFeedingType": "id",
                        "dailyCrudeProteinIntake": [{
                                "phaseFeedingNumber": "id",
                                "quantity": 0
                            }
                        ],
                        "dailyFoodEnergyIntake": {
                            "quantity": 0
                        }
                    }
                }
            }
        ]
```

**Object Structure Description**

Objects and arrays are linked with their respective structure description

|     name                                                                                                          |     type          |     description                                                                                                                                                                                                                                                                               |     ExBi required |     SuiBi required |     dependency                                                                               |
|-------------------------------------------------------------------------------------------------------------------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|--------------------|----------------------------------------------------------------------------------------------|
|     `order`                                                                                                       |     string        |     Order of the animal.   Helps to identify animal in result set. No limitations in terminology.                                                                                                                                                                                             |     no            |     no             |     none                                                                                     |
|     `animalCategoryPRIF`                                                                                          |     number(id)    |     PRIF-animal categories   correspond to all listed animal categories according to the Suisse-Bilanz   guidelines. The nutrient content in Ntot, P2O5, Mg and K2O per animal   category is based on the PRIF. The proportion of NLOS according to the   Agrammon technical parameter model. |     yes           |     yes            |     none                                                                                     |
|     [`livestockReportViaAnimalTracingOriginal`](#nutrientCycleanimalStocklivestockReportViaAnimalTracingOriginal) |     object        |     Information on animal   stock data according to animal tracing. Mandatory if   `livestockReportViaAnimalTracingFinal` and `selfReportedLivestock` are empty                                                                                                                               |     conditionally |     conditionally  |     `livestockReportedViaAnimalTracingFinal`      `selfReportedLivestock`                    |
|     [`livestockReportedViaAnimalTracingFinal`](#nutrientCycleanimalStocklivestockReportedViaAnimalTracingFinal)   |     object        |     Information on animal   stock according to animal tracing and cantonal correction. Mandatory if   `livestockReportViaAnimalTracingOriginal` and `selfReportedLivestock` are   empty                                                                                                       |     conditionally |     conditionally  |     `livestockReportViaAnimalTracingOriginal`      `selfReportedLivestock`                   |
|     [`selfReportedLivestock`](#nutrientCycleanimalStockselfReportedLivestock)                                     |        object     |     Self declared information   on animal stock. Mandatory if `livestockReportViaAnimalTracingOriginal` and   `livestockReportViaAnimalTracingOriginal` are empty                                                                                                                             |     conditionally |     conditionally  |     `livestockReportViaAnimalTracingOriginal`      `livestockReportViaAnimalTracingOriginal` |
| `daysAbsent`                                                                                                      | number(float)     | Temporarily absent animals from   the specific animal group on the entire farm. E.g. retired cattle. Summering   has already been taken into account.                                                                                                                                         | yes               | yes                | none                                                                                         |
| `utilisation`                                                                                                     |        number(id) | Form of utilisation of   `animalCategoryPRIF`                                                                                                                                                                                                                                                 | yes               | yes                | none                                                                                         |
| [`formOfDetention`](#nutrientCycleanimalStockformOfDetention)                                                     |     object        | Information regarding animal   detention                                                                                                                                                                                                                                                      | yes               | yes                | none                                                                                         |
| `hasImpexDerivedExcretion`                                                                                        | boolean           | Has to be set "true"   when nutrient accumulation for animal is derived from `impex` in   `additionalModules`. Can only be set as true if same `animalCategoryPRIF` is   used for calculation of IMPEX `balanceLowerBound`                                                                    | no                | no                 | `additionalModules.impex.balanceLowerBound`                                                  |
| `hasLinearCorrectionDerivedExcretion`                                                                             | boolean           | Has to be set "true"   when nutrient accumulation for animal is derived from `linearCorrection` in   additionalModules. Can only be set as true if same `animalCategoryPRIF` is   used for `linearCorrection` calculation.                                                                    | no                | no                 | `additionalModules.linearCorrection.balanceLowerBoun`                                        |
| [`feeding`](#nutrientCycleanimalStockfeeding)                                                                     | object            | Feeding information of   `animalCategoryPRIF`.                                                                                                                                                                                                                                                | no                | no                 | none                                                                                         |

##### `nutrientCycle.animalStock.livestockReportViaAnimalTracingOriginal`

**Object Structure Description**

|     name       |        type       |     description                                                                                              |     ExBi required |     SuiBi required |     dependency    |
|----------------|-------------------|--------------------------------------------------------------------------------------------------------------|-------------------|--------------------|-------------------|
|     `quantity` |     number(float) |     Number of   `animalCategoryPRIF` relevant for the calculation of the NB according to   animal tracing.   |     yes           |     yes            |     none          |
| `durationSum`  |        number(id) | Number of `animalCategoryPRIF`   in days relevant for the calculation of the NB according to animal tracing. |     yes           |     yes            |     none          |

##### `nutrientCycle.animalStock.livestockReportedViaAnimalTracingFinal`

**Object Structure Description**

|     name       |     type          |     description                                                                                                                                  |     ExBi required |     SuiBi required |     dependency    |
|----------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|--------------------|-------------------|
|     `quantity` |     number(float) |     Number of   `animalCategoryPRIF` relevant for the calculation of the NB according to   animal tracing and after cantonal correction.         |     yes           |     yes            |     none          |
| `durationSum`  |     number(id)    | Number of   `animalCategoryPRIF`  in days relevant   for the calculation of the NB according to animal tracing and after cantonal   correction.  |     yes           |     yes            |     none          |

##### `nutrientCycle.animalStock.selfReportedLivestock`

**Object Structure Description**

|     name              |        type       |     description                                                                                               |     ExBi required |     SuiBi required |     dependency    |
|-----------------------|-------------------|---------------------------------------------------------------------------------------------------------------|-------------------|--------------------|-------------------|
|     `averageQuantity` |     number(float) |     Total number of animals   per `animalCategoryPRIF` of all animal categories self declared.                |     yes           |     yes            |     none          |
| `durationSum`         |        number(id) | Total stay per   `animalCategoryPRIF` and year on the farm in days for all animal categories   self declared. |     yes           |     yes            |     none          |

##### `nutrientCycle.animalStock.formOfDetention`

**Object Structure Description**

Objects and arrays are linked with their respective structure description

|     name                                                     |     type    |     description                                                                                                                         |     ExBi required |     SuiBi required |     dependency                                          |
|--------------------------------------------------------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------|-------------------|--------------------|---------------------------------------------------------|
| `hasGrazing`                                                 |     boolean | Set 'true' if   `animalCategoryPRIF` has grazing (freerange or stay on pasture)                                                         |     no            |     no             |     none                                                |
| [`pasture`](#nutrientCycleanimalStockformOfDetentionpasture) | object      | Object for quantitative input   for `animalCategoryPRIF` during pasture stay. Dependend on   `animalCategoryPRIF` if input allowed.     |     no            |     no             | `animalCategoryPRIF`                                    |
| [`stall`](#nutrientCycleanimalStockformOfDetentionstall)     | object      | Object housing input for   `animalCategoryPRIF`. Dependend on `hasGrazing` in combimation with   `animalCategoryPRIF` if input allowed. |     no            |     no             | `animalCategoryPRIF` in   combination with `hasGrazing` |

##### `nutrientCycle.animalStock.formOfDetention.pasture`

**Object Structure Description**

|     name      |        type   |     description                                                                                                                                    |     ExBi required |     SuiBi required |     dependency      |
|---------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|--------------------|---------------------|
| `days`        | number(float) | Number of days per year spent on   pasture per `animalCategoryPRIF`. Cannot be empty, when hasGrazing is set   "true". Exceptions described below. |     no            |     no             |     `hasGrazing`    |
| `hoursPerDay` | number(float) | Hours per day spent on pasture   per `animalCategoryPRIF`. Cannot be empty, when hasGrazing is set   "true". Exceptions described below.           | no                | no                 | `hasGrazing`        |

**Exceptions for ExBi:**
* For `animalCategoryPRIF` belonging to 'zoologicalAnimal' Pigs
** If `hasGrazing`:true then `days` must be 365 and `hoursPerDay` must be 24
* For `animalCategoryPRIF` belonging to 'zoologicalAnimal' Poultry
** If `hasGrazing`:true then `days` and `hoursPerDay` must be empty, as values will be determinated automatically

**Exceptions for SuiBi:**
* For `animalCategoryPRIF` belonging to 'zoologicalAnimal' Pigs or Poultry
** If `hasGrazing`:true then `days` and `hoursPerDay` must be empty, as values will be determinated automatically

##### `nutrientCycle.animalStock.formOfDetention.stall`

The following objects in nutrientCycle have optional input fields correcting nutrients by EMF:

##### `nutrientCycle.animalStock.feeding`

The following objects in nutrientCycle have optional input fields correcting nutrients by EMF:

# Difference between Planning Balance and Control Balance

There are two different endpoints for calculating a planning balance and a control balance. The calculation methodology is made up of nutrient production and a nutrient requirement calculation. The nutrient production is calculated from the animal excrement via the farmyard manure cascade according to the Agramon model, the supply and removal of manure and the nitrogen utilisation rate of the recycled, mineral and farmyard manure produced on the pasture or applied to the field. The nutrient requirement, which is calculated using the basic forage balance and information on the basic forage, arable and specialised areas, is compared with the amount produced.


