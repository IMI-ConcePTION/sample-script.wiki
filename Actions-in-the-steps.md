# step 01_1
 **input**: tables EVENTS, MEDICINES, SURVEY_OBSERVATIONS, MEDICAL_OBSERVATIONS

 **output**: concept set datasets, one per concept set, named after the concept set itself

In this step the set of input tables are inspects and a group of datasets is created, each corresponding to a concept set. Each dataset contains the records of the input tables that match the corresponding concept set codes.

# step 01_2
 **input**: OBSERVATION_PERIODS

 **output**:  D3_output_spells_category

In this step the function CreateSpells is used. It takes as input a dataset with multiple time windows per unit of observation (OBSERVATION_PERIODS). The purpose of the function is creating a dataset where the time windows of the each person are disjoint
