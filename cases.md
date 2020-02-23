# Directory

ANDES comes with a few test cases in the `cases` folder. Currently, only
the Kundur's 2-area system is tested. More test cases will be added
after supporting more models.

# MATPOWER Cases

MATPOWER power flow cases has been tested in ANDES. All cases are run
with the provided initial values. The numerical library used for sparse
matrix factorization is UMFPACK. The statistics of convergence, number
of iterations, and solution time (including equation, jacobian and
factorization time) are reported in the following table.

<table style="width:90%;">
<colgroup>
<col style="width: 31%" />
<col style="width: 18%" />
<col style="width: 25%" />
<col style="width: 15%" />
</colgroup>
<thead>
<tr class="header">
<th>File Name</th>
<th>Converged?</th>
<th># of Iterations</th>
<th>Time [s]</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>case30.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.022</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case_ACTIVSg500.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.062</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case13659pegase.m</p>
</blockquote></td>
<td>1</td>
<td>5</td>
<td>2.456</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case9Q.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.019</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case_ACTIVSg200.m</p>
</blockquote></td>
<td>1</td>
<td>2</td>
<td>0.026</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case24_ieee_rts.m</p>
</blockquote></td>
<td>1</td>
<td>18</td>
<td>0.053</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case300.m</p>
</blockquote></td>
<td>1</td>
<td>5</td>
<td>0.052</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case6495rte.m</p>
</blockquote></td>
<td>1</td>
<td>5</td>
<td>0.786</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case39.m</p>
</blockquote></td>
<td>1</td>
<td>1</td>
<td>0.011</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case18.m</p>
</blockquote></td>
<td>1</td>
<td>4</td>
<td>0.021</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case_RTS_GMLC.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.021</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case1951rte.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.156</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case6ww.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.014</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case5.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.012</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case69.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.016</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case6515rte.m</p>
</blockquote></td>
<td>1</td>
<td>4</td>
<td>0.757</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case2383wp.m</p>
</blockquote></td>
<td>1</td>
<td>6</td>
<td>0.295</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case30Q.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.016</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case2868rte.m</p>
</blockquote></td>
<td>1</td>
<td>4</td>
<td>0.270</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case1354pegase.m</p>
</blockquote></td>
<td>1</td>
<td>4</td>
<td>0.148</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case2848rte.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.227</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case4_dist.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.012</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case6470rte.m</p>
</blockquote></td>
<td>1</td>
<td>4</td>
<td>0.671</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case2746wp.m</p>
</blockquote></td>
<td>1</td>
<td>4</td>
<td>0.274</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case_SyntheticUSA.m</p>
</blockquote></td>
<td>1</td>
<td>23</td>
<td>48.213</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case118.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.036</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case30pwl.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.019</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case57.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.020</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case89pegase.m</p>
</blockquote></td>
<td>1</td>
<td>5</td>
<td>0.037</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case6468rte.m</p>
</blockquote></td>
<td>1</td>
<td>6</td>
<td>1.265</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case2746wop.m</p>
</blockquote></td>
<td>1</td>
<td>4</td>
<td>0.360</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case85.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.020</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case22.m</p>
</blockquote></td>
<td>1</td>
<td>2</td>
<td>0.015</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case4gs.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.018</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case14.m</p>
</blockquote></td>
<td>1</td>
<td>2</td>
<td>0.015</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case_ACTIVSg10k.m</p>
</blockquote></td>
<td>1</td>
<td>4</td>
<td>1.398</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case2869pegase.m</p>
</blockquote></td>
<td>1</td>
<td>6</td>
<td>0.642</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case_ieee30.m</p>
</blockquote></td>
<td>1</td>
<td>2</td>
<td>0.015</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case2737sop.m</p>
</blockquote></td>
<td>1</td>
<td>5</td>
<td>0.550</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case9target.m</p>
</blockquote></td>
<td>1</td>
<td>5</td>
<td>0.028</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case1888rte.m</p>
</blockquote></td>
<td>1</td>
<td>2</td>
<td>0.159</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case145.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.044</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case_ACTIVSg2000.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.294</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case_ACTIVSg70k.m</p>
</blockquote></td>
<td>1</td>
<td>15</td>
<td>25.600</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case9241pegase.m</p>
</blockquote></td>
<td>1</td>
<td>6</td>
<td>1.983</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case9.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.019</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case141.m</p>
</blockquote></td>
<td>1</td>
<td>3</td>
<td>0.018</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case_ACTIVSg25k.m</p>
</blockquote></td>
<td>1</td>
<td>7</td>
<td>4.256</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>case3375wp.m</p>
</blockquote></td>
<td>0</td>
<td><ul>
<li></li>
</ul></td>
<td>0.250</td>
</tr>
<tr class="even">
<td><blockquote>
<p>case3120sp.m</p>
</blockquote></td>
<td>0</td>
<td><ul>
<li></li>
</ul></td>
<td>0.167</td>
</tr>
</tbody>
</table>
