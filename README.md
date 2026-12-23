# CalBEM-Prototypes

## California Prototypes Development Project
The objective of the California Prototypes Development project, funded by Southern California Edison’s (SCE) Codes and Standards Program, is to develop a set of prototype building models representing California’s residential and nonresidential building stock that can be used by policymaking agencies and other stakeholders. Prototypes developed under this project attempt to capture features of California’s building stock using the latest data sources. The models and model inputs development were developed with input from a technical advisory group (TAG) and underwent review from several parties during the development process. The models and the underlying model inputs and assumptions have been documented and can be accessed from this page.

## Residential Prototypes Status

Single family and low-rise multifamily models are available for testing and review. Specifications for these models and the model input development and validation documentation is also available. High-rise multifamily prototypes are under development.

## Nonresidential Prototypes Status

Version 2.0 of the CalBEM nonresidential prototypes is now available for testing and review, with 22 prototype models covering existing buildings, four Title 24 vintage bins, and new construction in all 16 California climate zones. Each prototype has an updated scorecard and EnergyPlus IDF files. Relative to the previous release, the models include climate-zone-based water heating, revised envelope U-values and SHGC, updated fan power calculation, and prototype-specific updates to geometry, HVAC, ventilation, occupancy, lighting, schedules, and process loads. High School is included as a new prototype. The accompanying documentation now includes the comments folder, comments log, updates summary, and simulation results.

## Downloads

- [Models](https://github.com/NOR-Codes-Stds/CalBEM-Prototypes/tree/main/Models)
- [Specifications](https://github.com/NOR-Codes-Stds/CalBEM-Prototypes/tree/main/Specifications)
- [Documentation](https://github.com/NOR-Codes-Stds/CalBEM-Prototypes/tree/main/Documentation)

## Project Background

Currently, multiple sets of prototype models are being used by policymaking agencies to perform analyses in California. Government agencies, private entities, consultants, and other market actors use models that are accessible to them, resulting in a lack of uniformity in predicted outcomes and confusion about which models are appropriate for use. The CalBEM Prototypes project aims to change this current market state.

The Prototypes Project scope includes the development of prototype models for single-family, multifamily, and nonresidential building sectors. As part of this project, a Technical Advisory Group (TAG) was convened comprising the CEC, CPUC, SCE, NORESCO, Energy Solutions, and other interested parties, including DOE national laboratories and national experts. This TAG has guided the development of the prototype models. NORESCO leads the technical development of the prototype models and Energy Solutions has managed the project on behalf of SCE. The TAG meets on a bi-monthly basis and has been meeting since the beginning of 2021 to develop the project framework and guide model development.

For each of the three building sectors (single-family, multifamily, and nonresidential), the development of prototype models was divided into four major tasks:

1. Building stock assessment: Characteristics of the building stock were reviewed and evaluated so that representative models of those buildings can be developed. Based on the stock assessment, a mix of prototype models was selected to represent key characteristics of buildings within the California stock, such as building floor area, number of dwelling units, number of stories, etc.
1. Model inputs development: After identifying the prototype models representing the building stock, each prototype was further characterized by its major building systems, including the envelope, lighting, HVAC, water heating, plug and process loads, and other energy systems. The inputs needed to define these systems were developed, and associated calculations and assumptions were documented. A specification for each prototype has been developed with the intent of maintaining engine neutrality, i.e., using the model specification, the prototype model can be developed using any simulation engine. 
1. Model construction: Using the inputs developed in the previous step, models were constructed in DOE’s EnergyPlusTM simulation engine. The intent was to host these EnergyPlusTM models as well as the underlying input assumptions in a publicly accessible workspace, so that all entities can share and use the same prototype models. Feedback received on the models will be incorporated into future versions.
1. Validation: Prototype models were validated at the end-use level using stock energy consumption data from the 2019 Residential Appliance Saturation Survey (RASS) for single-family and multifamily buildings. For nonresidential prototypes, the 2022 Commercial End-Use Survey (CEUS) and the national Portfolio Manager database were utilized to ensure consistency and accuracy in energy performance benchmarks.

Model input documentation and the open nature of dialogue and collaboration between  stakeholders via the Prototypes TAG are key features of this project. The intent is to rigorously document the assumptions, host the models and documentation on a public platform, and provide a forum for continuous improvement, maintenance, and development.