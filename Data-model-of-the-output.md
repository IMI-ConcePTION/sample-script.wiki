## Data model of the output
<br>

<ul>
<li><a href="#t1">D3_beyond_HOSP_PC_components_<i>OUTCOME</i>.csv</a></li>
<li><a href="#t2">D4_<i>OUTCOME</i>_<i>TYPECODE</i>_counts<i>YEAR</i>.csv</a></li>
<li><a href="#t3">D4_algorithm_comparison_<i>OUTCOME</i>.csv</a></li>
<li><a href="#t4">D4_descriptive_dataset_age.csv</a></li>
<li><a href="#t5">D4_descriptive_dataset_ageband.csv</a></li>
<li><a href="#t6">D4_descriptive_dataset_covariate.csv</a></li>
<li><a href="#t7">D4_descriptive_dataset_covariate_ALL.csv</a></li>
<li><a href="#t8">D4_persontime_ALL_OUTCOMES_year.csv</a></li>
<li><a href="#t9">FlowChart.csv</a></li>
</ul>
<a name="t1"></a><hr />
<br>
<br>
<br>

#### D3_beyond_HOSP_PC_components_<i>OUTCOME</i>.csv

For each outcome* this table counts the subjects who are picked by whichever combination of type (among narrow and possible) and meaning. This component analysis is complementary to the component specified in the SAP, which cannot be applied since we have no DAP with both PC and HOSP


<table>
<thead>
<tr><th> Variable name </th><th> Description </th><th> Vocabulary </th><th> Format </th><th> Notes </th></tr>
</thead>
<tbody>

<tr><td> to_drop </td><td>1=  for those sucjects who had at least one component >0  in the previous year <br> 0= otherwise </td><td> 1= person to drop <br> 0= person to keep  </td><td> binary </td><td> </td></tr>

<tr><td> N </td><td>Number of subjects </td><td>  </td><td> integer </td><td>  </td></tr>

</tbody>
</table>
*outcome may be equal to: ALI, AKI, MYOCARD

<br>
<br>
<br>
<a name="t2"></a><hr />
<br>
<br>
<br>

#### D4_<i>OUTCOME</i>_<i>TYPECODE</i>_counts<i>YEAR</i>.csv

<!--[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D4_AKI_narrowcode_counts2017.csv)-->

For each conceptset**, for each type (among narrow and possible), for each YEAR in the study period, this table counts the occurrence of each code, stratified per meaning
<table>
<thead>
<tr><th> Variable name</th>	<th> Description</th>	<th> Vocabulary</th>	<th> Format</th>	<th> Notes</th></tr>
</thead>
<tbody>
<tr><td>  codvar</td>	<td> All the codes in the concept set</td>	<td> </td>	<td> string</td>	<td> </td></tr>
<tr><td> meaning_of_object_of_datadomain</td>	<td> Stratification</td>	<td> whatever is in the meaning_of_events column, if the data domain of the concept set is  Diagnosis, or in meaning_of_ , if the data domain of the concept set is Medicines </td>	<td> string</td>	<td> object_of_datadomain may be ‘events’ or ‘drug_record’</th></tr>
<tr><td> count_n</td>	<td> Number of occurrences of the combination code/meaning</td>	<td> </td>	<td> integer</td>	<td> </td></tr>
</tbody>
</table>
** conceptset_type may be COVCOPD, COVHIV, COVCKD, CAD_narrow, CAD_possible, HF_narrow, HF_possible, DP_CVD, DP_COVHIV, DP_COVCKD, DP_COVCOPD, DP_COVDIAB
<br>
<br>
<br>
<a name="t3"></a><hr />
<br>
<br>
<br>

#### D4_algorithm_comparison_<i>OUTCOME</i>.csv

<!--[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D4_algorithm_comparison_AKI.csv)-->

As in the SAP
<table>
<thead>
<tr><th>Variable name </th><th>	Description</th><th>	Vocabulary</th><th>	Format</th><th>	Notes</th></tr>
</thead>
<tbody>
<tr><td>ord_alg</td><td>	List of names of the binary variables associated to the components and each pair associated to a composite algorithm</td><td>	</td><td>	string</td><td>	</td></tr>
<tr><td>N_00</td><td>	Number of persons not detected by either algorithms</td><td>	</td><td>	integer</td><td>	</td></tr>
<tr><td>N_</td><td>	Number of individuals in the algorithms</td><td>	</td><td>	integer</td><td>	</td></tr>
<tr><td>N_pop</td><td>	Number of the individuals in the population</td><td>	</td><td>	integer</td><td>	</td></tr>
<tr><td>N_10</td><td>	Number of persons detected only by Algorithm A</td><td>	</td><td>	integer</td><td>	</td></tr>
<tr><td>N_11</td><td>	Number of persons detected both by Algorithm_A and Algorithm_B</td><td>	</td><td>	integer</td><td>	</td></tr>
<tr><td>N_01</td><td>	Number of persons detected only by Algorithm B</td><td>	</td><td>	integer</td><td>	</td></tr>
<tr><td>ord_algA</td><td>	Number of algorithm corresponding to A</td><td>	- : if row of components
number: number in according with algA</td><td>	integer</td><td>	</td></tr>
<tr><td>ord_algB</td><td>	Number of algorithm corresponding to B</td><td>	- : if row of components
number: number in according with algB</td><td>	integer</td><td>	</td></tr>
<tr><td>PROP_</td><td>	Proportion of individuals in the algorithms over individuals in the population *100</td><td>	</td><td>	numeric</td><td>	</td></tr>
<tr><td>PROP_10</td><td>	Proportion of individuals detected only by Algorithm A over individuals in the population *100</td><td>	</td><td>	numeric</td><td>	</td></tr>
<tr><td>PROP_11</td><td>	Proportion of individuals detected by both algorithms over individuals in the population *100</td><td>	</td><td>	numeric</td><td>	</td></tr>
<tr><td>PROP_01</td><td>	Proportion of individuals detected only by Algorithm B over individuals in the population *100</td><td>	</td><td>	numeric</td><td>	</td></tr>
</tbody>
</table>
*outcome may be equal to: ALI, AKI, MYOCARD

<br>
<br>
<br>
<a name="t4"></a><hr />
<br>
<br>
<br>

#### D4_descriptive_dataset_age.csv

<!--[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D4_descriptive_dataset_age.csv)-->

Descriptive of age at study entry, for all the population
<table>
<thead>
<tr><th>Variable name </th><th>	Description</th><th>	Vocabulary</th><th>	Format</th><th>	Notes</th></tr>
</thead>
<body>
<tr><td>X1</td><td>	Statistical value of distribution</td><td>	Min: minimum of age distribution
1st Qu.: First quartile of age distribution
Median: median quartile of age distribution
Mean: mean quartile of age distribution
3rd Qu.: Third quartile quartile of age distribution
Max: maximum of age distribution</td><td>	string</td><td>	</td></tr>
<tr><td>age_at_study_entry                </td><td>	Value of age at study entry</td><td>	</td><td>	numeric</td><td>	</td></tr>


</tbody>
</table>

<br>
<br>
<br>
<a name="t5"></a><hr />
<br>
<br>
<br>

#### D4_descriptive_dataset_ageband.csv

<!--[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D4_descriptive_dataset_ageband.csv)-->

Occurrences of agebands at study entry, for all the population
<table>
<thead>
<tr><th>Variable name </th><th>	Description</th><th>	Vocabulary</th><th>	Format</th><th>	Notes</th></tr>
</thead>
<body>

<tr><td>age_strata_at_study_entry                </td><td>	Ageband of age at study entry</td><td>	12-19, 20-29, 30-39, 40-49, 50-55</td><td>	string</td><td>	</td></tr>
<tr><td>frequency</td><td>	Value of frequency in specific ageband</td><td>	</td><td>	numeric</td><td>	</td></tr>

</tbody>
</table>

<br>
<br>
<br>
<a name="t6"></a><hr />
<br>
<br>
<br>

#### D4_descriptive_dataset_covariate.csv

<!--[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D4_descriptive_dataset_covariate.csv)-->

Occurrences of covariates*** at study entry, in all the population
<table>
<thead>
<tr><th>Variable name </th><th>	Description</th><th>	Vocabulary</th><th>	Format</th><th>	Notes</th></tr>
</thead>
<body>
<tr><td>covariate_at_study_entry
</td><td>	This counts all persons who have at least a record of a diagnosis of the covariate</td><td>	First row: those with the variable =0 ; second row: those with the variable =1</td><td>	integer</td><td>	</td></tr>
</tbody>
</table>
*** covariate may be CV, COVCOPD, COVHIV, COVCKD, COVDIAB

<br>
<br>
<br>
<a name="t7"></a><hr />
<br>
<br>
<br>

#### D4_descriptive_dataset_covariate_ALL.csv

<!--[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D4_descriptive_dataset_covariate_ALL.csv)-->

Occurrences of all covariates*** and its combination at study entry, in all the population
<table>
<thead>
<tr><th>Variable name </th><th>	Description</th><th>	Vocabulary</th><th>	Format</th><th>	Notes</th></tr>
</thead>
<body>
<tr><td>all_covariates_non_CONTR</td><td>	This counts all persons who have at least one of the covariates or proxy = 1</td><td>	First row: those with the variable = 0 ; second row: those with the variable =1</td><td>	integer</td><td>	</td></tr>
<tr><td>covariate_at_study_entry</td><td>	This counts all persons who have at least a record of a diagnosis of the covariate </td><td>	First row: those with the variable = 0 ; second row: those with the variable =1</td><td>	integer</td><td>	All covariate in the list above</td></tr>
<tr><td>DP_covariate_at_study_entry</td><td>	This counts all persons who have at least 2 records of the drug proxy for the covariate </td><td>	First row: those with the variable =0 ; second row: those with the  variable =1</td><td>	integer</td><td>	All covariate in the list above</td></tr>
<tr><td>covariate_either_DX_or_DP</td><td>	This counts all persons who have either at least a diagnosis or at least 2 records of the drug proxy for the covariate </td><td>	First row: those with the variable =0 ; second row: those with the variable =1</td><td>	integer</td><td>	All covariate in the list above</td></tr>

</tbody>
</table>

*** covariate may be CV, COVCOPD, COVHIV, COVCKD, COVDIAB

<br>
<br>
<br>
<a name="t8"></a><hr />
<br>
<br>
<br>

#### D4_persontime_ALL_OUTCOMES_year.csv

<!--[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D4_persontime_ALL_OUTCOMES_year.csv)-->

<table>
<thead>
<tr><th>Variable name </th><th>	Description</th><th>	Vocabulary</th><th>	Format</th><th>	Notes</th></tr>
</thead>
<body>
<tr><td>sex</td><td>	sex at instance creation</td><td>	0 = female
1 = male</td><td>	from cdm</td><td>	</td></tr>
<tr><td>year           </td><td>          	Year in the study</td><td>	2017, …, 2020</td><td>	data</td><td>	</td></tr>
<tr><td>Ageband</td><td>	ageband</td><td>	12-19, 20-29, 30-39, 40-49, 50-55</td><td>	</td><td>	</td></tr>
<tr><td>Persontime</td><td>	Person time in the study, in days</td><td>	</td><td>	integer</td><td>	</td></tr>
<tr><td>Persontime_outcome_type</td><td>	Person time of the outcome OUTCOME_type, in days</td><td>	type: broad or narrow; outcome: any outcome</td><td>	integer</td><td>	</td></tr>
<tr><td>OUTCOME_type_b</td><td>	Incident cases of the outcome OUTCOME_type</td><td>	type: broad or narrow; outcome: any outcome</td><td>	integer</td><td>	</td></tr>
</tbody>
</table>
*outcome may be equal to: ALI, AKI, MYOCARD


<br>
<br>
<br>
<a name="t9"></a> <hr />
<br>
<br>
<br>

#### FlowChart.csv

<!--[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/FlowChart.csv)-->

Every row refers to an exclusion criterion
<table>
<thead>
<tr><th>Variable name </th><th>	Description</th><th>	Vocabulary</th><th>	Format</th><th>	Notes</th></tr>
</thead>
<body>
<tr><td>A_sex_or_birth_date_missing</td><td>	Quality check: sex or birth date mssing</td><td>	0 = to be included
1= to be excluded</td><td>	integer</td><td>	</td></tr>
<tr><td>B_birth_date_absurd</td><td>	Quality check: birth date absurd</td><td>	0 = to be included
1= to be excluded</td><td>	integer</td><td>	</td></tr>
<tr><td>C_not_female</td><td>	The person is not female</td><td>	0 = to be included
1= to be excluded</td><td>	integer</td><td>	</td></tr>
<tr><td>D_not_in_fertile_age_at_study_entry_date</td><td>	The female had age less than 12 or higher than 55</td><td>	0 = to be included
1= to be excluded</td><td>	integer</td><td>	</td></tr>
<tr><td>E_insufficient_run_in</td><td>	The person had insufficient look back period</td><td>	0 = to be included
1= to be excluded</td><td>	integer</td><td>	</td></tr>
<tr><td>F_observed_time_no_overlap</td><td>	The observed time of the person did not overlap the study period</td><td>	0 = to be included
1= to be excluded</td><td>	integer</td><td>	</td></tr>
<tr><td>G_no_op_start_date</td><td>	Quality check: no observation period start date recorded</td><td>	0 = to be included
1= to be excluded</td><td>	integer</td><td>	</td></tr>
<tr><td>H_death_before_study_entry</td><td>	The person died before study entry</td><td>	0 = to be included
1= to be excluded</td><td>	integer</td><td>	</td></tr>
<tr><td>N</td><td>	Number of people with the corresponding combination of the previous variables</td><td>	</td><td>	integer</td><td>	</td></tr>
</tbody>
</table>

<br>
<br>
<br>
<hr />
