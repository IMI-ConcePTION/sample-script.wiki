# step 01_1
 **input**: tables EVENTS, MEDICINES, SURVEY_OBSERVATIONS, MEDICAL_OBSERVATIONS

 **output**: concept set datasets, one per concept set, named after the concept set itself

In this step the set of input tables are inspected and a group of datasets is created, each corresponding to a concept set. 
Each dataset contains the records of the input tables that match the corresponding concept set codes.

# step 01_2
 **input**: OBSERVATION_PERIODS

 **output**:  D3_output_spells_category

In this step the function CreateSpells is used. It takes as input a dataset with multiple time windows per unit of observation (OBSERVATION_PERIODS). The purpose of the function is creating a dataset where the time windows of the each person are disjoint

# step 02
 **input**: concept set datasets

 **output**: for each concept set XXX, for each year YYYY in 2017-2020, a dataset named D4_XXXcode_countsYYYY 

In this step a dataset for each pair concept set-year, containing code counts is created

# step 03
  **input**: PERSONS, D3_output_spells_category, D3_output_spells_overlap

 **output**: D3_selection_criteria

In this step the selection criteria to selected the study population are created.

# step 04
  **input**: D3_selection_criteria

 **output**: flowchart,  D4_study_population

In this step the selection criteria are applied to select the study population.
