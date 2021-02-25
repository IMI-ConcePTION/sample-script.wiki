# Data Model

A ConcePTION script is composed of multiple steps that work sequentially. In each of these steps one or more datasets are required as input and one or more new datasets are returned. 
The data models of the various dataset used in the script are reported in this page, divided into three groups: **data model of the output** (of the datasets returned by the main script), **data model of the intermediate step** (of the datasets returned by a step) and **data model of the preliminary dataset** (of a functional dataset of an intermediate step).

## <a name="output_list"></a> Data model of the output
<br>

<ul>
<li>count codes for all concept sets: <a href="#t2">D4_<I>CONCEPTSET</i>code_counts<i>YEAR</i>.csv</a></li>
<li>flowchart: <a href="#t8">FlowChart.csv</a></li>
<li>study population: <a href="#t9">D4_study_population</a> (not shared)</li>
<li>descriptive of the population
<ul>
    <li><a href="#t4">D4_descriptive_dataset_age.csv</a></li>
    <li><a href="#t5">D4_descriptive_dataset_ageband.csv</a></li>
    <li><a href="#t6">D4_descriptive_dataset_covariate.csv</a></li>
</ul>
<li>detailed comparison between some algorithms for outcomes: <a href="#t3">D4_algorithm_comparison_<i>OUTCOME</i>.csv</a></li>
<li>comparison among all meanings and concept sets of all outcomes: <a href="#t1">D3_beyond_HOSP_PC_components_<i>OUTCOME</i>.csv</a></li>
<li>person time and occurrence of outcomes: <a href="#t7">D4_persontime_ALL_OUTCOMES_year.csv</a></li>
</ul>

## <a name="inter_list"></a> Data model of intermediate datasets
<br>

<ul>
<li><a href="#t2">D3_components_<i>OUTCOME</i>.RData</a></li>
<li><a href="#t8">D3_events_ALL_OUTCOMES.RData</a></li>
<li><a href="#t4">D3_selection_criteria.RData</a></li>
<li><a href="#t6">D3_study_population_covariates.RData</a></li>
<li><a href="#t7">D4_algorithm_comparison_<i>OUTCOMES</i>_intermediate.RData</a></li>
</ul>

## <a name="inter_list"></a> Data model of preliminary datasets
<br>


<ul>
<li>...</li>
<li><a href="#t3">D3_events_<i>OUTCOME_TYPE</i>.RData</a></li>
<li><a href="#t5">D3_study_population_DP.RData</a></li>
</ul>

