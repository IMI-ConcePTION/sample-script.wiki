## <a name="inter_list"></a> Data model of the output
<br>

<ul>
<li><a href="#t1">D3_beyond_HOSP_PC_components_<i>OUTCOME</i>.RData</a></li>
<li><a href="#t2">D3_components_<i>OUTCOME</i>.RData</a></li>
<li><a href="#t3">D3_events_<i>OUTCOME</i>.RData</a></li>
<li><a href="#t4">D3_selection_criteria.RData</a></li>
<li><a href="#t5">D3_study_population_DP.RData</a></li>
<li><a href="#t6">D3_study_population_covariates.RData</a></li>
<li><a href="#t7">D4_algorithm_comparison_<i>OUTCOMES</i>_intermediate.RData</a></li>
</ul>



<a name="t1"></a><hr />
<br>
<br>
<br> 





D3_beyond_HOSP_PC_components_<i>OUTCOME</i>.RData:<br>

For each <I>OUTCOME</I>* in <I>TYPE</I>** and in HOSP and PC, during one year of lookback (YYYY-1) and during first study year (YYYY)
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
* <I>OUTCOME</I> may be equal to: ALI, ANAPHYL
** <I>TYPE</I> may be equal to: narrow or broad


<a href="#inter_list"> Data model of intermediate datasets </a> 
<br>
<br>
<br>
<a name="t2"></a><hr />
<br>
<br>
<br>





D3_components_<i>OUTCOME</i>.RData:

<a href="#inter_list"> Data model of intermediate datasets </a> 
<br>
<br>
<br>
<a name="t3"></a><hr />
<br>
<br>
<br>





D3_events_<i>OUTCOME</i>.RData:

<a href="#inter_list"> Data model of intermediate datasets </a> 
<br>
<br>
<br>
<a name="t4"></a><hr />
<br>
<br>
<br>





D3_selection_criteria.RData:

<a href="#inter_list"> Data model of intermediate datasets </a> 
<br>
<br>
<br>
<a name="t5"></a><hr />
<br>
<br>
<br>





D3_study_population_DP.RData:

<a href="#inter_list"> Data model of intermediate datasets </a> 
<br>
<br>
<br>
<a name="t6"></a><hr />
<br>
<br>
<br>





D3_study_population_covariates.RData:

<a href="#inter_list"> Data model of intermediate datasets </a> 
<br>
<br>
<br>
<a name="t7"></a><hr />
<br>
<br>
<br>





D4_algorithm_comparison_<i>OUTCOMES</I>_intermediate.RData:

<a href="#inter_list"> Data model of intermediate datasets </a> 
<hr />
