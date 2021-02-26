
A ConcePTION script is composed of multiple steps. In each step, one or more datasets are required as input and one or more new datasets are produces as output. 
This page described the data models of such datasets. Datasets are divided into three groups: 

* [datasets to be exported](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-Model#export_list): mostly D4 datasets
* [main datasets](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-Model#main_list): mostly D3 datasets
* [functional datasets](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-Model#functional_list): mostly D3 datasets

## <a name="export_list"></a> Datasets to be exported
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

## <a name="main_list"></a> Main datasets
<br>

<ul>
<li><a href="#t2">D3_components_<i>OUTCOME</i>.RData</a></li>
<li><a href="#t8">D3_events_ALL_OUTCOMES.RData</a></li>
<li><a href="#t4">D3_selection_criteria.RData</a></li>
<li><a href="#t6">D3_study_population_covariates.RData</a></li>
<li><a href="#t7">D4_algorithm_comparison_<i>OUTCOMES</i>_intermediate.RData</a></li>
</ul>

## <a name="functional_list"></a> Functional datasets
<br>


<ul>
<li>...</li>
<li><a href="#t3">D3_events_<i>OUTCOME_TYPE</i>.RData</a></li>
<li><a href="#t5">D3_study_population_DP.RData</a></li>
</ul>

