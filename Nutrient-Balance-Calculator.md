![](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/df41dd8e95ef1e5e121e41d3d6e123cb7aa12779/resources/underconstruction.svg)  
_Please note, this page is under construction_

The Nutrient Balance Calculation Service (NBCS) aims to provide a backend calculation service for Farm Management Information Systems (FMIS). The service is intended to introduce a centrally maintained and Switzerland-wide standardised calculation methodology for the SuisseBilanz (SuiBi) and to align the current calculation with the latest scientific findings.

The different functionalities of the calculation service can be called up by the FMIS via specific Rest API endpoints. 
The functionalities of the NBCS are the following:
1. [Calculate a Planning Balance](#1-Calculate-a-Planning-Balance)
2. [Calculate a Control balance](#2-Calculate-a-Control-Balance)
3. [Retrieve master data for calculation input](#Retrieve-master-data-for-calculation-input)
4. Retrieve digiFLUX-core data for calculation input
5. Validate input data for calculation with transaction data from digiFLUX-core
6. Save results of control balance in digiFLUX-core
7. Change status of saved control balance in digiFLUX-core
8. View calculation results of saved control balance in digiFLUX-core

# Conventions and Terminology

## Naming Convention of API-Body

### eCH compliance

If attributes of API-request and response body JSON-sctructure are defined in Swiss eCH-data standard, both terminology and object structure origin from the following eCH standards:

[1. Hofdaten und Anwendung Betriebsmittel](https://www.ech.ch/sites/default/files/imce/eCH-Dossier/eCH-Dossier_PDF_Publikationen/Hauptdokument/STAN_d_DEF_2024-03-08_eCH-0262_V1.0.0_Datenstandard_Agrardaten_Hofdaten.pdf)

[2. Betriebsmittel](https://www.ech.ch/sites/default/files/imce/eCH-Dossier/eCH-Dossier_PDF_Publikationen/Hauptdokument/STAN_d_DEF_2024-02_07_eCH-0263_V1.0.0_Datenstandard_Agrardaten_Betriebsmittel.pdf)

[3. Flächen und Kulturen](https://www.ech.ch/sites/default/files/imce/eCH-Dossier/eCH-Dossier_PDF_Publikationen/Hauptdokument/STAN_d_DEF_2024-02_07_eCH-0265_V1.0.0_Datenstandard_Agrardaten_Fl%C3%A4chenKulturen.pdf)

[4. Nutztierhaltung](https://www.ech.ch/sites/default/files/imce/eCH-Dossier/eCH-Dossier_PDF_Publikationen/Hauptdokument/STAN_d_DEF_2024-05-06_eCH-0266_V1.0.0_Datenstandard_Agrardaten_Nutztierhaltung_%C3%84nderungen.pdf)

### NBCS specific Naming Convention
1. Flags in JSON-request and response body are characterized by an auxillary verb such as "has" or "is"
2. Percentage input or output variables are characterized by the words "proportion", "content" or defined by a `unit` entry

## Terminology of Explanations

**Terminology for Input Description**

| term        | meaning                                                                                                   |
|-------------|-----------------------------------------------------------------------------------------------------------|
| mandatory   | Input is mandatory if object body is not empty. If input is not given an   error is generated.            |
| optional    | Input is optional if object body is not empty. If input is not given no   error is generated.             |
| forbidden   | Input is not allowed and will generate error if declared.                                                 |
| conditional | In certain conditions input is mandatory or forbidden. If conditions are   not met an error is generated. |
| dependency  | Input possibility depends on input of other items.  If conditions are not met an error is   generated.    |

# Main architectural properties
NBCS persists only of a backend layer. There is neither a frontend nor a database layer allowing FMIS to provide frontend solutions for customers. Subsequently NBCS does not store any calculation results. However, dontrol balances can be transmitted from NBCS to the digiFLUX-core service via API-endpoint, in order to be persisted. 

# 1. Calculate a Planning Balance
A planning balance can be calculated with both calculation methods "Extended Balance" (ExBi) and SuiBi. 

## The Difference between ExBi & SuiBi

While SuiBi corresponds to the calculation methodology, which is relevant to enforcement, ExBi corresponds to the full nutrient accumulation calculation, which is not relevant to enforcement. Thus ExBi methodology can only be used to calculate a planning balance. SuiBi methodology is simplyfied by fixing certain constants and using default input values. The proof of SuiBi makes it possible to check whether parts of the requirements of the Proof of Ecological Performance (PEP) are fulfilled and thus whether the associated direct payments to the farms are released or not. 

**Important:**

This document does not define the mandatory SuiBi inputs which are specified by the Ordinance on direct payments. This document solely describes the functions of the NBCS, its API-endpoints and the required request body arrays, objects and fields which are necessary for the correct funtionality. 

## Request Structure 

### General request logic

Transmitted input fields determine not only the constants which are chosen for the nutrient balance calculation but also the methodology being used for different calculation steps. Several input fields are specific for `animalCategoryPRIF` and `stableSystem`. Depending on which `animalCategoryPRIF` and `stableSystem` are chosen, different constants are chosen and alternative calculation steps will be carried out. Errors do only appear, for fields where conditions for dependency are not met or fields which are forbidden. Fields which are methodolocially not relevant for a certain `animalCategoryPRIF` or a certain `stableSystem` are simply ignored by the NBCS-

e.g. ExBi
> For `stableSystem` of the `zoologicalAnimal` bovine an input for the field `stableManureRemovalFrequency` does technically make no sense, as `stableManureRemovalFrequency` is only methodologically relevant for `stableSystem` of the `zoologicalAnimal` poultry. <u>No error occurs, the field is simply ignored.</u>

> For `stableSystem` of the `zoologicalAnimal` bovine `hasStableDeepLitter` and `hasStableManureAndSlurryProduction` are both set to true. Both fields are methodologically relevant for `stableSystem` of the `zoologicalAnimal` bovine but can not be both true as the calculation method does not allow it. <u>An error occurs.</u>

### Master Data for Input

Request input types string(code) and number(id) correspond to a defined selection of master data. Every input possibility for master data can be requested from the NBCS by GET-Request. For explanations how to retrieve master data see [Retrieve master data for calculation input](#Retrieve-master-data-for-calculation-input).

### Main JSON Object Structure (Collapsed)

The main structure of a planning balance request depicts the calculation process and is divided into the following main objects:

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
        "generateReport": true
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

| name                                                       | type    | description                                                                                                                                                               | ExBi      | SuiBi    | dependency |
|------------------------------------------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|----------|------------|
| [`animalStock`](#nutrientCycleanimalStock)                 | array   | Animal livestock properties. For   each animal an object inside the array `animalStock` needs to exist. Array   can be left empty if business has no animal livestock.    | optional  | optional | none       |
| [`storage`](#nutrientCyclestorage)                         | object  | Manure and slurry storage   properties Object can be left empty if business has no manure or slurry   storage.                                                            | optional  | optional | none       |
| [`fieldSpreading`](#nutrientCyclefieldSpreading)           | object  | Field spreading and application   of farm manure, recycling and mineral fertiliser properties. Object can be   left empty if business has no specific spreading measures. | optional  | optional | none       |
| [`lifetimePerformance`](#nutrientCyclelifetimePerformance) | object  | Lifetime Performance properties   of `animalStock`. Object can be left empty if `animalStock` has no specific   Lifetime Performance measurement.                         | optional  | optional | none       |
| [`farmManureTrading`](#nutrientCyclefarmManureTrading)     | object  | Manure and slurry trading   information Object can be left empty if business has no manure or slurry   trading.                                                           | optional  | optional | none       |
| [`fieldCultivation`](#nutrientCyclefieldCultivation)       | object  | Plant Cultivation information   Object can be left empty if business has no plant cultivations.                                                                           | optional  | optional | none       |
| `generateReport`                                           | boolean | When set to TRUE PDF-report for   SuisseBilanz Results is generated.                                                                                                      | forbidden | optional | none       |

Based on the number of animals present, their duration of stay on the farm including absences NBCS calculates for each `animalCategoryPRIF` the entirely excreted total nitrogen (NTOT) and the amount of soluble nitrogen (NLOS) as well as the nutrients phosphorus pentoxide (P2O5), potassium oxide (K2O5) and magnesium (MG). Ammonia Emission (NH3) is calculated based on the inputs of `nutrientCycle.animalStock.formOfDetention`, `nutrientCycle.storage` and `nutrientCycle.fieldSpreading` The input of emission modifying factors (EMF) for the correction of the calculated nitrogen and NH3 emissions are optional for ExBi. 

The following objects in `nutrientCycle` have optional input fields correcting nutrients by EMF:

* [`nutrientCycle.animalStock.formOfDetention.stall`](#nutrientCycleanimalStockformOfDetentionstall)
* [`nutrientCycle.animalStock.feeding`](#nutrientCycleanimalStockfeeding)
* [`nutrientCycle.storage.manurePit`](#nutrientCyclestoragemanurePit)
* [`nutrientCycle.storage.slurryTank`](#nutrientCyclestorageslurryTank)
* [`nutrientCycle.fieldSpreading.slurry`](#nutrientCyclefieldSpreadingslurry)
* [`nutrientCycle.fieldSpreading.manure`](#nutrientCyclefieldSpreadingmanure)
* [`nutrientCycle.lifetimePerformance`](#nutrientCyclelifetimePerformance)

#### `nutrientCycle.animalStock`
The array `animalStock` inside `nutrientCycle ` is needed to percieve informaiton regarding general information of animal livestock, form of animal detention and feeding, and also provides the connecting point between `additionalModules `and `nutrientCycle`. For each `animalCategoryPRIF` one `animalStock` object has to be declared. Information regarding form of detention such as grazing and housing have to be declared for each `animalCategoryPRIF` separately.

**JSON Object Structure**

```yaml
        "animalStock": [{
                "order": "string",
                "animalCategoryPRIF": 0,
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
                "utilisation": 0,
                "formOfDetention": {
                    "hasGrazing": true,
                    "pasture": {
                        "days": 0,
                        "hoursPerDay": 0
                    },
                    "stall": {
                        "stableSystem": "string",
                        "stableCapacity": 0,
                        "stableVentilationType": 0,
                        "stableAirPurificaiton": 0,
                        "hasStableDeepLitter": true,
                        "hasStableManureBeltDrying ": true,
                        "stableManureRemovalFrequency": 0,
                        "stableWaterSupply": 0,
                        "hasStableManureAndSlurryProduction": true,
                        "hasStableFeedingStationElevated": true,
                        "hasStableFloorSlopedUrineDrainage": true,
                        "hasYard": true,
                        "yardFeeding": 0,
                        "yardFloorType": 0,
                        "yardDays": 0,
                        "yardHoursPerDay": 0
                    }
                },
                "impexLinearCorrectionDerivedExcretion": [{
                        "quantity": 0,
                        "substance": "string"
                    }
                ],
                "hasImpexDerivedExcretion": true,
                "hasLinearCorrectionDerivedExcretion": true,
                "feeding": {
                    "fodderConsumption": 0,
                    "concentratedFeedstuffConsumption": 0,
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
                    }
                }
            }
        ]
```

**Object Structure Description**

Objects and arrays are linked with their respective structure description

| name                                                                                                          | type          | description                                                                                                                                                                                                                                                                               | ExBi        | SuiBi       | dependency                                                                               |
|---------------------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|------------------------------------------------------------------------------------------|
| `order`                                                                                                       | string        | Order of the animal. Helps to   identify animal in result set. No limitations in terminology.                                                                                                                                                                                             | optional    | optional    | none                                                                                     |
| `animalCategoryPRIF`                                                                                          | number(id)    | PRIF-animal categories   correspond to all listed animal categories according to the Suisse-Bilanz   guidelines. The nutrient content in Ntot, P2O5, Mg and K2O per animal   category is based on the PRIF. The proportion of NLOS according to the   Agrammon technical parameter model. | mandatory   | mandatory   | none                                                                                     |
| [`livestockReportViaAnimalTracingOriginal`](#nutrientCycleanimalStocklivestockReportViaAnimalTracingOriginal) | object        | Information on animal stock data   according to animal tracing. Mandatory if   `livestockReportViaAnimalTracingFinal` and `selfReportedLivestock` are empty                                                                                                                               | conditional | conditional | `livestockReportedViaAnimalTracingFinal`      `selfReportedLivestock`                    |
| [`livestockReportedViaAnimalTracingFinal`](#nutrientCycleanimalStocklivestockReportedViaAnimalTracingFinal)   | object        | Information on animal stock   according to animal tracing and cantonal correction. Mandatory if   `livestockReportViaAnimalTracingOriginal` and `selfReportedLivestock` are   empty                                                                                                       | conditional | conditional | `livestockReportViaAnimalTracingOriginal`      `selfReportedLivestock`                   |
| [`selfReportedLivestock`](#nutrientCycleanimalStockselfReportedLivestock)                                     | object        | Self declared information on   animal stock. Mandatory if `livestockReportViaAnimalTracingOriginal` and   `livestockReportViaAnimalTracingOriginal` are empty                                                                                                                             | conditional | conditional | `livestockReportViaAnimalTracingOriginal`      `livestockReportViaAnimalTracingOriginal` |
| `daysAbsent`                                                                                                  | number(float) | Temporarily absent animals from   the specific animal group on the entire farm. E.g. retired cattle. Summering   has already been taken into account.                                                                                                                                     | mandatory   | mandatory   | none                                                                                     |
| `utilisation`                                                                                                 | number(id)    | Form of utilisation of   `animalCategoryPRIF`                                                                                                                                                                                                                                             | mandatory   | mandatory   | none                                                                                     |
| [`formOfDetention`](#nutrientCycleanimalStockformOfDetention)                                                 | object        | Information regarding animal   detention                                                                                                                                                                                                                                                  | mandatory   | mandatory   | none                                                                                     |
| `hasImpexDerivedExcretion`                                                                                    | boolean       | Has to be set "true"   when nutrient accumulation for animal is derived from `impex` in   `additionalModules`. Can only be set as true if same `animalCategoryPRIF` is   used for calculation of IMPEX `balanceLowerBound`                                                                | optional    | optional    | `additionalModules.impex.balanceLowerBound`                                              |
| `hasLinearCorrectionDerivedExcretion`                                                                         | boolean       | Has to be set "true"   when nutrient accumulation for animal is derived from `linearCorrection` in   additionalModules. Can only be set as true if same `animalCategoryPRIF` is   used for `linearCorrection` calculation.                                                                | optional    | optional    | `additionalModules.linearCorrection.balanceLowerBoun`                                    |
| [`feeding`](#nutrientCycleanimalStockfeeding)                                                                 | object        | Feeding information of   `animalCategoryPRIF`.                                                                                                                                                                                                                                            | optional    | optional    | none                                                                                     |

##### `nutrientCycle.animalStock.livestockReportViaAnimalTracingOriginal`

**Object Structure Description**

| name          | type          | description                                                                                                  | ExBi      | SuiBi     | dependency |
|---------------|---------------|--------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `quantity`    | number(float) | Number of `animalCategoryPRIF` according to animal tracing.         | mandatory | mandatory | none       |
| `durationSum` | number(id)    | Number of `animalCategoryPRIF`   in days according to animal tracing. | mandatory | mandatory | none       |

##### `nutrientCycle.animalStock.livestockReportedViaAnimalTracingFinal`

**Object Structure Description**

| name          | type          | description                                                                                                                                      | ExBi      | SuiBi     | dependency |
|---------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `quantity`    | number(float) | Number of `animalCategoryPRIF`   according to animal tracing and after   cantonal correction.             | mandatory | mandatory | none       |
| `durationSum` | number(id)    | Number of   `animalCategoryPRIF`  in days according to animal tracing and after cantonal   correction.  | mandatory | mandatory | none       |

##### `nutrientCycle.animalStock.selfReportedLivestock`

**Object Structure Description**

| name              | type          | description                                                                                                   | ExBi      | SuiBi     | dependency |
|-------------------|---------------|---------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `averageQuantity` | number(float) | Total number of animals per   `animalCategoryPRIF` of all animal categories self declared.                    | mandatory | mandatory | none       |
| `durationSum`     | number(id)    | Total stay per   `animalCategoryPRIF` and year on the farm in days for all animal categories   self declared. | mandatory | mandatory | none       |

##### `nutrientCycle.animalStock.formOfDetention`

**Object Structure Description**

Objects and arrays are linked with their respective structure description

| name                                                         | type    | description                                                                                                                             | ExBi| SuiBi | dependency                                              |
|--------------------------------------------------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------|---------------|----------------|---------------------------------------------------------|
| `hasGrazing`                                                 | boolean | Set 'true' if   `animalCategoryPRIF` has grazing (freerange or stay on pasture)                                                         | optional      | optional       | none                                                    |
| [`pasture`](#nutrientCycleanimalStockformOfDetentionpasture) | object  | Object for quantitative input   for `animalCategoryPRIF` during pasture stay. Dependend on   `animalCategoryPRIF` if input allowed.     | optional      | optional       | `animalCategoryPRIF`                                    |
| [`stall`](#nutrientCycleanimalStockformOfDetentionstall)     | object  | Object housing input for   `animalCategoryPRIF`. Dependend on `hasGrazing` in combimation with   `animalCategoryPRIF` if input allowed. | optional      | optional       | `animalCategoryPRIF` in   combination with `hasGrazing` |

**Exceptions for ExBi and Suibi:**
`stall`
* For `animalCategoryPRIF` belonging to `zoologicalAnimal` Pigs with `hasGrazin` is set "true":
> * Object `stall` must be empty.

##### `nutrientCycle.animalStock.formOfDetention.pasture`

**Object Structure Description**

| name          | type          | description                                                                                                                                        | ExBi        | SuiBi       | dependency                        |
|---------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|-----------------------------------|
| `days`        | number(float) | Number of days per year spent on   pasture per `animalCategoryPRIF`. Cannot be empty, when hasGrazing is set   "true". Exceptions described below. | conditional | conditional | `hasGrazing` `animalCategoryPRIF` |
| `hoursPerDay` | number(float) | Hours per day spent on pasture   per `animalCategoryPRIF`. Cannot be empty, when hasGrazing is set   "true". Exceptions described below.           | conditional | conditional | `hasGrazing` `animalCategoryPRIF` |

**Exceptions for ExBi:**
`days` & `hoursPerDay`
* For `animalCategoryPRIF` belonging to `zoologicalAnimal` Pigs:
> * If `hasGrazing`:true then `days` must be 365 and `hoursPerDay` must be 24
* For `animalCategoryPRIF` belonging to `zoologicalAnimal` Poultry:
> * If `hasGrazing`:true then `days` and `hoursPerDay` must be empty, as values will be determinated automatically

**Exceptions for SuiBi:**
`hoursPerDay`
* For `animalCategoryPRIF` belonging to 'zoologicalAnimal' Pigs or Poultry:
> * If `hasGrazing`:true then `days` and `hoursPerDay` must be empty, as values will be determinated automatically

##### `nutrientCycle.animalStock.formOfDetention.stall`

**Object Structure Description**

| name                                 | type          | description                                                                                                                                                                                                                       | ExBi        | SuiBi       | dependency                                            |
|--------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|-------------------------------------------------------|
| `stableSystem`                       | string(code)  | The housing system determing the   emission factor in the barn. Housing system must be permitted for the   `animalCategoryPRIF`.                                                                                                  | mandatory   | mandatory   | `animalCategoryPRIF`                                  |
| `stableCapacity`                     | number(float) | Maximum number of animal places   in `stableSystem`. The number of animal places in `stableSystem` is greater   than the stock if, for example, additional animal places are available of a   future expansion of `stableSystem`. | mandatory   | forbidden   | none                                                  |
| `stableVentilationType`              | number(id)    | NH3-Emission-modifying air   ventilation for `stableSystem`. Only permitted for certain `stableSystem`.                                                                                                                           | optional    | forbidden   | `stableSystem`                                        |
| `stableAirPurification`              | number(id)    | NH3-Emission-modifying exhaust   air purifiers for `stableSystem`. Only permitted for certain   `stableSystem`.                                                                                                                   | optional    | conditional | `stableSystem`                                        |
| `hasStableDeepLitter`                | boolean       | If `stableSystem` has spreaded   straw or sawdust material in indoor booths. Only permitted for certain   `stableSystem`. Can only be set to "true" when  `hasStableManureAndSlurryProduction` is   empty or set to "false"       | conditional | conditional | `stableSystem`   `hasStableManureAndSlurryProduction` |
| `hasStableManureBeltDrying`          | boolean       | If `stableSystem` has manure   drying system where manure falls down on the underlying belt. Only permitted   for certain `stableSystem`.                                                                                         | optional    | optional    | `stableSystem`                                        |
| `stableManureRemovalFrequency`       | number(id)    | NH3-Emission-modifying manure   removal intervals for `stableSystem`. Only permitted for certain   `stableSystem`.                                                                                                                | optional    | forbidden   | `stableSystem`                                        |
| `stableWaterSupply`                  | number(id)    | NH3-Emission-modifying watering   system for `stableSystem`. Only permitted for certain `stableSystem`.                                                                                                                           | optional    | forbidden   | `stableSystem`                                        |
| `hasStableManureAndSlurryProduction` | boolean       | If `stableSystem` produces both,   slurry and manure. Only permitted for certain `stableSystem`. Can only be set   to "true" when    `hasStableDeepLitter` is empty or set to "false"                                             | conditional | conditional | `stableSystem`   `hasStableDeepLitter`                |
| `hasStableFeedingStationElevated`    | boolean       | If `stableSystem` has   NH3-Emission-modifying feeding level increased to the walkway. Only permitted   for certain `stableSystem`.                                                                                                | optional    | forbidden   | `stableSystem`                                        |
| `hasStableFeedingStationElevated`    | boolean       | If `stableSystem` has   NH3-Emission-modifying feeding level increased to the walkway. Only permitted   for certain `stableSystem`.                                                                                                | optional    | forbidden   | `stableSystem`                                        |
| `hasStableFloorSlopedUrineDrainage`  | boolean       | If `stableSystem` has   NH3-Emission-modifying cross slope and urine drainage. Only permitted for   certain `stableSystem`.                                                                                                        | optional    | forbidden   | `stableSystem`                                        |
| `hasYard`                            | boolean       | If `stableSystem` has exercise   yard. Only permitted for certain `stableSystem`.                                                                                                                                                  | optional    | forbidden   | `stableSystem`                                        |
| `yardFeeding`                        | number(id)    | Type of forage feeding in the   exercise yard. Only permitted for certain `stableSystem` and when `hasYard`   is set "true".                                                                                                      | conditional | forbidden   | `stableSystem` `hasYard`                              |
| `yardDays`                           | number(float) | Access time in days per year to   the exercise yard. Mandatory when `hasYard` is set "true" otherwise   not permitted.                                                                                                            | conditional | conditional | `stableSystem` `hasYard`                              |
| `yardHoursPerDay`                    | number(float) | Access time in hours per day to   the exercise yard. Only permitted for certain `stableSystem` and when   `hasYard` is set "true".                                                                                                | conditional | forbidden   | `stableSystem` `hasYard`                              |

**Exceptions for SuiBi:**

`hasStableDeepLitter`
* For `stableSystem` belonging to `zoologicalAnimal` Pigs:
> * `hasStableDeepLitter` set to "true" is not allowed

`stableAirPurification`
* For `stableSystem` belonging to `zoologicalAnimal` Pigs or Poultry:
> * Input for `stableAirPurification` is mandatory


##### `nutrientCycle.animalStock.feeding`

**Object Structure Description**

| name                                                             | type          | description                                                                                                                     | ExBi     | SuiBi     | dependency           |
|------------------------------------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------|----------|-----------|----------------------|
| `fodderConsumption`                                              | number(float) | Consumed fodder in kilograms per   declared `animalCategoryPRIF` unit. Only allowed for specific   `animalCategoryPRIF`                | optional | optional  | `animalCategoryPRIF` |
| `concentratedFeedstuffConsumption`                               | number(float) | Totally consumed concentraded   Feedstuff in kilograms  per `animalCategoryPRIF`. Only allowed for specific   `animalCategoryPRIF`      | optional | optional  | `animalCategoryPRIF` |
| [`winterFeeding`](#nutrientCycleanimalStockfeedingwinterFeeding) | object        | Information regarding feeding   hatibs during winter per `animalCategoryPRIF`. Only allowed for specific   `animalCategoryPRIF` | optional | forbidden | `animalCategoryPRIF` |
| [`summerFeeding`](#nutrientCycleanimalStockfeedingsummerFeeding) | object        | Information regarding feeding   hatibs during summer per `animalCategoryPRIF`. Only allowed for specific   `animalCategoryPRIF` | optional | forbidden | `animalCategoryPRIF` |

##### `nutrientCycle.animalStock.feeding.winterFeeding`

| name                                                                                                    | type   | description                                                                                    | ExBi     | SuiBi     | dependency |
|---------------------------------------------------------------------------------------------------------|--------|------------------------------------------------------------------------------------------------|----------|-----------|------------|
| [`feedingRoutine`](#nutrientCycleanimalStockfeedingwinterFeedingfeedingRoutine)                         | array  | Information regarding product   type and amount of feedstuff per `animalCategoryPRIF`.         | optional | forbidden | none       |
| [`dailyConcentratedFeedStuff`](#nutrientCycleanimalStockfeedingwinterFeedingdailyConcentratedFeedStuff) | object | Information regarding fed amount   of concentraded feedstuff per day per `animalCategoryPRIF`. | optional | forbidden | none       |

##### `nutrientCycle.animalStock.feeding.summerFeeding`
See [`winterFeeding`](#nutrientCycleanimalStockfeedingwinterFeeding)


##### `nutrientCycle.animalStock.feeding.winterFeeding.feedingRoutine`

| name                   | type          | description                                       | ExBi      | SuiBi     | dependency |
|------------------------|---------------|---------------------------------------------------|-----------|-----------|------------|
| `feedstuffProductType` | string(code)  | Type of product fed to   `animalCategoryPRIF`.    | mandatory | forbidden | none       |
| `quantityTotal`        | number(float) | Amount per product fed to   `animalCategoryPRIF`. | mandatory | forbidden | none       |

##### `nutrientCycle.animalStock.feeding.summerFeeding.feedingRoutine`
See [`feedingRoutine`](#nutrientCycleanimalStockfeedingwinterFeedingfeedingRoutine)

##### `nutrientCycle.animalStock.feeding.winterFeeding.dailyConcentratedFeedStuff`
| name       | type          | description                                                              | ExBi      | SuiBi     | dependency |
|------------|---------------|--------------------------------------------------------------------------|-----------|-----------|------------|
| `quantity` | number(float) | Fed amount of concentraded   feedstuff per day per `animalCategoryPRIF`. | mandatory | forbidden | none       |


##### `nutrientCycle.animalStock.feeding.summerFeeding.feedingRoutine`
See [`dailyConcentratedFeedStuff`](#nutrientCycleanimalStockfeedingwinterFeedingdailyConcentratedFeedStuff)


#### `nutrientCycle.storage`
The object `storage` inside `nutrientCycle ` is used to percieve information regarding storage of manure and slurry in their respective `manurePit` and `slurryTank` object. Manure and slurry from the following two different objects can be declared as stored: `animalStock` and `farmManureTrading.supply`.

**JSON Object Structure**

```yaml
        "storage": {
            "manureSupplyProportionStored": 0,
            "slurrySupplyProportionStored": 0,
            "manurePit": [{
                    "cover": 0,
                    "manureFromAnimalStockStored": [{
                            "manureDerivation": "string",
                            "proportionStored": 1
                        }
                    ]
                }
            ],
            "slurryTankQuantity": 0,
            "slurryTank": [{
                    "volumeInM3": 0,
                    "depthInM": 0,
                    "cover": 0,
                    "mixingFrequency": 0,
                    "manureDerivation": [
                        "string"
                    ]
                }
            ]
        },
```

**Object Structure Description**

| name                                            | type           | description                                                                                                                                                | ExBi      | SuiBi     | dependency |
|-------------------------------------------------|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `manureSupplyProportionStored`                  | number (float) | Percentage of supplied manure   from object `farmManureTrading.supply`    which is stored. Percentage which is not declared as stored will be calculated as directly applied to the field. Default value is 0, when field is empty.                        | optional  | forbidden | none       |
| `slurrySupplyProportionStored`                  | number (float) | Percentage of supplied slurry   from object `farmManureTrading.supply`    which is stored. Percentage which is not declared as stored will be calculated as directly applied to the field. Default value is 0, when field is empty.                        | optional  | forbidden | none       |
| `slurryTankQuantity`                            | number (float) | Number of present slurry   tanks.                                                                                                                          | forbidden | optional  | none       |
| [`manurePit`](#nutrientCyclestoragemanurePit)   | array          | Object manure storage input for   manure derived from `animalStock`. If multiple manure pits are present   multiple `manurePit` objects can be declared.   | optional  | forbidden | none       |
| [`slurryTank`](#nutrientCyclestorageslurryTank) | array          | Object slurry storage input for   slurry derived from `animalStock`. If multiple slurry tanks are present   multiple `slurryTank` objects can be declared. | optional  | forbidden | none       |

##### `nutrientCycle.storage.manurePit`

**Object Structure Description**

| name                                                                                        | type        | description                                                                                                     | ExBi      | SuiBi     | dependency |
|---------------------------------------------------------------------------------------------|-------------|-----------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `cover`                                                                                     | number (id) | NH3-Emission-modifying cover for   declared  `manurePit` object.                                                | optional  | forbidden | none       |
| [`manureFromAnimalStockStored`](#nutrientCyclestoragemanurePitmanureFromAnimalStockStored) | array       | List of  `zoologicalAnimal` from `animalStock` for   which manure is stored inside declared `manurePit` object. | mandatory | forbidden | none       |

##### `nutrientCycle.storage.slurryTank`

**Object Structure Description**

| name               | type           | description                                                                                                                                                                                                        | ExBi      | SuiBi     | dependency                  |
|--------------------|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|-----------------------------|
| volumeInM3         | number (float) | Self-declaration of the volume   of the declared `slurryTank` for calculating the surface area.                                                                                                                    | mandatory | forbidden | none                        |
| depthInM           | number (float) | Self-declaration of the depth of   the declared `slurryTank` for calculating the surface area.                                                                                                                     | mandatory | forbidden | none                        |
| mixingFrequency    | number (id)    | NH3-Emission-modifying mixing   frequency for declared  `slurryTank`   object.                                                                                                                                     | optional  | forbidden | none                        |
| `cover`            | number (id)    | NH3-Emission-modifying cover for   declared  `slurryTank` object.                                                                                                                                                  | optional  | forbidden | none                        |
| `manureDerivation` | string(code)| List of  `zoologicalAnimal` from `animalStock` for which slurry is stored inside declared `slurryTank` object. Only animals from `animalStock` can be declared, having accumulation of slurry in yard or stall. If `zoologicalAnimal` with production of slurry is not declared, neither `storage` nor `fieldSpreading` nutrition will be calculated for the `zoologicalAnimal`. | mandatory | forbidden | `animalStock`       `stall` |

##### `nutrientCycle.storage.manurePit.manureFromAnimalStockStored`

**Object Structure Description**

| name               | type        | description                                                                                                                                                                                                    | ExBi      | SuiBi     | dependency                  |
|--------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|-----------------------------|
| `manureDerivation` | string(code) |  `zoologicalAnimal` from `animalStock` for   which manure is stored inside declared `manurePit` object. Only animals from   `animalStock` can be declared, having accumulation of manure in in yard or   stall | mandatory | forbidden | `animalStock`       `stall` |
| `proportionStored` | array       | Percentage of totally   accumulated manure in stall and yard from declared  `zoologicalAnimal` wich is stored in the   declared `manurePit`. Percentage which is not declared as stored will be calculated as directly applied to the field.                                                                   | mandatory | forbidden | none                        |


#### `nutrientCycle.farmManureTrading`
The object `farmManureTrading` inside `nutrientCycle ` is used to percieve information regarding trading of farm manure products such as manure, slurry and fermented slurry. Supplied nutrient from manure and slurry can be added to the `storage` by declaring `manureSupplyProportionStored` or `slurrySupplyProportionStored` inside `storage` object. Nutrients from manure and slurry which are dispensed are directly substracted from the respective storage of the declared `zoologicalAnimal` inside the array `manureDerivation`. Dispensed fermented slurry is substracted from the supplied fermented slurry (if avaliable). Farm manure products can be dispensed even when the declared product is not inside the storage or there was no supply of the product. This case will not result in negative nutrient balance.

**JSON Object Structure**

```yaml
        "farmManureTrading": {
            "supply": [{
                    "quantity": 0,
                    "typeOfManureRecyclinogProduct": "string",
                    "manureDerivation": [
                        "string"
                    ],
                    "ingredient": [{
                            "quantity": 0,
                            "substance": "string"
                        }
                    ]
                }
            ],
            "dispense": [{
                    "quantity": 0,
                    "typeOfManureRecyclingProduct": "string",
                    "manureDerivation": [
                        "string"
                    ],
                    "ingredient": [{
                            "quantity": 0,
                            "substance": "string"
                        }
                    ]
                }
            ]
        }
```

**Object Structure Description**

| name                                                  | type  | description                                                    | ExBi     | SuiBi    | dependency |
|-------------------------------------------------------|-------|----------------------------------------------------------------|----------|----------|------------|
| [`supply`](#nutrientCyclefarmManureTradingsupply)     | array | Object farm manure supply input   for supplied farm manure.    | optional | optional | none       |
| [`dispense`](#nutrientCyclefarmManureTradingdispense) | array | Object farm manure dispense   input for dispensed farm manure. | optional | optional | none       |

##### `nutrientCycle.farmManureTrading.supply`

**Object Structure Description**

| name                            | type          | description                                                                                                | ExBi      | SuiBi     | dependency |
|---------------------------------|---------------|------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `quantity`                      | number(float) | Quantity of supplied or   dispensed `typeOfManureRecyclinogProduct` if liquid in m³ if solid in tons.      | mandatory | mandatory | none       |
| `typeOfManureRecyclinogProduct` | string(code)  | Type of farm manure product   supplied or dispensed. Only farm manure products as input possible.          | mandatory | mandatory | none       |
| `manureDerivation`              | array         | List of `zoologicalAnimal` from   which supplied or dispensed `typeOfManureRecyclinogProduct` originates.  | mandatory | mandatory | none       |
| [`ingredient`](#nutrientCyclefarmManureTradingsupplyingredient)                    | array         | Nutrient ingredients of supplied   or dispensed `typeOfManureRecyclingProduct`.                            | mandatory | mandatory | none       |

##### `nutrientCycle.farmManureTrading.dispense`

See [`supply`](#nutrientCyclefarmManureTradingsupply)

##### `nutrientCycle.farmManureTrading.supply.ingredient`

**Object Structure Description**

| name        | type          | description                                                                                                                                         | ExBi      | SuiBi     | dependency |
|-------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `substance` | string(code)  | Nutrient substance for declaration of quantity. Mandatory/allowed inputs for `typeOfManureRecyclingProduct` supply : `NTOT`,`NLOS`, `P2O5`, `K2O`, `MG` for dispense `NLOS` is calculated automatically and input is not allowed | mandatory | mandatory | none       |
| `quantity`  | number(float) | Quantity of declared `substance`   if liquid per m³ if solid per ton of `typeOfManureRecyclingProduct`                                              | mandatory | mandatory | none       |


##### `nutrientCycle.farmManureTrading.dispense.ingredient`

See [`supply.ingretient`](#nutrientCyclefarmManureTradingsupplyingredient) |

#### `nutrientCycle.fieldSpreading`
The object`fieldSpreading` inside `nutrientCycle ` is used to percieve informaiton regarding application of all fertiliser categories on the fields. Application of fertilisers such as recycling and mineral fertilisers can be declared inside the objects `recycling` and `fertiliser` respectively. Application characteristics of manure derived from `storage.manurePit` and non stored manure directly applied from `animalStock` or `farmManureTrading.supply` is percieved inside the object `fieldSpreading.manure`. Application characteristics of slurry derived from `storage.slurryPit` and non stored slurry directly applied from `farmManureTrading.supply` is percieved inside the object `fieldSpreading.slurry`.

**JSON Object Structure**

```yaml
        "fieldSpreading": {
            "soilPh": 0,
            "slurry": {
                "quantity": 0,
                "dilutionRatio": 0,
                "applicationTechnologyType": 0,
                "applicationDuringWarmDays": 0,
                "proportionAppliedSummerMonths": 0,
                "proportionAppliedOtherMonths": 0,
                "proportionAppliedAfter6PM": 0
            },
            "manure": {
                "applicationIncorporationTime": 0,
                "proportionAppliedSummerMonths": 0,
                "proportionAppliedOtherMonths": 0
            },
            "fertiliser": [{
                    "fertiliserProductCategory": "string",
                    "quantity": 0,
                    "ingredient": [{
                            "substance": "string",
                            "quantity": 0
                        }
                    ]
                }
            ],
            "recycling": [{
                    "typeOfManureRecyclingProduct": "string",
                    "quantity": 0,
                    "ingredient": [{
                            "substance": "string",
                            "quantity": 0
                        }
                    ]
                }
            ]
        }
```

**Object Structure Description**

| name                                                   | type        | description                                                                                                                                                                                  | ExBi        | SuiBi     | dependency   |
|--------------------------------------------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-----------|--------------|
| `soilPh`                                               | number (id) | Type soil pH range. Mandatory   when object `fertiliser` is declared.                                                                                                                        | conditional | forbidden | `fertiliser` |
| [`slurry`](#nutrientCyclefieldSpreadingslurry)         | object      | Object for slurry application   characteristics input for slurry derived from `storage.slurryPit` and non   stored slurry directly applied from `farmManureTrading.supply`                   | optional    | forbidden | none         |
| [`manure`](#nutrientCyclefieldSpreadingmanure)         | object      | Object for manure application   characteristics input for manure derived from `storage.manurePit` and non   stored manure directly applied from `animalStock` or   `farmManureTrading.supply` | optional    | forbidden | none         |
| [`fertiliser`](#nutrientCyclefieldSpreadingfertiliser) | array       | Object for mineral fertiliser   application input.                                                                                                                                           | optional    | optional  | none         |
| [`recycling`](#nutrientCyclefieldSpreadingrecycling)   | array       | Object for recycling fertiliser   application input.                                                                                                                                         | optional    | optional  | none         |

##### `nutrientCycle.fieldSpreading.slurry`

**Object Structure Description**

| name                            | type          | description                                                                                                                                                          | ExBi      | SuiBi     | dependency |
|---------------------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `quantity`                      | number(float) | Average quantity m³ of slurry   applied per square acre of land.                                                                                                     | mandatory | forbidden | none       |
| `dilutionRatio`                 | number(float) | Average dilution ratio of   slurry. If 3m³ of slurry is diluted with 9000 litres of water (1:3), the   factor 3 must be entered in the field.                        | mandatory | forbidden | none       |
| `applicationTechnologyType`     | number(id)    | NH3-Emission-modifying slurry   application type used during field spreading. If declared factor is applied   to fermented slurry too.                               | optional  | forbidden | none       |
| `applicationDuringWarmDays`     | number(id)    | NH3-Emission-modifying   declaration of application during warm days. If declared factor is applied to   fermented slurry too.                                       | optional  | forbidden | none       |
| `proportionAppliedSummerMonths` | number(float) | NH3-Emission-modifying   declaration of percentage of slurry applied during moths of june, july and   august. If declared factor is applied to fermented slurry too. | optional  | forbidden | none       |
| `proportionAppliedOtherMonths`  | number(float) | NH3-Emission-modifying   declaration of percentage of slurry applied during rest of the year. If   declared factor is applied to fermented slurry too.               | optional  | forbidden | none       |
| `proportionAppliedAfter6PM`     | number(float) | NH3-Emission-modifying   declaration of percentage of slurry applied after 6pm. If declared factor is   applied to fermented slurry too.                             | optional  | forbidden | none       |

##### `nutrientCycle.fieldSpreading.manure`

**Object Structure Description**

| name                            | type          | description                                                                                                   | ExBi     | SuiBi     | dependency |
|---------------------------------|---------------|---------------------------------------------------------------------------------------------------------------|----------|-----------|------------|
| `applicationIncorporationTime`  | number(id)    | NH3-Emission-modifying   declaration of applicationincorporation time.                                        | optional | forbidden | none       |
| `proportionAppliedSummerMonths` | number(float) | NH3-Emission-modifying   declaration of percentage of manure applied during moths of june, july and   august. | optional | forbidden | none       |
| `proportionAppliedOtherMonths`  | number(float) | NH3-Emission-modifying   declaration of percentage of manure applied during rest of the year.                 | optional | forbidden | none       |

##### `nutrientCycle.fieldSpreading.fertiliser`

**Object Structure Description**

| name                                                    | type          | description                                                    | ExBi      | SuiBi     | dependency |
|---------------------------------------------------------|---------------|----------------------------------------------------------------|-----------|-----------|------------|
| `fertiliserProductCategory`                             | string(code)  | Applied mineral fertiliser   product category.                 | mandatory | mandatory | none       |
| `quantity`                                              | number(float) | Quantity of applied   `fertiliserProductCategory` in kilograms.       | mandatory | mandatory | none       |
| [`ingredient`](#nutrientCyclefieldspreadingfertiliseringredient) | array         | Nutrient ingredients of applied   `fertiliserProductCategory`. | mandatory | mandatory | none       |

##### `nutrientCycle.fieldSpreading.recycling`

**Object Structure Description**

| name                                                   | type          | description                                                                            | ExBi      | SuiBi     | dependency |
|--------------------------------------------------------|---------------|----------------------------------------------------------------------------------------|-----------|-----------|------------|
| `typeOfManureRecyclingProduct`                         | string(code)  | Applied mineral fertiliser   product category.                                         | mandatory | mandatory | none       |
| `quantity`                                             | number(float) | Quantity of applied   `typeOfManureRecyclingProduct` if liquid in m³ if solid in tons. | mandatory | mandatory | none       |
| [`ingredient`](#nutrientCyclefieldspreadingrecyclingingredient) | array         | Nutrient ingredients of applied   `typeOfManureRecyclingProduct`.                      | mandatory | mandatory | none       |

##### `nutrientCycle.fieldSpreading.fertiliser.ingredient`

**Object Structure Description**

| name        | type          | description                                                                                                                               | ExBi      | SuiBi     | dependency |
|-------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `substance` | string(code)  | Nutrient substance for   declaration of quantity. Mandatory/allowed inputs for   `fertiliserProductCategory`: `NTOT`, `P2O5`, `K2O`, `MG` | mandatory | mandatory | none       |
| `quantity`  | number(float) | Quantity of declared `substance`   per kilograms of `fertiliserProductCategory`                                                                  | mandatory | mandatory | none       |

##### `nutrientCycle.fieldSpreading.recycling.ingredient`

**Object Structure Description**

| name        | type          | description                                                                                                                                         | ExBi      | SuiBi     | dependency |
|-------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `substance` | string(code)  | Nutrient substance for   declaration of quantity. Mandatory/allowed inputs for   `typeOfManureRecyclingProduct`: `NTOT`, `NLOS`,`P2O5`, `K2O`, `MG` | mandatory | mandatory | none       |
| `quantity`  | number(float) | Quantity of declared `substance`   per  `typeOfManureRecyclingProduct` if   liquid per m³ if solid per ton.                                         | mandatory | mandatory | none       |

#### `nutrientCycle.lifetimePerformance`
The object `lifetimePerformance` inside `nutrientCycle` is used to percieve information regarding average lifetime performance of animals declared inside `animalStock`. The input influences correction of nutrient excretion. `lifetimePerformance` information is split into the categories `beefCattle` and `dairyCattle`. The respective objects can only be declared if an `animalCategoryPRIF` belonging to the associated `animalGroup` is declared. If input is given all nutrient excretion of every `animalCategoryPRIF` belonging to the associated `animalGroup` will be corrected.

**JSON Object Structure**

```yaml
        "lifetimePerformance": {
            "beefCattle": {
                "dailyGain": 0,
                "liveWeight": 0
            },
            "dairyCattle": {
                "milkProductionReport": {
                    "value": 0
                }
            }
        }
```

**Object Structure Description**

| name                                                              | type   | description                                                                                                           | ExBi     | SuiBi    | dependency |
|-------------------------------------------------------------------|--------|-----------------------------------------------------------------------------------------------------------------------|----------|----------|------------|
| [`beefCattle`](#nutrientCyclelifetimePerformancebeefCattle)   | object | Object beef cattle lifetime   performance input for `animalCategoryPRIF`. Belonging to `animalGroup` beef   catte.    | optional | optional | none       |
| [`dairyCattle`](#nutrientCyclelifetimePerformancedairyCattle) | object | Object dairy cattle lifetime   performance input for `animalCategoryPRIF`. Belonging to `animalGroup` dairy   cattle. | optional | optional | none       |

##### `nutrientCycle.lifetimePerformance.beefCattle`

**Object Structure Description**

| name         | type          | description                                                                                                                                                                                                         | ExBi     | SuiBi    | dependency           |
|--------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|----------|----------------------|
| `dailyGain`  | number(float) | Average daily weight gain in kilograms per beef cattle animal.  Input for   adjustment of nutrient excretion. Only allowed if `animalCategoryPRIF`   belonging to `animalGroup` beef cattle is declared in `animalStock. | optional | optional | `animalCategoryPRIF` |
| `liveWeight` | number(float) | Average live weight in kilograms per   beef cattle animal. Input for adjustment of nutrient excretion. Only allowed   if `animalCategoryPRIF` belonging to `animalGroup` beef cattle is declared in   `animalStock.        | optional | optional | `animalCategoryPRIF` |

##### `nutrientCycle.lifetimePerformance.dairyCattle`

**Object Structure Description**

| name    | type          | description                                                                                                                                                                                                               | ExBi      | SuiBi     | dependency           |
|---------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|----------------------|
| `value` | number(float) | Average yearly milk production   in kilograms per dairy cattle animal. Input for adjustment of nutrient excretion.   Only allowed if `animalCategoryPRIF` belonging to `animalGroup` dairy cattle   is declared in `animalStock. | mandatory | mandatory | `animalCategoryPRIF` |

#### `nutrientCycle.fodder`
The object `fodder` inside `nutrientCycle` is used to percieve information regarding avaliable fodder by declaring fodder `supply`, `dispense` and `cropFromNonFodderCropland`. The input is balanced with fodder consumption of declared `animalCategoryPRIF` from `animalStock` resulting in fodder balance. Balance can be corrected by declaring `proportionStorageLoss` and `totalBalanceErrorMargin`.

**JSON Object Structure**

```yaml
        "fodder": {
            "trading": {
                "supply": [{
                        "feedstuffProductType": "string",
                        "quantity": 0,
                        "dryMatterContent": 0
                    }
                ],
                "dispense": [{
                        "feedstuffProductType": "string",
                        "quantity": 0,
                        "dryMatterContent": 0
                    }
                ]
            },
            "cropFromNonFodderCropland": [{
                    "feedstuffProductType": "string",
                    "quantity": 0,
                    "dryMatterContent": 0
                }
            ],
            "proportionStorageLoss": 0,
            "totalBalanceErrorMargin": 0
        }
```

**Object Structure Description**

| name                                                                   | type          | description                                                                                | ExBi     | SuiBi    | dependency |
|------------------------------------------------------------------------|---------------|--------------------------------------------------------------------------------------------|----------|----------|------------|
| [`trading`](#nutrientCyclefoddertrading)                                     | object        | Object fodder trading input for   fodder balance calculation.                              | optional | optional | none       |
| [`cropFromNonFodderCropland`](#nutrientCyclefoddercropFromNonFodderCropland) | object        | Object fodder from non fodder cultivation cropland input for fodder balance calculation. For each fodder product one object needs to be declared. | optional | optional | none       |
| `proportionStorageLoss`                                                | number(float) | Percentage storage loss for   fodder balance calculation.                                  | optional | optional | none       |
| `totalBalanceErrorMargin`                                              | number(float) | Percentage storage loss for   fodder balance calculation.                                  | optional | optional | none       |

##### `nutrientCycle.fodder.trading`

**Object Structure Description**

| name                                        | type  | description                                          | ExBi     | SuiBi    | dependency |
|---------------------------------------------|-------|------------------------------------------------------|----------|----------|------------|
| [`supply`](#nutrientCyclefoddertradingsupply)     | array | Object fodder supply input for supplied fodder. For each supply one object needs to be declared.    | optional | optional | none       |
| [`dispense`](#nutrientCyclefoddertradingdispense) | array | Object fodder dispense input for dispensed fodder. For each dispense one object needs to be declared. | optional | optional | none       |

##### `nutrientCycle.fodder.trading.supply`

**Object Structure Description**

| name                   | type          | description                                                                                                                    | ExBi      | SuiBi     | dependency |
|------------------------|---------------|--------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `quantity`             | number(float) | Quantity of supplied, dispensed   or harvest from non fodder cropland `feedstuffProductType` per kilograms dry matter   substance     | mandatory | mandatory | none       |
| `feedstuffProductType` | string(code)  | Type of fodder product supplied,   dispensed or harvested form non fodder croppland. Only fodder products as   input possible. | mandatory | mandatory | none       |
| `dryMatterContent`     | number(float) | Percentage of dry matter for the   declared `feedstuffProductType`.                                                            | mandatory | mandatory | none       |

##### `nutrientCycle.fodder.trading.dispense`
See [`fodder.trading.supply`](#nutrientCyclefoddertradingsupply)

##### `nutrientCycle.fodder.cropFromNonFodderCropland`
See [`fodder.trading.supply`](#nutrientCyclefoddertradingsupply)

#### `nutrientCycle.fieldCultivation`
The object `fieldCultivation` inside `nutrientCycle` is used to percieve information plant cultivations, resulting in the calculation for yield and nutrient requirement by declaring cultivations of the categories `fodderCropland`, `arableLand` and `special`. Depending on the cultivation category, different input fields are allowed and/or required. The resulting nutrient requirement is finally balanced with the calculated nutrient accumulation for the final nutrient balance.

**JSON Object Structure**

```yaml
        "fieldCultivation": {
            "buildingZoneAreaSize": 0,
            "fodderCropland": [{
                    "agronomicCropCategory": "string",
                    "areaSize": 0,
                    "yieldPerSquareMeasure": 0,
                    "cultivationType": 0,
                    "fieldName": "string"
                }
            ],
            "arableLand": [{
                    "agronomicCropCategory": "string",
                    "areaSize": 0,
                    "yieldPerSquareMeasure": 0,
                    "cultivationType": 0,
                    "hasLongTermYieldDivergence": true
                }
            ],
            "special": [{
                    "agronomicCropCategory": "string",
                    "areaSize": 0,
                    "cultivationType": 0,
                    "yieldPerSquareMeasure": 0
                }
            ]
        }
```

**Object Structure Description**

| name                                                             | type          | description                                                                                                                                                | ExBi     | SuiBi    | dependency |
|------------------------------------------------------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|----------|------------|
| `buildingZoneAreaSize`                                           | number(float) | Percentage storage loss for   fodder balance calculation.                                                                                                  | optional | optional | none       |
| [`fodderCropland`](#nutrientCyclefieldCultivationfodderCropland) | array         | Object fodder cropland input for   cultivations of the category fodder cropland. For each   `agronomicCropCategory` one object needs to be decleared.      | optional | optional | none       |
| [`arableLand`](#nutrientCyclefieldCultivationarableLand)         | array         | Object fodder cropland input for   cultivations of the category arable land. For each `agronomicCropCategory`   one object needs to be decleared.          | optional | optional | none       |
| [`special`](#nutrientCyclefieldCultivationspecial)               | array         | Object fodder cropland input for   cultivations of the category special cultivations. For each   `agronomicCropCategory` one object needs to be decleared. | optional | optional | none       |

##### `nutrientCycle.fieldCultivation.fodderCropland`

**Object Structure Description**

| name                         | type          | description                                                                                                                                                                                                       | ExBi        | SuiBi       | dependency |
|------------------------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|------------|
| `agronomicCropCategory`      | string(code)  | Category of agronimic   cultivation. Only cultivation categories belonging to the cateroy of the   object allowed.                                                                                                | mandatory   | mandatory   | none       |
| `cultivationType`            | number(id)    | Type of cultivation usage.   Depending on input, declared `agronomicCropCategory` is used for nutrient   balance calculation and `areaSize` is included in main crop area.                                        | mandatory   | mandatory   | none       |
| `fieldName`                  | string        | Name given to the small-scale   part of the total area of all cultivations specifically for the   `agronomicCropCategory`. Only allowed for object `fodderCropland`                                               | optional    | optional    | none       |
| `areaSize`                   | number(float) | Size of declared   `agronomicCropCategory` Area in square meters.                                                                                                                                                 | mandatory   | mandatory   | none       |
| `yieldPerSquareMeasure`      | number(float) | Yield of declared `agronomicCropCategory` in kilograms per square meters. Input is only allowed if nutrition requirement form `agronomicCropCategory` is calculated via `yieldPerSquareMeasure`.                                                                                                                                       | conditional | conditional | none       |
| `hasLongTermYieldDivergence` | boolean       | If yield is above/below the   standard yield. Set true if average yields of the declared   `agronomicCropCategory` of last 3 years are above or below the standard   yield. Only allowed for object `arableLand`  | conditional | conditional | none       |

##### `nutrientCycle.fieldCultivation.arableLand`
See [`fieldCultivation.fodderCropland`](#nutrientCyclefieldCultivationfodderCropland)

##### `nutrientCycle.fieldCultivation.special`
See [`fieldCultivation.fodderCropland`](#nutrientCyclefieldCultivationfodderCropland)

### `additionalModules`

With the object `additionalModules` it is possible declare input for a non standardized animal nutrient excretion calculation. This corrected nutrient excretion can subsequently be used for the calculation of nutrient balance inside `nutrientCycle`, without having to extract the results manually. `additionalModules` is divided into the objects `impex` and `linearCorrection`, which both can be used independently from each other as well as independent form the object `nutrientCycle`. For both additional modules separate result pdf reports can be generated

#### `additionalModules.impex`
With the IMPEX-module it is possible to calculate a non standardized nutrient excretion per animal based on animal and feed stuff inventory at beginning and at the end of a calculation period. However it has to be taken into account, that only NTOT and P2O5 excretion are calculated within the IMPEX module.  

**Key Characteristics**
* `impex`can be calculated without an input for the object `nutrientCycle`. 
* Multiple `impex` objects can be declared. 
* Only one `impex` object can be declared per `impexCategory`. 
* `impex` PDF reports can be generated independently from each other.  
* The result of the calculation is a single result for each nutrient per declared `impex` object. 


**JSON Object Structure**

```yaml
        "impex": [{
                "impexCategory": "string",
                "periodStartDate": "1111-11-11",
                "periodEndDate": "1111-11-11",
                "animalStock": [{
                        "animalCategoryIMPEX": "string",
                        "customAnimalCategoryName": "string",
                        "stableCapacity": 0,
                        "beginningInventory": {
                            "declarationDayQuantity": 0,
                            "livingWeight": 0
                        },
                        "endingInventory": {
                            "declarationDayQuantity": 0,
                            "livingWeight": 0
                        },
                        "trading": {
                            "supply": [{
                                    "date": "1111-11-11",
                                    "quantity": 0,
                                    "sumLivingWeight": 0,
                                    "isHeavyWeightCategory": true
                                }
                            ],
                            "dispense": [{
                                    "date": "1111-11-11",
                                    "quantity": 0,
                                    "sumLivingWeight": 0,
                                    "sumSlaughterWeight": 0,
                                    "isHeavyWeightCategory": true,
                                    "isSkinned": true
                                }
                            ]
                        },
                        "broilerRotation": [{
                                "stableNr": 0,
                                "minimumStableDaysOccupiedPerYear": 0,
                                "rotation": [{
                                        "rotationNr": 0,
                                        "stabling": {
                                            "date": "1111-11-11",
                                            "declarationDayQuantity": 0
                                        },
                                        "slaughter": [{
                                                "slaughterNr": 0,
                                                "date": "1111-11-11",
                                                "sumLivingWeight": 0,
                                                "declarationDayQuantity": 0
                                            }
                                        ]
                                    }
                                ]
                            }
                        ]
                    }
                ],
                "feedstuff": [{
                        "customFeedstuffCategoryName": "string",
                        "feedstuffProductType": "string",
                        "nutritionalValues": {
                            "dryMatterContent": 0,
                            "energyContent": 0,
                            "crudeProteinContent": 0,
                            "phosphorContent": 0
                        },
                        "beginningInventory": 0,
                        "endingInventory": 0,
                        "trading": {
                            "supply": [{
                                    "date": "1111-11-11",
                                    "quantity": 0
                                }
                            ],
                            "dispense": [{
                                    "date": "1111-11-11",
                                    "quantity": 0
                                }
                            ]
                        }
                    }
                ],
                "balanceLowerBound": [{
                        "animalCategoryPRIF": 0,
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
                        }
                    }
                ],
                "generateReport": true
            }
        ]
```

**Object Structure Description**

| name                                                            | type         | description                                                                                                                                                                                                  | ExBi      | SuiBi     | dependency |
|-----------------------------------------------------------------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `impexCategory`                                                 | string(code) | Category of impex.   `impexCategory` can only be declared once in object `impex`                                                                                                                             | mandatory | mandatory | none       |
| `periodStartDate`                                               | date         | Start of impex period in format   yyyy.mm.dd from declared `impexCategory`                                                                                                                                   | mandatory | mandatory | none       |
| `periodEndDate`                                                 | date         | End of impex period in format   yyyy.mm.dd from declared `impexCategory`                                                                                                                                     | mandatory | optional  | none       |
| [`animalStock`](#additionalModulesimpexanimalStock)             | array        | Object animal livestock   properties relevant for export balance calculation. For each animal an object   inside the array `animalStock` needs to be declared.                                               | optional  | optional  | none       |
| [`feedstuff`](#additionalModulesimpexfeedstuff)                 | array        | Object feedstuff relevant for   import balance calculation. For each feedstuff an object inside the array   `feedstuff` needs to be declared.                                                                | optional  | optional  | none       |
| [`balanceLowerBound`](#additionalModulesimpexbalanceLowerBound) | array        | Object for animal nutrient   excreiton lower bound calculation input relevant for impex balance   plausibility check. For each animal an object inside the array   `balanceLowerBound` needs to be declared. | optional  | optional  | none       |
| `generateReport`                                                | boolean      | When set to TRUE PDF-report for   IMPEX results is generated.                                                                                                                                                | forbidden | optional  | none       |


**Transfer `impex` Result to `nutrientCycle` **

If desired, the calculated nutrient excretion can be used for the calculation of the nutrient balance (SuiBi & Exbi). In order to acess this functionality the following conditions have to be fulfilled:
1. The exact `animalCategoryPRIF` for which the nutrient excretion should be imported form the IMPEX result needs to be declared inside the objects `nutrientCycle.animalStock` as well as inside the object `additionalModules.impex.balanceLowerBound`
2. For the `animalCategoryPRIF` for which the nutrient excretion should be imported form the IMPEX result the flag `hasImpexDerivedExcretion` needs to be set to true inside the object `nutrientCycle.animalStock`.

Resulting nutrient excretion from IMPEX can be transferred for multiple `animalCategoryPRIF` if the conditions above are fulfilled. If in `nutrientCycle.animalStock` the same `animalCategoryPRIF`, for which nutrient excretion is transferred from IMPEX , is present multiple times, the result form IMPEX is distributed over all identical `animalCategoryPRIF` inside the object `nutrientCycle.animalStock` according to the declared livestock quantity .

##### `additionalModules.impex.animalStock`

**Object Structure Description**

| name                                                                         | type          | description                                                                                                                                                                                                                       | ExBi        | SuiBi       | dependency            |
|------------------------------------------------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|-----------------------|
| `animalCategoryIMPEX`                                                        | string(code)  | Category of animal for export   balance calculation. Only animals are allowed belonging to declared  `impexCategory`.                                                                                                             | mandatory   | mandatory   | `impexCategory`       |
| `order`                                                                      | string        | Order of the animal. Helps to   identify animal in result set. No limitations in terminology.                                                                                                                                     | optional    | optional    | none                  |
| `stableCapacity`                                                             | number(float) | Maximum number of animal places   in `stableSystem`. The number of animal places in `stableSystem` is greater   than the stock if, for example, additional animal places are available of a   future expansion of `stableSystem`. | mandatory   | mandatory   | none                  |
| [`beginningInventory`](#additionalModulesimpexanimalStockbeginningInventory) | object        | Object beginning inventory for   declaration of quantity of animals during begin of impex period for declared   `animalCategoryIMPEX`.                                                                                            | mandatory   | mandatory   | none                  |
| [`endingInventory`](#additionalModulesimpexanimalStockendingInventory)       | object        | Object ending  inventory for declaration of quantity of   animals during end of impex period for declared `animalCategoryIMPEX`.                                                                                                  | mandatory   | mandatory   | none                  |
| [`trading`](#additionalModulesimpexanimalStocktrading)                       | array         | Object trading for declaration   of supply and dispense of declared `animalCategoryIMPEX`.                                                                                                                                        | optional    | optional    | none                  |
| [`broilerRotation`](#additionalModulesimpexanimalStockbroilerRotation)       | array         | Object broiler rotation for of   stables and rotaions for calculation of lower bound nutrient excretion. Only   allowed for `animalCategoryIMPEX` broiler. For each stable one object   `broilerRotation` needs to be declared    | conditional | conditional | `animalCategoryIMPEX` |


##### `additionalModules.impex.animalStock.beginningInventory`

**Object Structure Description**

| name                     | type          | description                                                         | ExBi      | SuiBi     | dependency |
|--------------------------|---------------|---------------------------------------------------------------------|-----------|-----------|------------|
| `declarationDayQuantity` | number(float) | Quantity of animals during start   or ending of impex period.       | mandatory | mandatory | none       |
| `livingWeight`           | number(float) | Average weight per animal during   start or ending of impex period. | mandatory | mandatory | none       |

##### `additionalModules.impex.animalStock.endingInventory`

**Object Structure Description**
See [`impex.animalStock.beginningInventory`](#additionalModulesimpexanimalStockbeginningInventory)

##### `additionalModules.impex.animalStock.trading`

**Object Structure Description**

| name                                                            | type  | description                                                                                       | ExBi     | SuiBi    | dependency |
|-----------------------------------------------------------------|-------|---------------------------------------------------------------------------------------------------|----------|----------|------------|
| [`supply`](#additionalModulesimpexanimalStocktradingsupply)     | array | Object supply input for supplied   animals. For each supply one object needs to be declared.      | optional | optional | none       |
| [`dispense`](#additionalModulesimpexanimalStocktradingdispense) | array | Object dispense input for   dispensed animals. For each dispense one object needs to be declared. | optional | optional | none       |

##### `additionalModules.impex.animalStock.trading.supply`

**Object Structure Description**

| name                    | type          | description                                                                                                                                    | ExBi      | SuiBi     | dependency                              |
|-------------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|-----------------------------------------|
| `date`                  | date          | Date of supply in format   yyyy.mm.dd. Supply date must lay between `periodStartDate` and   `periodEndDate`                                    | mandatory | mandatory | `periodStartDate`       `periodEndDate` |
| `quantity`              | number(float) | Quantity of supplied animals.                                                                                                                  | mandatory | mandatory | none                                    |
| `sumLivingWeight`       | number(float) | Sum of living weight of supplied   animals.                                                                                                    | mandatory | mandatory | none                                    |
| `isHeavyWeightCategory` | boolean       | Information wether all animals   of supply weight more than 60 kilograms. Set: TRUE if living weight per   animal is bigger than 60 kilograms. | mandatory | mandatory | none                                    |

##### `additionalModules.impex.animalStock.trading.dispense`

**Object Structure Description**

| name                    | type          | description                                                                                                                                                                                                                        | ExBi        | SuiBi       | dependency                              |
|-------------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|-----------------------------------------|
| `date`                  | date          | Date of dispense in format   yyyy.mm.dd. Dispense date must lay between `periodStartDate` and   `periodEndDate`                                                                                                                    | mandatory   | mandatory   | `periodStartDate`       `periodEndDate` |
| `quantity`              | number(float) | Quantity of dispensed animals.                                                                                                                                                                                                     | mandatory   | mandatory   | none                                    |
| `sumLivingWeight`       | number(float) | Sum of living weight of   dispensed animals. Input only necessary/allowed, if `sumSlaughterWeight` is   empty.                                                                                                                     | conditional | conditional | none                                    |
| `sumSlaughterWeight`    | number(float) | Sum of slaughter weight of   dispensed animals. Input only necessary/allowed, if `sumLivingWeight` is   empty.                                                                                                                     | conditional | conditional | none                                    |
| `isHeavyWeightCategory` | boolean       | Information wether all animals   of dispense weight more than 60 kilograms. Set: TRUE if living weight per   animal is bigger than 60 kilograms.                                                                                   | mandatory   | mandatory   | none                                    |
| `isSkinned`             | boolean       | Information wether   `sumSlaughterWeight` was measured after animal was skinned. Set TRUE if  animal was skinned before measurement of   `sumSlaughterWeight`. Only allowed for `animalCategoryIMPEX` dry sow and   lactating sow. | conditional | conditional | none                                    |

##### `additionalModules.impex.animalStock.broilerRotation`

**Object Structure Description**

| name                                                                    | type          | description                                                                                                                                                                                                           | ExBi      | SuiBi     | dependency |
|-------------------------------------------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `stableNr`                                                              | number(float) | Unique identifier for declared   stable of the object `broilerRotation`.    Helps to identify stable and the belonging rotations in result set.   All objects within `broilerRotation` must have a unique `stableNr`. | mandatory | mandatory | none       |
| `minimumStableDaysOccupiedPerYear`                                      | number(float) | Minimum occupancy period in days   with normal stable utilisation for the declared `stableNr`.                                                                                                                        | mandatory | mandatory | none       |
| [`rotation`](#additionalModulesimpexanimalStockbroilerRotationrotation) | array         | Object rotation input for animal   rotation. For each rotation cycle one object needs to be declared.                                                                                                                 | mandatory | mandatory | none       |

##### `additionalModules.impex.animalStock.broilerRotation.rotation`

**Object Structure Description**

| name                                                                              | type          | description                                                                                                                                                                                   | ExBi      | SuiBi     | dependency |
|-----------------------------------------------------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `rotationNr`                                                                      | number(float) | Unique identifier for declared   rotation cycle of the object `rotation`.    Helps to identify rotation cycle in result set. All objects within   `rotation` must have a unique `rotationNr`. | mandatory | mandatory | none       |
| `stabling`                                                                        | object        | Object stabling input for   stabling information during beginning of rotation cycle.                                                                                                          | mandatory | mandatory | none       |
| [`slaughter`](#additionalModulesimpexanimalStockbroilerRotationrotationslaughter) | array         | Object slaughter input for   animal slaughter information within declared `rotationNr`. For each slaughter   date one object needs to be declared.                                            | mandatory | mandatory | none       |

##### `additionalModules.impex.animalStock.broilerRotation.rotation.stabling`

**Object Structure Description**

| name                     | type          | description                                                                                                                                                                                                                                                                                                         | ExBi      | SuiBi     | dependency |
|--------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------|
| `date`                   | date          | Date of stabling in format   yyyy.mm.dd. Stabling date must lay either before `periodStartDate` or between   `periodStartDate` and `periodEndDate`. Stabling date may only lay before   `periodStartDate` if slaughter date of the corresponding `rotationNr` lays between   `periodStartDate` and `periodEndDate`. | mandatory | mandatory | none       |
| `declarationDayQuantity` | number(float) | Amount of animals being   installed in stable during start stabling date.                                                                                                                                                                                                                                           | mandatory | mandatory | none       |

##### `additionalModules.impex.animalStock.broilerRotation.rotation.slaughter`

**Object Structure Description**

| name                     | type          | description                                                                                                                                                                                                                                                                                                          | ExBi      | SuiBi     | dependency                                                  |
|--------------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------|
| `slaughterNr`            | number(float) | Unique identifier for slaughter   cycle of the object `slaughter` belonging to the corresponding rotation.  Helps to identify slaughter cycle in result   set. All objects within `slaughter` must have a unique `slaughterNr`.                                                                                      | mandatory | mandatory | none                                                        |
| `date`                   | object        | Date of slaughter in format   yyyy.mm.dd. Slaughter date may only lay before `periodStartDate` the last   slaughter date of the corresponding rotation lays between `periodStartDate`   and `periodEndDate`. Slaughter date may only lay after `periodEndDate` for the   last declared `rotationNr` of a `stableNr`. | mandatory | mandatory | `periodStartDate`      `periodEndDate`      `stabling.date` |
| `sumLivingWeight`        | object        | Sum of the animal living weight   being slaughtered in the corresponding `slaughterNr`.                                                                                                                                                                                                                              | mandatory | mandatory | none                                                        |
| `declarationDayQuantity` | object        | Quantity of animals being   slaughtered in the corresponding `slaughterNr`.                                                                                                                                                                                                                                          | mandatory | mandatory | none                                                        |

##### `additionalModules.impex.feedstuff`

**Object Structure Description**

| name                                                                    | type          | description                                                                                                                                                                                                                                                                              | ExBi        | SuiBi       | dependency             |
|-------------------------------------------------------------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|------------------------|
| `feedstuffProductType`                                                  | string(code)  | Category of feed stuff for   import balance calculation. Only `feedstuffProductType` input possible which   are allowed for impex.                                                                                                                                                       | mandatory   | mandatory   | none                   |
| `customFeedstuffCategoryName`                                           | string        | Custom name for declared   `feedstuffProductType`. Mandatory for    `feedstuffProductType` mixed feed stuff, in order to be display   correctly on PDF report.                                                                                                                           | conditional | conditional | `feedstuffProductType` |
| `order`                                                                 | string        | Order of the feed stuff. Helps   to identify feed stuff inside result set. No limitations in terminology.                                                                                                                                                                                | optional    | optional    | none                   |
| [`nutritionalValues`](#additionalModulesimpexfeedstuffnutritionalValues) | object        | Object nutritional values for   declaration of nutritional values of declared `feedstuffProductType`.                                                                                                                                                                                    | mandatory   | mandatory   | none                   |
| `beginningInventory`                                                    | number(float) | Quantity in kilograms for  of declared `feedstuffProductType` during   begin of impex period. Quantity in kilograms dry substance for roughage feed   stuff, in kilogram total feed stuff for concentrtated feed stuff or in   kilogram solid substance for other feed stuff categories. | mandatory   | mandatory   | none                   |
| `endingInventory`                                                       | number(float) | Quantity in kilograms for  of declared `feedstuffProductType` during   end of impex period. Quantity in kilograms dry substance for roughage feed   stuff, in kilogram total feed stuff for concentrtated feed stuff or in kilogram   solid substance for other feed stuff categories.   | mandatory   | mandatory   | none                   |
| [`trading`](#additionalModulesimpexfeedstufftrading)                     | object        | Object trading for declaration   of supply and dispense of declared `feedstuffProductType`.                                                                                                                                                                                              | optional    | optional    | none                   |

##### `additionalModules.impex.feedstuff.nutritionalValues`

**Object Structure Description**

| name                  | type          | description                                                                                                                                                                                                                                                                 | ExBi        | SuiBi       | dependency             |
|-----------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|------------------------|
| `dryMatterContent`    | date          | Content of dry matter in   kilograms. For  `feedstuffProductType`   belonging to category concentrated fodder kilograms per kilogram dry   substance. For the rest kilograms per kilogram solid matter. Only allowed for   `feedstuffProductType` without standard content. | conditional | conditional | `feedstuffProductType` |
| `energyContent`       | number(float) | Energy content in megajoule.   For  `feedstuffProductType` belonging   to category concentrated fodder kilograms per kilogram dry substance. For the   rest kilograms per kilogram solid matter. Only allowed for `feedstuffProductType`   without standard content.        | conditional | conditional | `feedstuffProductType` |
| `crudeProteinContent` | number(float) | Content of crude protein in   grams. For  `feedstuffProductType`   belonging to category concentrated fodder kilograms per kilogram dry   substance. For the rest kilograms per kilogram solid matter. Only allowed for   `feedstuffProductType` without standard content.  | conditional | conditional | `feedstuffProductType` |
| `phosphorContent`     | number(float) | Content of phosphor in grams.   For  `feedstuffProductType` belonging   to category concentrated fodder kilograms per kilogram dry substance. For the   rest kilograms per kilogram solid matter. Only allowed for `feedstuffProductType`   without standard content.       | conditional | conditional | `feedstuffProductType` |

##### `additionalModules.impex.feedstuff.trading`

**Object Structure Description**

| name                                                           | type  | description                                                                                          | ExBi     | SuiBi    | dependency |
|----------------------------------------------------------------|-------|------------------------------------------------------------------------------------------------------|----------|----------|------------|
| [`supply`](#additionalModulesimpexfeedstufftradingsupply)     | array | Object supply input for supplied   feed stuff. For each supply one object needs to be declared.      | optional | optional | none       |
| [`dispense`](#additionalModulesimpexfeedstufftradingdispense) | array | Object dispense input for   dispensed feed stuff. For each dispense one object needs to be declared. | optional | optional | none       |

##### `additionalModules.impex.feedstuff.trading.supply`

**Object Structure Description**

| name       | type          | description                                                                                                                                                                                                                                | ExBi      | SuiBi     | dependency                              |
|------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|-----------------------------------------|
| `date`     | date          | Date of supply or dispense in   format yyyy.mm.dd. Supply date must lay between `periodStartDate` and   `periodEndDate`                                                                                                                    | mandatory | mandatory | `periodStartDate`       `periodEndDate` |
| `quantity` | number(float) | Quantity of supplied feed stuff   in kilograms. Quantity in kilograms dry substance for roughage feed stuff, in   kilogram total feed stuff for concentrtated feed stuff or in kilogram solid   substance for other feed stuff categories. | mandatory | mandatory | none                                    |

##### `additionalModules.impex.feedstuff.trading.dispense`

See [`impex.feedstuff.trading.supply`](#additionalModulesimpexfeedstufftradingsupply)

##### `additionalModules.impex.balanceLowerBound`

**Object Structure Description**

| name                                                                                                          | type       | description                                                                                                                                                                         | ExBi        | SuiBi       | dependency                                                                               |
|---------------------------------------------------------------------------------------------------------------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------|------------------------------------------------------------------------------------------|
| `animalCategoryPRIF`                                                                                          | number(id) | Input for PRIF-animal categories   for calculation of impex nutrient lower bound for declared `impexCategory`.   Only animals allowed which belong to declared `impexCategory`.     | mandatory   | mandatory   | none                                                                                     |
| [`livestockReportViaAnimalTracingOriginal`](#nutrientCycleanimalStocklivestockReportViaAnimalTracingOriginal) | object     | Information on animal stock data   according to animal tracing. Mandatory if   `livestockReportViaAnimalTracingFinal` and `selfReportedLivestock` are empty                         | conditional | conditional | `livestockReportedViaAnimalTracingFinal`      `selfReportedLivestock`                    |
| [`livestockReportedViaAnimalTracingFinal`](#nutrientCycleanimalStocklivestockReportedViaAnimalTracingFinal)   | object     | Information on animal stock   according to animal tracing and cantonal correction. Mandatory if   `livestockReportViaAnimalTracingOriginal` and `selfReportedLivestock` are   empty | conditional | conditional | `livestockReportViaAnimalTracingOriginal`      `selfReportedLivestock`                   |
| [`selfReportedLivestock`](#nutrientCycleanimalStockselfReportedLivestock)                                     | object     | Self declared information on   animal stock. Mandatory if `livestockReportViaAnimalTracingOriginal` and   `livestockReportViaAnimalTracingOriginal` are empty                       | conditional | conditional | `livestockReportViaAnimalTracingOriginal`      `livestockReportViaAnimalTracingOriginal` |

# Difference between Planning Balance and Control Balance

There are two different endpoints for calculating a planning balance and a control balance. The calculation methodology is made up of nutrient production and a nutrient requirement calculation. The nutrient production is calculated from the animal excrement via the farmyard manure cascade according to the Agramon model, the supply and removal of manure and the nitrogen utilisation rate of the recycled, mineral and farmyard manure produced on the pasture or applied to the field. The nutrient requirement, which is calculated using the basic forage balance and information on the basic forage, arable and specialised areas, is compared with the amount produced.


