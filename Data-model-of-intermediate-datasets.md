## <a name="main_list"></a> Data model of intermediate datasets
<br>

### Intermediate datasets

<ul>
<li><a href="#t2_1">D3_components_<i>OUTCOME</i>.RData</a></li>
<li><a href="#t2_2">D3_events_ALL_OUTCOMES.RData</a></li>
<li><a href="#t2_3">D3_selection_criteria.RData</a></li>
<li><a href="#t2_4">D3_study_population_covariates.RData</a></li>
<li><a href="#t2_5">D4_algorithm_comparison_<i>OUTCOMES</i>_intermediate.RData</a></li>
</ul>

### Preliminary datasets

<ul>
<li>...</li>
<li><a href="#t2_6">D3_events_<i>OUTCOME_TYPE</i>.RData</a></li>
<li><a href="#t2_7">D3_study_population_DP.RData</a></li>
</ul>

<br>
<br>
<br>
<a name="t2_1"></a><hr />
<br>
<br>
<br> 


#### D3_components_<i>OUTCOME</i>.RData

[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_components_ANAPHYL.RData)

For each <I>OUTCOME</I>* in <I>TYPE</I>** and in HOSP and PC, during one year of lookback (YYYY-1) and during first study year (YYYY).

<table>
<thead>
<tr><th>Variable</th><th>Description</th><th>Vocabulary</th><th>Format</th><th>Notes</th></tr>
</thead>
<tbody>

<tr><td>person_id</td><td>	unique person identifier</td><td>	from cdm</td><td>	</td><td>	</td></tr>
<tr><td>study_entry_date</td><td>	date at which subject enters the study, based upon study period, observation periods, and inclusion criteria</td><td>	yyyymmdd</td><td>  	date</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_HOSP_YYYY</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during first study year</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_PC_YYYY</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during first study year</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_HOSP_YYYY-1</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during one year of lookback</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_PC_YYYY-1</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during one year of lookback</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >


</tbody>
</table>
* <I>OUTCOME</I> may be equal to: ALI, ANAPHYL <br>
** <I>TYPE</I> may be equal to: narrow or broad


<a href="#main_list"> Back to list </a> 


<br>
<br>
<br>
<a name="t2_2"></a><hr/>
<br>
<br>
<br> 


#### D3_events_ALL_OUTCOMES.RData

[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_events_ALL_OUTCOMES.RData)

UO: each person_id for each different name_event

<table>
<thead>
<tr><th>Variable</th><th>Description</th><th>Vocabulary</th><th>Format</th><th>Notes</th></tr>
</thead>
<tbody>

<tr><td> person_id </td><td>	unique person identifier </td><td>	from cdm </td><td>	</td><td>	</td></tr>
<tr><td> name_event </td><td>	Name of the event experienced </td><td>	</td><td>	string </td><td>	</td></tr>
<tr><td> date_event </td><td>	date at which the subject experiences the event </td><td>	 yyyy-mm-dd  </td><td>	date </td><td>	</td></tr>

</tbody>
</table>

<a href="#main_list"> Back to list </a> 


<br>
<br>
<br>
<a name="t2_3"></a><hr />
<br>
<br>
<br>





#### D3_selection_criteria.RData

[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_selection_criteria.RData)

Unit of observation: all PERSONS

<table>
<thead>
<tr><th>Variable</th><th>Description</th><th>Vocabulary</th><th>Format</th><th>Notes</th></tr>
</thead>
<tbody>

<tr><td>person_id</td><td>	unique person identifier</td><td>	from cdm</td><td>	</td><td>	</td></tr >
<tr><td>sex</td><td>	sex at instance creation</td><td>	from cdm</td><td>	</td><td>	</td></tr >
<tr><td>date_of_birth</td><td>	date of birth</td><td>	yyyymmdd</td><td>	date</td><td>	</td></tr >
<tr><td>date_of_death</td><td>	date of death</td><td>	yyyymmdd</td><td>	date</td><td>	</td></tr >
<tr><td>study_entry_date</td><td>	date at which subject enters the study, based upon study period, observation periods, and inclusion criteria</td><td>	yyyymmdd</td><td>	date</td><td>	</td></tr >
<tr><td>study_exit_date</td><td>	date at which subject exits the study, based upon study period, observation periods, and inclusion criteria</td><td>	yyyymmdd</td><td>	date</td><td>	</td></tr >
<tr><td>age_at_study_entry</td><td>	age at study_entry_date</td><td>	</td><td>	integer</td><td>	</td></tr >
<tr><td>sex_or_birth_date_missing</td><td>	sex or birth date mssing</td><td>	0 = to be included<br>
1= to be excluded</td><td>	integer</td><td>	</td></tr >
<tr><td>birth_date_absurd       </td><td>              
	quality check: birth date absurd</td><td>	0=no<br>
1=yes</td><td>	Binary</td><td>	</td></tr >
<tr><td>not_female</td><td>	person is not female</td><td>	0=no<br>
1=yes</td><td>	binary</td><td>	</td></tr >
<tr><td>not_in_fertile_age_at_study_entry_date</td><td>	person who had age less than 12 or higher than 55</td><td>	0=no<br>
1=yes</td><td>	binary</td><td>	</td></tr >
<tr><td>insufficient_run_in         </td><td>          
	person had insufficient look back period</td><td>	0=no<br>
1=yes</td><td>	binary</td><td>	</td></tr >
<tr><td>observed_time_no_overlap </td><td>            
	the observed time of the person did not overlap the study period</td><td>	0=no<br>
1=yes</td><td>	binary</td><td>	</td></tr >
<tr><td>no_op_start_date          </td><td>        	quality check: no observation period start date recorded</td><td>	0=no<br>
1=yes</td><td>	binary</td><td>	</td></tr >
<tr><td>death_before_study_entry </td><td>           	person died before study entry</td><td>	0=no<br>
1=yes</td><td>	binary</td><td>	</td></tr >


</tbody>
</table>

<a href="#main_list"> Back to list </a> 


<br>
<br>
<br>
<a name="t2_4"></a><hr />
<br>
<br>
<br>





#### D3_study_population_covariates.RData

[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_study_population_covariates.RData)

Unit of observation: persons in the study population <br>
Observations: once <br>
Study variables: study entry date, covariates at baseline <br>

<table>
<thead>
<tr><th>Variable</th><th>Description</th><th>Vocabulary</th><th>Format</th><th>Notes</th></tr>
</thead>
<tbody>

<tr><td>person_id</td><td>	unique person identifier</td><td>	from cdm</td><td>	</td><td>	</td></tr >
<tr><td>study_entry_date</td><td>	date at which subject enters the study, based upon study period, observation periods, and inclusion criteria</td><td>	yyyymmdd  </td><td>	date</td><td>	</td></tr >
<tr><td><I>COVARIATE</I>_at_study_entry</td><td>	whether the person had <I>COVARIATE</I> recorded during one year of lookback</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >
</tbody>
</table>
**** <i>COVARIATE</I> in CV, COVCOPD, COVCKD, COVDIAB <br>

<a href="#main_list"> Back to list </a> 


<br>
<br>
<br>
<a name="t2_5"></a><hr />
<br>
<br>
<br>





#### D4_algorithm_comparison_<i>OUTCOMES</I>_intermediate.RData

[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D4_algorithm_comparison_ANAPHYL_intermediate.RData)

<table>
<thead>
<tr><th>Variable</th><th>Description</th><th>Vocabulary</th><th>Format</th><th>Notes</th></tr>
</thead>
<tbody>

<tr><td>person_id</td><td>	unique person identifier</td><td>	from cdm</td><td>	</td><td>	</td></tr >
<tr><td>study_entry_date</td><td>	date at which subject enters the study, based upon study period, observation periods, and inclusion criteria</td><td>	yyyymmdd  </td><td>	date</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_HOSP_YYYY</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during first study year</td><td>	0= no
<br>1= yes </td><td>	binary</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_PC_YYYY</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during first study year</td><td>	0= no
<br>1= yes </td><td>	binary</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_HOSP_YYYY-1</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during one year of lookback</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_PC_YYYY-1</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during one year of lookback</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >
<tr><td>todrop</td><td>	</td><td>	1= person to drop <br>
0= person to keep</td><td>	binary</td><td>	</td></tr >
<tr><td>alg<I>COMP</I></td><td>	1=  for those sucjects who had at least one <I>COMP</I> >0 in the previous year
0= otherwise</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >

</tbody>
</table> 
*****<I>COMP</I> may vary in values of Composites (i.e. “5: 1 OR 3”, “6: 1 OR 2”,..)

<a href="#main_list"> Back to list </a> 

<br>
<br>
<br>
<a name="t2_6"></a><hr />
<br>
<br>
<br>





#### D3_events_<i>OUTCOME_TYPE</i>.RData

[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_events_ANAPHYL_possible.RData)

For each <I>OUTCOME</I>* in <I>TYPE</I>** and in HOSP and PC, during one year of lookback (YYYY-1) and during first study year (YYYY)

<table>
<thead>
<tr><th>Variable</th><th>Description</th><th>Vocabulary</th><th>Format</th><th>Notes</th></tr>
</thead>
<tbody>

<tr><td>person_id</td><td>	unique person identifier</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>date</td><td>	</td><td>	yyyymmdd</td><td>  	date</td><td>	</td></tr >
<tr><td>end_date_record</td><td>	</td><td>	yyyymmdd  </td><td>	date</td><td>	</td></tr >
<tr><td>codvar</td><td>	All the codes in the concept set</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>event_record_vocabulary</td><td>	</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>text_linked_to_event_code</td><td>	</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>event_free_text</td><td>	</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>present_on_admission</td><td>	</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>meaning_of_event</td><td>	</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>origin_of_event</td><td>	</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>visit_occurrence_id </td><td> 	</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>Col</td><td>	</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>Table_cdm</td><td>	</td><td>	from cdm</td><td>	string</td><td>	</td></tr >
<tr><td>study_entry_date</td><td>	date at which subject enters the study, based upon study period, observation periods, and inclusion criteria</td><td>	yyyymmdd</td><td>	date</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_HOSP_YYYY</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during first study year</td><td>	0= no
<br>1= yes </td><td>	binary</td><td>	</td></tr >
<br><tr><td><I>OUTCOME_TYPE</I>_PC_YYYY</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during first study year</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_HOSP_YYYY-1</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during one year of lookback</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >
<tr><td><I>OUTCOME_TYPE</I>_PC_YYYY-1</td><td>	whether the person had <I>OUTCOME_TYPE</I> recorded during one year of lookback</td><td>	0= no<br>
1= yes </td><td>	binary</td><td>	</td></tr >

</tbody>
</table>

*<I>OUTCOME</I> may be equal to: ALI, ANAPHYL <br>
** <I>TYPE</I> may be equal to: narrow or broad

<a href="#main_list"> Back to list </a> 
<br>
<br>
<br>


<a name="t2_7"></a><hr />
<br>
<br>
<br>





#### D3_study_population_DP.RData

[Example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_study_population_DP.RData)

All <i>DP</i> variables at study entry of all PERSONS in study 
<table>
<thead>
<tr><th>Variable</th><th>Description</th><th>Vocabulary</th><th>Format</th><th>Notes</th></tr>
</thead>
<tbody>

<tr><td>person_id</td><td>	unique person identifier</td><td>	from cdm</td><td>	</td><td>	</td></tr >
<tr><td>study_entry_date</td><td>	date at which subject enters the study, based upon study period, observation periods, and inclusion criteria</td><td>	yyyymmdd  </td><td>	date</td><td>	</td></tr >
<tr><td><i>DP</i>_at_study_entry</td><td>	whether the person had xxx recorded during one year of lookback</td><td>	0=no<br>
1=yes </td><td>	binary</td><td>	</td></tr >


</tbody>
</table>

*** <i>DP</i> in DRUGS_conceptsets may be: DP_CVD, DP_COVCKD, DP_COVCOPD, DP_COVDIAB <br>
<a href="#main_list"> Back to list </a> 
<br>
<br>
<br>