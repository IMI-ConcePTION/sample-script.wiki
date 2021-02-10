### Data model of the output
[D3_beyond_HOSP_PC_components_outcome.csv](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D3_beyond_HOSP_PC_components_AKI.csv)

For each outcome* this table counts the subjects who are picked by whichever combination of type (among narrow and possible) and meaning. This component analysis is complementary to the component specified in the SAP, which cannot be applied since we have no DAP with both PC and HOSP

|Variable name 	|Description   	|Vocabulary   	|Format	        |Notes          |
|--------------|----------------------------------------------------|---|---|---|
|to_drop	|1=  for those sucjects who had at least one component >0  in the previous year <br> 0= otherwise | 1= person to drop <br> 0= person to keep |binary||	
|N|	Number of subjects|	|	integer|

*outcome may be equal to: ALI, AKI, MYOCARD


[D3_beyond_HOSP_PC_components_outcome.csv](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D3_beyond_HOSP_PC_components_AKI.csv)
<table>
<thead>
<tr><th> Variable name </th><th> Description </th><th> Vocabulary </th><th> Format </th><th> Notes </th></tr>
</thead>
<tbody>

<tr><td> to_drop </td><td>1=  for those sucjects who had at least one component >0  in the previous year <br> 0= otherwise </td><td> 1= person to drop <br> 0= person to keep  </td><td> binary </td><td> </td></tr>

<tr><td> N </td><td>Number of subjects </td><td>  </td><td> integer </td><td>  </td></tr>

</tbody>
</table>
