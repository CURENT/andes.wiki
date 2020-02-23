# ACLine

Common Parameters: u, name

Available models: [Line](#line)

## Line

Group [ACLine](#acline)

Parameters

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 15%" />
<col style="width: 36%" />
<col style="width: 9%" />
<col style="width: 8%" />
<col style="width: 10%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>bus1</p>
</blockquote></td>
<td></td>
<td>idx of from bus</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>bus2</p>
</blockquote></td>
<td></td>
<td>idx of to bus</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Sn</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>n</em></sub></span></td>
<td>Power rating</td>
<td>100</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="even">
<td><blockquote>
<p>fn</p>
</blockquote></td>
<td><span class="math inline"><em>f</em></span></td>
<td>rated frequency</td>
<td>60</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Vn1</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>n</em>1</sub></span></td>
<td>AC voltage rating</td>
<td>110</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Vn2</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>n</em>2</sub></span></td>
<td>rated voltage of bus2</td>
<td>110</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>r</p>
</blockquote></td>
<td><span class="math inline"><em>r</em></span></td>
<td>connection line resistance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em></span></td>
<td>connection line reactance</td>
<td>0.000</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>b</p>
</blockquote></td>
<td></td>
<td>shared shunt susceptance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>g</p>
</blockquote></td>
<td></td>
<td>shared shunt conductance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>b1</p>
</blockquote></td>
<td><span class="math inline"><em>b</em><sub>1</sub></span></td>
<td>from-side susceptance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>g1</p>
</blockquote></td>
<td><span class="math inline"><em>g</em><sub>1</sub></span></td>
<td>from-side conductance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>b2</p>
</blockquote></td>
<td><span class="math inline"><em>b</em><sub>2</sub></span></td>
<td>to-side susceptance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>g2</p>
</blockquote></td>
<td><span class="math inline"><em>g</em><sub>2</sub></span></td>
<td>to-side conductance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>trans</p>
</blockquote></td>
<td></td>
<td>transformer branch flag</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>tap</p>
</blockquote></td>
<td><span class="math inline"><em>t</em><sub><em>a</em><em>p</em></sub></span></td>
<td>transformer branch tap ratio</td>
<td>1</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>phi</p>
</blockquote></td>
<td><span class="math inline"><em>ϕ</em></span></td>
<td>transformer branch phase shift in rad</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>owner</p>
</blockquote></td>
<td></td>
<td>owner code</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>xcoord</p>
</blockquote></td>
<td></td>
<td>x coordinates</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>ycoord</p>
</blockquote></td>
<td></td>
<td>y coordinates</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 37%" />
<col style="width: 7%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a1</p>
</blockquote></td>
<td><span class="math inline"><em>a</em><sub>1</sub></span></td>
<td></td>
<td>phase angle of the from bus</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>a2</p>
</blockquote></td>
<td><span class="math inline"><em>a</em><sub>2</sub></span></td>
<td></td>
<td>phase angle of the to bus</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v1</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub>1</sub></span></td>
<td></td>
<td>voltage magnitude of the from bus</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>v2</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub>2</sub></span></td>
<td></td>
<td>voltage magnitude of the to bus</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 2%" />
<col style="width: 6%" />
<col style="width: 86%" />
<col style="width: 4%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a1</p>
</blockquote></td>
<td><span class="math inline"><em>a</em><sub>1</sub></span></td>
<td><span class="math inline">$u \left(- \frac{v_{1} v_{2} \left(- b_{hk} \sin{\left(\phi - a_{1} + a_{2} \right)} + g_{hk} \cos{\left(\phi - a_{1} + a_{2} \right)}\right)}{t_{ap}} + \frac{v_{1}^{2} \left(g_{h} + g_{hk}\right)}{t_{ap}^{2}}\right)$</span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>a2</p>
</blockquote></td>
<td><span class="math inline"><em>a</em><sub>2</sub></span></td>
<td><span class="math inline">$u \left(v_{2}^{2} \left(g_{h} + g_{hk}\right) - \frac{v_{1} v_{2} \left(b_{hk} \sin{\left(\phi - a_{1} + a_{2} \right)} + g_{hk} \cos{\left(\phi - a_{1} + a_{2} \right)}\right)}{t_{ap}}\right)$</span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v1</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub>1</sub></span></td>
<td><span class="math inline">$u \left(- \frac{v_{1} v_{2} \left(- b_{hk} \cos{\left(\phi - a_{1} + a_{2} \right)} - g_{hk} \sin{\left(\phi - a_{1} + a_{2} \right)}\right)}{t_{ap}} - \frac{v_{1}^{2} \left(b_{h} + b_{hk}\right)}{t_{ap}^{2}}\right)$</span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>v2</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub>2</sub></span></td>
<td><span class="math inline">$u \left(- v_{2}^{2} \left(b_{h} + b_{hk}\right) + \frac{v_{1} v_{2} \left(b_{hk} \cos{\left(\phi - a_{1} + a_{2} \right)} - g_{hk} \sin{\left(\phi - a_{1} + a_{2} \right)}\right)}{t_{ap}}\right)$</span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

Services

<table style="width:100%;">
<colgroup>
<col style="width: 7%" />
<col style="width: 19%" />
<col style="width: 55%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>gh</p>
</blockquote></td>
<td><span class="math inline"><em>g</em><sub><em>h</em></sub></span></td>
<td><span class="math inline">0.5<em>g</em> + <em>g</em><sub>1</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>bh</p>
</blockquote></td>
<td><span class="math inline"><em>b</em><sub><em>h</em></sub></span></td>
<td><span class="math inline">0.5<em>b</em> + <em>b</em><sub>1</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>gk</p>
</blockquote></td>
<td><span class="math inline"><em>g</em><sub><em>k</em></sub></span></td>
<td><span class="math inline">0.5<em>g</em> + <em>g</em><sub>2</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>bk</p>
</blockquote></td>
<td><span class="math inline"><em>b</em><sub><em>k</em></sub></span></td>
<td><span class="math inline">0.5<em>b</em> + <em>b</em><sub>2</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>yh</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>h</em></sub></span></td>
<td><span class="math inline"><em>u</em>(<em>i</em><em>b</em><sub><em>h</em></sub>+<em>g</em><sub><em>h</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>yk</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>k</em></sub></span></td>
<td><span class="math inline"><em>u</em>(<em>i</em><em>b</em><sub><em>k</em></sub>+<em>g</em><sub><em>k</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>yhk</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>h</em><em>k</em></sub></span></td>
<td><span class="math inline">$\frac{u}{r + i x}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>ghk</p>
</blockquote></td>
<td><span class="math inline"><em>g</em><sub><em>h</em><em>k</em></sub></span></td>
<td><span class="math inline">re (<em>y</em><sub><em>h</em><em>k</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>bhk</p>
</blockquote></td>
<td><span class="math inline"><em>b</em><sub><em>h</em><em>k</em></sub></span></td>
<td><span class="math inline">im (<em>y</em><sub><em>h</em><em>k</em></sub>)</span></td>
<td>ConstService</td>
</tr>
</tbody>
</table>

# ACTopology

Common Parameters: u, name

Common Variables: a, v

Available models: [Bus](#bus)

## Bus

Group [ACTopology](#actopology)

> AC Bus model developed using the symbolic framework Parameters

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 18%" />
<col style="width: 29%" />
<col style="width: 9%" />
<col style="width: 8%" />
<col style="width: 11%" />
<col style="width: 12%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>n</em></sub></span></td>
<td>AC voltage rating</td>
<td>110</td>
<td><em>kV</em></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vmax</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>Voltage upper limit</td>
<td>1.100</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vmin</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>Voltage lower limit</td>
<td>0.900</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>v0</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub>0</sub></span></td>
<td>initial voltage magnitude</td>
<td>1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>a0</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em><sub>0</sub></span></td>
<td>initial voltage phase angle</td>
<td>0</td>
<td><em>rad</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>xcoord</p>
</blockquote></td>
<td></td>
<td>x coordinate (longitude)</td>
<td>0</td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>ycoord</p>
</blockquote></td>
<td></td>
<td>y coordinate (latitude)</td>
<td>0</td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>area</p>
</blockquote></td>
<td></td>
<td>Area code</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>zone</p>
</blockquote></td>
<td></td>
<td>Zone code</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>owner</p>
</blockquote></td>
<td></td>
<td>Owner code</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table>
<colgroup>
<col style="width: 4%" />
<col style="width: 11%" />
<col style="width: 55%" />
<col style="width: 13%" />
<col style="width: 6%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline"><em>θ</em><sub>0</sub>(1−<em>f</em><em>l</em><em>a</em><em>t</em><sub><em>s</em><em>t</em><em>a</em><em>r</em><em>t</em></sub>) + 1.0 ⋅ 10<sup> − 8</sup><em>f</em><em>l</em><em>a</em><em>t</em><sub><em>s</em><em>t</em><em>a</em><em>r</em><em>t</em></sub></span></td>
<td>voltage angle</td>
<td><em>rad</em></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline"><em>V</em><sub>0</sub>(1−<em>f</em><em>l</em><em>a</em><em>t</em><sub><em>s</em><em>t</em><em>a</em><em>r</em><em>t</em></sub>) + <em>f</em><em>l</em><em>a</em><em>t</em><sub><em>s</em><em>t</em><em>a</em><em>r</em><em>t</em></sub></span></td>
<td>voltage magnitude</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
</tbody>
</table>

Equations

<table style="width:79%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 23%" />
<col style="width: 34%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline">0</span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline">0</span></td>
<td>Algeb</td>
</tr>
</tbody>
</table>

# Exciter

> Exciter group for synchronous generators.

Common Parameters: u, name

Common Variables: vout

Available models: [EXDC2](#exdc2)

## EXDC2

Group [Exciter](#exciter)

> EXDC2 model. Parameters

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 16%" />
<col style="width: 35%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 10%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>syn</p>
</blockquote></td>
<td></td>
<td>Synchronous generator idx</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td>mandatory</td>
</tr>
<tr class="even">
<td><blockquote>
<p>TR</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub><em>R</em></sub></span></td>
<td>Sensing time constant</td>
<td>1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>TA</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub><em>A</em></sub></span></td>
<td>Lag time constant in anti-windup lag</td>
<td>0.040</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>TC</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub><em>C</em></sub></span></td>
<td>Lead time constant in lead-lag</td>
<td>1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>TB</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub><em>B</em></sub></span></td>
<td>Lag time constant in lead-lag</td>
<td>1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>TE</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub><em>E</em></sub></span></td>
<td>Exciter integrator time constant</td>
<td>0.800</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>TF1</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub><em>F</em>1</sub></span></td>
<td>Feedback washout time constant</td>
<td>1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="even">
<td><blockquote>
<p>KF1</p>
</blockquote></td>
<td><span class="math inline"><em>K</em><sub><em>F</em>1</sub></span></td>
<td>Feedback washout gain</td>
<td>0.030</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>KA</p>
</blockquote></td>
<td><span class="math inline"><em>K</em><sub><em>A</em></sub></span></td>
<td>Gain in anti-windup lag TF</td>
<td>40</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>KE</p>
</blockquote></td>
<td><span class="math inline"><em>K</em><sub><em>E</em></sub></span></td>
<td>Gain added to saturation</td>
<td>1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>VRMAX</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>R</em><em>M</em><em>A</em><em>X</em></sub></span></td>
<td>Maximum excitation limit</td>
<td>7.300</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>VRMIN</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>R</em><em>M</em><em>I</em><em>N</em></sub></span></td>
<td>Minimum excitation limit</td>
<td>-7.300</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>E1</p>
</blockquote></td>
<td><span class="math inline"><em>E</em><sub>1</sub></span></td>
<td>First saturation point</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>SE1</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>E</em>1</sub></span></td>
<td>Value at first saturation point</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>E2</p>
</blockquote></td>
<td><span class="math inline"><em>E</em><sub>2</sub></span></td>
<td>Second saturation point</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>SE2</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>E</em>2</sub></span></td>
<td>Value at second saturation point</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Ae</p>
</blockquote></td>
<td><span class="math inline"><em>A</em><sub><em>e</em></sub></span></td>
<td>Gain in saturation</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Be</p>
</blockquote></td>
<td><span class="math inline"><em>B</em><sub><em>e</em></sub></span></td>
<td>Exponential coefficient in saturation</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Sn</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>m</em></sub></span></td>
<td>Rated power from generator</td>
<td></td>
<td><em>MVA</em></td>
<td>ExtParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>m</em></sub></span></td>
<td>Rated voltage from generator</td>
<td></td>
<td><em>kV</em></td>
<td>ExtParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>bus</p>
</blockquote></td>
<td><span class="math inline"><em>b</em><em>u</em><em>s</em></span></td>
<td>Bus idx of the generators</td>
<td></td>
<td></td>
<td>ExtParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 14%" />
<col style="width: 18%" />
<col style="width: 43%" />
<col style="width: 7%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>vp</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>p</em></sub></span></td>
<td><span class="math inline"><em>v</em><sub><em>f</em>0</sub></span></td>
<td>Voltage after saturation feedback, before speed term</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>LS_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>S</em></sub></span></td>
<td><span class="math inline">1.0<em>V</em></span></td>
<td>State in lag transfer function</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>LL_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>L</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>i</em></sub></span></td>
<td>State in lead-lag transfer function</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>LA_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>A</em></sub></span></td>
<td><span class="math inline"><em>K</em><sub><em>A</em></sub><em>y</em><sub><em>L</em><em>L</em></sub></span></td>
<td>State in lag transfer function</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>W_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>W</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>p</em></sub></span></td>
<td>State in washout filter</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td></td>
<td>Generator speed</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vout</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>o</em><em>u</em><em>t</em></sub></span></td>
<td><span class="math inline"><em>v</em><sub><em>f</em>0</sub></span></td>
<td>Exciter final output voltage</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Se</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>e</em></sub></span></td>
<td><span class="math inline"><em>S</em><sub><em>e</em>0</sub></span></td>
<td>Saturation output</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vref</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>r</em><em>e</em><em>f</em>0</sub></span></td>
<td>Reference voltage input</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vi</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>i</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>b</em>0</sub></span></td>
<td>Total input voltages</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>LL_y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>L</em><em>L</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>i</em></sub></span></td>
<td>Output of lead-lag transfer function</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>W_y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>W</em></sub></span></td>
<td><span class="math inline">0</span></td>
<td>Output of washout filter</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vf</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>f</em></sub></span></td>
<td></td>
<td>Excitation field voltage to generator</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td></td>
<td>Bus voltage phase angle</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td></td>
<td>Bus voltage magnitude</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 15%" />
<col style="width: 67%" />
<col style="width: 9%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>vp</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>p</em></sub></span></td>
<td><span class="math inline">$\frac{- K_{E} V_{p} - S_{e} V_{p} + x'_{LA}}{T_{E}}$</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>LS_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>S</em></sub></span></td>
<td><span class="math inline">$\frac{1.0 V - x'_{LS}}{T_{R}}$</span></td>
<td>State</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>LL_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>L</em></sub></span></td>
<td><span class="math inline">$\frac{V_{i} - x'_{LL}}{T_{B}}$</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>LA_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>A</em></sub></span></td>
<td><span class="math inline">$\frac{LA_{lim zi} \left(K_{A} y_{LL} - x'_{LA}\right)}{T_{A}}$</span></td>
<td>State</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>W_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>W</em></sub></span></td>
<td><span class="math inline">$\frac{V_{p} - x'_{W}}{T_{F1}}$</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td><span class="math inline">0</span></td>
<td>ExtState</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vout</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>o</em><em>u</em><em>t</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>p</em></sub><em>ω</em> − <em>v</em><sub><em>o</em><em>u</em><em>t</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Se</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>e</em></sub></span></td>
<td><span class="math inline"><em>A</em><sub><em>e</em></sub><em>e</em><sup><em>B</em><sub><em>e</em></sub><em>v</em><sub><em>o</em><em>u</em><em>t</em></sub></sup> − <em>S</em><sub><em>e</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vref</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>r</em><em>e</em><em>f</em>0</sub> − <em>V</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vi</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>i</em></sub></span></td>
<td><span class="math inline"> − <em>V</em><sub><em>i</em></sub> + <em>V</em><sub><em>r</em><em>e</em><em>f</em></sub> − <em>x</em>′<sub><em>L</em><em>S</em></sub> − <em>y</em><sub><em>W</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>LL_y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>L</em><em>L</em></sub></span></td>
<td><span class="math inline">$x'_{LL} - y_{LL} + \frac{T_{C} \left(V_{i} - x'_{LL}\right)}{T_{B}}$</span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>W_y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>W</em></sub></span></td>
<td><span class="math inline">(<em>K</em><sub><em>F</em>1</sub>/<em>T</em><sub><em>F</em>1</sub>)<sub><em>W</em></sub>(<em>V</em><sub><em>p</em></sub>−<em>x</em>′<sub><em>W</em></sub>) − <em>y</em><sub><em>W</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vf</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>f</em></sub></span></td>
<td><span class="math inline"><em>u</em>(−<em>v</em><sub><em>f</em>0</sub>+<em>v</em><sub><em>o</em><em>u</em><em>t</em></sub>)</span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline">0</span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline">0</span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

Services

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 30%" />
<col style="width: 45%" />
<col style="width: 15%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Se0</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>e</em>0</sub></span></td>
<td><span class="math inline"><em>A</em><sub><em>e</em></sub><em>e</em><sup><em>B</em><sub><em>e</em></sub><em>v</em><sub><em>f</em>0</sub></sup></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vr0</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>r</em>0</sub></span></td>
<td><span class="math inline"><em>v</em><sub><em>f</em>0</sub>(<em>K</em><sub><em>E</em></sub>+<em>S</em><sub><em>e</em>0</sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vb0</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>b</em>0</sub></span></td>
<td><span class="math inline">$\frac{V_{r0}}{K_{A}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vref0</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>r</em><em>e</em><em>f</em>0</sub></span></td>
<td><span class="math inline"><em>V</em> + <em>V</em><sub><em>b</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>W_KT</p>
</blockquote></td>
<td><span class="math inline">(<em>K</em><sub><em>F</em>1</sub>/<em>T</em><sub><em>F</em>1</sub>)<sub><em>W</em></sub></span></td>
<td><span class="math inline">$\frac{K_{F1}}{T_{F1}}$</span></td>
<td>ConstService</td>
</tr>
</tbody>
</table>

Discrete

<table style="width:68%;">
<colgroup>
<col style="width: 13%" />
<col style="width: 26%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>LA_lim</p>
</blockquote></td>
<td><span class="math inline"><em>l</em><em>i</em><em>m</em><sub><em>L</em><em>A</em></sub></span></td>
<td>AntiWindupLimiter</td>
</tr>
</tbody>
</table>

# StaticGen

> Static generator group for power flow calculation

Common Parameters: u, name, p0, q0

Common Variables: p, q, a, v

Available models: [PV](#pv), [Slack](#slack)

## PV

Group [StaticGen](#staticgen)

Parameters

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 16%" />
<col style="width: 37%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 10%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Sn</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>n</em></sub></span></td>
<td>Power rating</td>
<td>100</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>n</em></sub></span></td>
<td>AC voltage rating</td>
<td>110</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>bus</p>
</blockquote></td>
<td></td>
<td>the idx of the installed bus</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>busr</p>
</blockquote></td>
<td></td>
<td>the idx of remotely controlled bus</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>p0</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><sub>0</sub></span></td>
<td>active power set point in system base</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>q0</p>
</blockquote></td>
<td><span class="math inline"><em>q</em><sub>0</sub></span></td>
<td>reactive power set point in system base</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>pmax</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>maximum active power in system base</td>
<td>999</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>pmin</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>minimum active power in system base</td>
<td>-1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>qmax</p>
</blockquote></td>
<td><span class="math inline"><em>q</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>maximim reactive power in system base</td>
<td>999</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>qmin</p>
</blockquote></td>
<td><span class="math inline"><em>q</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>minimum reactive power in system base</td>
<td>-999</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v0</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub>0</sub></span></td>
<td>voltage set point</td>
<td>1</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>vmax</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>maximum voltage voltage</td>
<td>1.400</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vmin</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>minimum allowed voltage</td>
<td>0.600</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>ra</p>
</blockquote></td>
<td><span class="math inline"><em>r</em><sub><em>a</em></sub></span></td>
<td>armature resistance</td>
<td>0.010</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>xs</p>
</blockquote></td>
<td><span class="math inline"><em>x</em><sub><em>s</em></sub></span></td>
<td>armature reactance</td>
<td>0.300</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table>
<colgroup>
<col style="width: 6%" />
<col style="width: 16%" />
<col style="width: 15%" />
<col style="width: 34%" />
<col style="width: 8%" />
<col style="width: 16%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>p</p>
</blockquote></td>
<td><span class="math inline"><em>p</em></span></td>
<td><span class="math inline"><em>p</em><sub>0</sub></span></td>
<td>actual active power generation</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>q</p>
</blockquote></td>
<td><span class="math inline"><em>q</em></span></td>
<td><span class="math inline"><em>q</em><sub>0</sub></span></td>
<td>actual reactive power generation</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline"><em>v</em><sub>0</sub></span></td>
<td></td>
<td></td>
<td>v_str,v_setter</td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 3%" />
<col style="width: 9%" />
<col style="width: 80%" />
<col style="width: 6%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>p</p>
</blockquote></td>
<td><span class="math inline"><em>p</em></span></td>
<td><span class="math inline"><em>u</em>(−<em>p</em>+<em>p</em><sub>0</sub>)</span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>q</p>
</blockquote></td>
<td><span class="math inline"><em>q</em></span></td>
<td><span class="math inline"><em>u</em>(<em>z</em><sub><em>i</em></sub><sup><em>q</em><em>l</em><em>i</em><em>m</em></sup>(−<em>V</em>+<em>v</em><sub>0</sub>)+<em>z</em><sub><em>l</em></sub><sup><em>q</em><em>l</em><em>i</em><em>m</em></sup>(−<em>q</em>+<em>q</em><sub><em>m</em><em>i</em><em>n</em></sub>)+<em>z</em><sub><em>u</em></sub><sup><em>q</em><em>l</em><em>i</em><em>m</em></sup>(−<em>q</em>+<em>q</em><sub><em>m</em><em>a</em><em>x</em></sub>))</span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline"> − <em>p</em><em>u</em></span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline"> − <em>q</em><em>u</em></span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

Discrete

<table style="width:54%;">
<colgroup>
<col style="width: 11%" />
<col style="width: 20%" />
<col style="width: 22%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>qlim</p>
</blockquote></td>
<td><span class="math inline"><em>q</em><em>l</em><em>i</em><em>m</em></span></td>
<td>SortedLimiter</td>
</tr>
</tbody>
</table>

## Slack

Group [StaticGen](#staticgen)

Parameters

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 16%" />
<col style="width: 37%" />
<col style="width: 8%" />
<col style="width: 7%" />
<col style="width: 10%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Sn</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>n</em></sub></span></td>
<td>Power rating</td>
<td>100</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>n</em></sub></span></td>
<td>AC voltage rating</td>
<td>110</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>bus</p>
</blockquote></td>
<td></td>
<td>the idx of the installed bus</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>busr</p>
</blockquote></td>
<td></td>
<td>the idx of remotely controlled bus</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>p0</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><sub>0</sub></span></td>
<td>active power set point in system base</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>q0</p>
</blockquote></td>
<td><span class="math inline"><em>q</em><sub>0</sub></span></td>
<td>reactive power set point in system base</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>pmax</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>maximum active power in system base</td>
<td>999</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>pmin</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>minimum active power in system base</td>
<td>-1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>qmax</p>
</blockquote></td>
<td><span class="math inline"><em>q</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>maximim reactive power in system base</td>
<td>999</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>qmin</p>
</blockquote></td>
<td><span class="math inline"><em>q</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>minimum reactive power in system base</td>
<td>-999</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v0</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub>0</sub></span></td>
<td>voltage set point</td>
<td>1</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>vmax</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>maximum voltage voltage</td>
<td>1.400</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vmin</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>minimum allowed voltage</td>
<td>0.600</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>ra</p>
</blockquote></td>
<td><span class="math inline"><em>r</em><sub><em>a</em></sub></span></td>
<td>armature resistance</td>
<td>0.010</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>xs</p>
</blockquote></td>
<td><span class="math inline"><em>x</em><sub><em>s</em></sub></span></td>
<td>armature reactance</td>
<td>0.300</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>a0</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em><sub>0</sub></span></td>
<td>reference angle set point</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table>
<colgroup>
<col style="width: 6%" />
<col style="width: 16%" />
<col style="width: 18%" />
<col style="width: 33%" />
<col style="width: 8%" />
<col style="width: 16%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>p</p>
</blockquote></td>
<td><span class="math inline"><em>p</em></span></td>
<td><span class="math inline"><em>p</em><sub>0</sub></span></td>
<td>actual active power generation</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>q</p>
</blockquote></td>
<td><span class="math inline"><em>q</em></span></td>
<td><span class="math inline"><em>q</em><sub>0</sub></span></td>
<td>actual reactive power generation</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline"><em>θ</em><sub>0</sub></span></td>
<td></td>
<td></td>
<td>v_str,v_setter</td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline"><em>v</em><sub>0</sub></span></td>
<td></td>
<td></td>
<td>v_str,v_setter</td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 3%" />
<col style="width: 8%" />
<col style="width: 81%" />
<col style="width: 5%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>p</p>
</blockquote></td>
<td><span class="math inline"><em>p</em></span></td>
<td><span class="math inline"><em>u</em>(<em>z</em><sub><em>i</em></sub><sup><em>p</em><em>l</em><em>i</em><em>m</em></sup>(−<em>θ</em>+<em>θ</em><sub>0</sub>)+<em>z</em><sub><em>l</em></sub><sup><em>p</em><em>l</em><em>i</em><em>m</em></sup>(−<em>p</em>+<em>p</em><sub><em>m</em><em>i</em><em>n</em></sub>)+<em>z</em><sub><em>u</em></sub><sup><em>p</em><em>l</em><em>i</em><em>m</em></sup>(−<em>p</em>+<em>p</em><sub><em>m</em><em>a</em><em>x</em></sub>))</span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>q</p>
</blockquote></td>
<td><span class="math inline"><em>q</em></span></td>
<td><span class="math inline"><em>u</em>(<em>z</em><sub><em>i</em></sub><sup><em>q</em><em>l</em><em>i</em><em>m</em></sup>(−<em>V</em>+<em>v</em><sub>0</sub>)+<em>z</em><sub><em>l</em></sub><sup><em>q</em><em>l</em><em>i</em><em>m</em></sup>(−<em>q</em>+<em>q</em><sub><em>m</em><em>i</em><em>n</em></sub>)+<em>z</em><sub><em>u</em></sub><sup><em>q</em><em>l</em><em>i</em><em>m</em></sup>(−<em>q</em>+<em>q</em><sub><em>m</em><em>a</em><em>x</em></sub>))</span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline"> − <em>p</em><em>u</em></span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline"> − <em>q</em><em>u</em></span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

Discrete

<table style="width:54%;">
<colgroup>
<col style="width: 11%" />
<col style="width: 20%" />
<col style="width: 22%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>qlim</p>
</blockquote></td>
<td><span class="math inline"><em>q</em><em>l</em><em>i</em><em>m</em></span></td>
<td>SortedLimiter</td>
</tr>
<tr class="even">
<td><blockquote>
<p>plim</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><em>l</em><em>i</em><em>m</em></span></td>
<td>SortedLimiter</td>
</tr>
</tbody>
</table>

# StaticLoad

> Static load group.

Common Parameters: u, name

Available models: [PQ](#pq)

## PQ

Group [StaticLoad](#staticload)

Parameters

<table style="width:100%;">
<colgroup>
<col style="width: 7%" />
<col style="width: 15%" />
<col style="width: 38%" />
<col style="width: 8%" />
<col style="width: 7%" />
<col style="width: 10%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>bus</p>
</blockquote></td>
<td></td>
<td>linked bus idx</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td>mandatory</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>n</em></sub></span></td>
<td>AC voltage rating</td>
<td>110</td>
<td><em>kV</em></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>p0</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><sub>0</sub></span></td>
<td>active power load in system base</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>q0</p>
</blockquote></td>
<td><span class="math inline"><em>q</em><sub>0</sub></span></td>
<td>reactive power load in system base</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vmax</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>max voltage before switching to impedance</td>
<td>1.100</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>vmin</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>min voltage before switching to impedance</td>
<td>0.900</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>owner</p>
</blockquote></td>
<td></td>
<td>owner idx</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 22%" />
<col style="width: 21%" />
<col style="width: 18%" />
<col style="width: 9%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 2%" />
<col style="width: 6%" />
<col style="width: 86%" />
<col style="width: 4%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline">$u \left(Req V^{2} p2z + p2p p_{0}\right) \left(t_{dae} &gt; 0\right) + u \left(\frac{V^{2} p_{0} z_{l}^{vcmp}}{v_{min}^{2}} + \frac{V^{2} p_{0} z_{u}^{vcmp}}{v_{max}^{2}} + p_{0} z_{i}^{vcmp}\right) \left(t_{dae} \leq 0\right)$</span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline">$u \left(V^{2} Xeq q2z + q2q q_{0}\right) \left(t_{dae} &gt; 0\right) + u \left(\frac{V^{2} q_{0} z_{l}^{vcmp}}{v_{min}^{2}} + \frac{V^{2} q_{0} z_{u}^{vcmp}}{v_{max}^{2}} + q_{0} z_{i}^{vcmp}\right) \left(t_{dae} \leq 0\right)$</span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

Services

<table style="width:97%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 19%" />
<col style="width: 47%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Req</p>
</blockquote></td>
<td><span class="math inline"><em>R</em><em>e</em><em>q</em></span></td>
<td><span class="math inline">$\frac{p_{0}}{V_{0}^{2}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Xeq</p>
</blockquote></td>
<td><span class="math inline"><em>X</em><em>e</em><em>q</em></span></td>
<td><span class="math inline">$\frac{q_{0}}{V_{0}^{2}}$</span></td>
<td>ConstService</td>
</tr>
</tbody>
</table>

Discrete

<table style="width:46%;">
<colgroup>
<col style="width: 11%" />
<col style="width: 20%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>vcmp</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><em>c</em><em>m</em><em>p</em></span></td>
<td>Limiter</td>
</tr>
</tbody>
</table>

# StaticShunt

> Static shunt compensator group.

Common Parameters: u, name

Available models: [Shunt](#shunt)

## Shunt

Group [StaticShunt](#staticshunt)

Parameters

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 13%" />
<col style="width: 39%" />
<col style="width: 9%" />
<col style="width: 8%" />
<col style="width: 10%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>bus</p>
</blockquote></td>
<td></td>
<td>idx of connected bus</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Sn</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>n</em></sub></span></td>
<td>Power rating</td>
<td>100</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>n</em></sub></span></td>
<td>AC voltage rating</td>
<td>110</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="even">
<td><blockquote>
<p>g</p>
</blockquote></td>
<td><span class="math inline"><em>g</em></span></td>
<td>shunt conductance (real part)</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td>y</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>b</p>
</blockquote></td>
<td><span class="math inline"><em>b</em></span></td>
<td>shunt susceptance (positive as capatance)</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td>y</td>
</tr>
<tr class="even">
<td><blockquote>
<p>fn</p>
</blockquote></td>
<td><span class="math inline"><em>f</em></span></td>
<td>rated frequency</td>
<td>60</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 22%" />
<col style="width: 21%" />
<col style="width: 18%" />
<col style="width: 9%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Equations

<table style="width:83%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 23%" />
<col style="width: 34%" />
<col style="width: 15%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline"><em>V</em><sup>2</sup><em>g</em></span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline"> − <em>V</em><sup>2</sup><em>b</em></span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

# SynGen

> Synchronous generator group.

Common Parameters: u, name, Sn, Vn, fn, bus

Common Variables: omega, delta, tm, vf

Available models: [GENCLS](#gencls), [GENROU](#genrou)

## GENCLS

Group [SynGen](#syngen)

Parameters

<table style="width:100%;">
<colgroup>
<col style="width: 7%" />
<col style="width: 17%" />
<col style="width: 29%" />
<col style="width: 9%" />
<col style="width: 8%" />
<col style="width: 11%" />
<col style="width: 16%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>bus</p>
</blockquote></td>
<td></td>
<td>interface bus id</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td>mandatory</td>
</tr>
<tr class="even">
<td><blockquote>
<p>gen</p>
</blockquote></td>
<td></td>
<td>static generator index</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td>mandatory</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>coi</p>
</blockquote></td>
<td></td>
<td>center of inertia index</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Sn</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>n</em></sub></span></td>
<td>Power rating</td>
<td>100</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>n</em></sub></span></td>
<td>AC voltage rating</td>
<td>110</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>fn</p>
</blockquote></td>
<td><span class="math inline"><em>f</em></span></td>
<td>rated frequency</td>
<td>60</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>D</p>
</blockquote></td>
<td><span class="math inline"><em>D</em></span></td>
<td>Damping coefficient</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td>power</td>
</tr>
<tr class="even">
<td><blockquote>
<p>M</p>
</blockquote></td>
<td><span class="math inline"><em>M</em></span></td>
<td>machine start up time (2H)</td>
<td>6</td>
<td></td>
<td>NumParam</td>
<td>non_zero,power</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>ra</p>
</blockquote></td>
<td><span class="math inline"><em>r</em><sub><em>a</em></sub></span></td>
<td>armature resistance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="even">
<td><blockquote>
<p>xl</p>
</blockquote></td>
<td><span class="math inline"><em>x</em><sub><em>l</em></sub></span></td>
<td>leakage reactance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>xq</p>
</blockquote></td>
<td><span class="math inline"><em>x</em><sub><em>q</em></sub></span></td>
<td>q-axis synchronous reactance</td>
<td>1.700</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="even">
<td><blockquote>
<p>kp</p>
</blockquote></td>
<td><span class="math inline"><em>k</em><sub><em>p</em></sub></span></td>
<td>active power feedback gain</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>kw</p>
</blockquote></td>
<td><span class="math inline"><em>k</em><sub><em>w</em></sub></span></td>
<td>speed feedback gain</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>S10</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub>1.0</sub></span></td>
<td>first saturation factor</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>S12</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub>1.2</sub></span></td>
<td>second saturation factor</td>
<td>1</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
</tbody>
</table>

Variables

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 17%" />
<col style="width: 20%" />
<col style="width: 27%" />
<col style="width: 7%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>delta</p>
</blockquote></td>
<td><span class="math inline"><em>δ</em></span></td>
<td><span class="math inline"><em>δ</em><sub>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td><span class="math inline"><em>u</em></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Id</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>d</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Iq</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>q</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vd</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>d</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vq</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>q</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>tm</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em></sub></span></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em>0</sub></span></td>
<td>mechanical torque</td>
<td></td>
<td>v_str,v_setter</td>
</tr>
<tr class="even">
<td><blockquote>
<p>te</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>e</em></sub></span></td>
<td><span class="math inline"><em>P</em><sub>0</sub></span></td>
<td>electric torque</td>
<td></td>
<td>v_str,v_setter</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vf</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>f</em></sub></span></td>
<td><span class="math inline"><em>v</em><sub><em>f</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str,v_setter</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psid</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>ψ</em><sub><em>d</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psiq</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td></td>
<td>Bus voltage phase angle</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td></td>
<td>Bus voltage magnitude</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 14%" />
<col style="width: 68%" />
<col style="width: 9%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>delta</p>
</blockquote></td>
<td><span class="math inline"><em>δ</em></span></td>
<td><span class="math inline">2<em>π</em><em>f</em><em>u</em>(<em>ω</em>−1)</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td><span class="math inline">$\frac{u \left(- D \left(\omega - 1\right) - \tau_e + \tau_m\right)}{M}$</span></td>
<td>State</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Id</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>d</em></sub><em>x</em><sub><em>q</em></sub> + <em>ψ</em><sub><em>d</em></sub> − <em>v</em><sub><em>f</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Iq</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>q</em></sub><em>x</em><sub><em>q</em></sub> + <em>ψ</em><sub><em>q</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vd</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>V</em>sin (<em>δ</em>−<em>θ</em>) − <em>V</em><sub><em>d</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vq</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>V</em>cos (<em>δ</em>−<em>θ</em>) − <em>V</em><sub><em>q</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>tm</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em></sub></span></td>
<td><span class="math inline"> − <em>τ</em><sub><em>m</em></sub> + <em>τ</em><sub><em>m</em>0</sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>te</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>e</em></sub></span></td>
<td><span class="math inline"> − <em>I</em><sub><em>d</em></sub><em>ψ</em><sub><em>q</em></sub> + <em>I</em><sub><em>q</em></sub><em>ψ</em><sub><em>d</em></sub> − <em>τ</em><sub><em>e</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vf</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>f</em></sub></span></td>
<td><span class="math inline"> − <em>v</em><sub><em>f</em></sub> + <em>v</em><sub><em>f</em>0</sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psid</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"> − <em>ψ</em><sub><em>d</em></sub> + <em>u</em>(<em>I</em><sub><em>q</em></sub><em>r</em><sub><em>a</em></sub>+<em>V</em><sub><em>q</em></sub>)</span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psiq</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em></sub> + <em>u</em>(<em>I</em><sub><em>d</em></sub><em>r</em><sub><em>a</em></sub>+<em>V</em><sub><em>d</em></sub>)</span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline"> − <em>u</em>(<em>I</em><sub><em>d</em></sub><em>V</em><sub><em>d</em></sub>+<em>I</em><sub><em>q</em></sub><em>V</em><sub><em>q</em></sub>)</span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline"> − <em>u</em>(<em>I</em><sub><em>d</em></sub><em>V</em><sub><em>q</em></sub>−<em>I</em><sub><em>q</em></sub><em>V</em><sub><em>d</em></sub>)</span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

Services

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 12%" />
<col style="width: 70%" />
<col style="width: 9%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>_V</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>c</em></sub></span></td>
<td><span class="math inline"><em>V</em><em>e</em><sup><em>i</em><em>θ</em></sup></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>_S</p>
</blockquote></td>
<td><span class="math inline"><em>S</em></span></td>
<td><span class="math inline"><em>P</em><sub>0</sub> − <em>i</em><em>Q</em><sub>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>_I</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>c</em></sub></span></td>
<td><span class="math inline">$\frac{S}{\operatorname{conj}{\left(V_{c} \right)}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>_E</p>
</blockquote></td>
<td><span class="math inline"><em>E</em></span></td>
<td><span class="math inline"><em>I</em><sub><em>c</em></sub>(<em>r</em><sub><em>a</em></sub>+<em>i</em><em>x</em><sub><em>q</em></sub>) + <em>V</em><sub><em>c</em></sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>_deltac</p>
</blockquote></td>
<td><span class="math inline"><em>δ</em><sub><em>c</em></sub></span></td>
<td><span class="math inline">$\log{\left(\frac{E}{\operatorname{abs}{\left(E \right)}} \right)}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>delta0</p>
</blockquote></td>
<td><span class="math inline"><em>δ</em><sub>0</sub></span></td>
<td><span class="math inline"><em>u</em>im (<em>δ</em><sub><em>c</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vdq</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>d</em><em>q</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>c</em></sub><em>u</em><em>e</em><sup> − <em>δ</em><sub><em>c</em></sub> + 0.5<em>i</em><em>π</em></sup></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Idq</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>d</em><em>q</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>c</em></sub><em>u</em><em>e</em><sup> − <em>δ</em><sub><em>c</em></sub> + 0.5<em>i</em><em>π</em></sup></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Id0</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>d</em>0</sub></span></td>
<td><span class="math inline">re (<em>I</em><sub><em>d</em><em>q</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Iq0</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>q</em>0</sub></span></td>
<td><span class="math inline">im (<em>I</em><sub><em>d</em><em>q</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vd0</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>d</em>0</sub></span></td>
<td><span class="math inline">re (<em>V</em><sub><em>d</em><em>q</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vq0</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>q</em>0</sub></span></td>
<td><span class="math inline">im (<em>V</em><sub><em>d</em><em>q</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>tm0</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em>0</sub></span></td>
<td><span class="math inline"><em>u</em>(<em>I</em><sub><em>d</em>0</sub>(<em>I</em><sub><em>d</em>0</sub><em>r</em><sub><em>a</em></sub>+<em>V</em><sub><em>d</em>0</sub>)+<em>I</em><sub><em>q</em>0</sub>(<em>I</em><sub><em>q</em>0</sub><em>r</em><sub><em>a</em></sub>+<em>V</em><sub><em>q</em>0</sub>))</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psid0</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>d</em>0</sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>q</em>0</sub><em>r</em><sub><em>a</em></sub><em>u</em> + <em>V</em><sub><em>q</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psiq0</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em>0</sub></span></td>
<td><span class="math inline"> − <em>I</em><sub><em>d</em>0</sub><em>r</em><sub><em>a</em></sub><em>u</em> − <em>V</em><sub><em>d</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vf0</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>f</em>0</sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>d</em>0</sub><em>x</em><sub><em>q</em></sub> + <em>I</em><sub><em>q</em>0</sub><em>r</em><sub><em>a</em></sub> + <em>V</em><sub><em>q</em>0</sub></span></td>
<td>ConstService</td>
</tr>
</tbody>
</table>

## GENROU

Group [SynGen](#syngen)

Parameters

<table>
<colgroup>
<col style="width: 6%" />
<col style="width: 25%" />
<col style="width: 29%" />
<col style="width: 8%" />
<col style="width: 7%" />
<col style="width: 9%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>bus</p>
</blockquote></td>
<td></td>
<td>interface bus id</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td>mandatory</td>
</tr>
<tr class="even">
<td><blockquote>
<p>gen</p>
</blockquote></td>
<td></td>
<td>static generator index</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td>mandatory</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>coi</p>
</blockquote></td>
<td></td>
<td>center of inertia index</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Sn</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>n</em></sub></span></td>
<td>Power rating</td>
<td>100</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>n</em></sub></span></td>
<td>AC voltage rating</td>
<td>110</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>fn</p>
</blockquote></td>
<td><span class="math inline"><em>f</em></span></td>
<td>rated frequency</td>
<td>60</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>D</p>
</blockquote></td>
<td><span class="math inline"><em>D</em></span></td>
<td>Damping coefficient</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td>power</td>
</tr>
<tr class="even">
<td><blockquote>
<p>M</p>
</blockquote></td>
<td><span class="math inline"><em>M</em></span></td>
<td>machine start up time (2H)</td>
<td>6</td>
<td></td>
<td>NumParam</td>
<td>non_zero,power</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>ra</p>
</blockquote></td>
<td><span class="math inline"><em>r</em><sub><em>a</em></sub></span></td>
<td>armature resistance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="even">
<td><blockquote>
<p>xl</p>
</blockquote></td>
<td><span class="math inline"><em>x</em><sub><em>l</em></sub></span></td>
<td>leakage reactance</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>xq</p>
</blockquote></td>
<td><span class="math inline"><em>x</em><sub><em>q</em></sub></span></td>
<td>q-axis synchronous reactance</td>
<td>1.700</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="even">
<td><blockquote>
<p>kp</p>
</blockquote></td>
<td><span class="math inline"><em>k</em><sub><em>p</em></sub></span></td>
<td>active power feedback gain</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>kw</p>
</blockquote></td>
<td><span class="math inline"><em>k</em><sub><em>w</em></sub></span></td>
<td>speed feedback gain</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>S10</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub>1.0</sub></span></td>
<td>first saturation factor</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>S12</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub>1.2</sub></span></td>
<td>second saturation factor</td>
<td>1</td>
<td></td>
<td>NumParam</td>
<td>non_zero</td>
</tr>
<tr class="even">
<td><blockquote>
<p>xd</p>
</blockquote></td>
<td><span class="math inline"><em>x</em><sub><em>d</em></sub></span></td>
<td>d-axis synchronous reactance</td>
<td>1.900</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>xd1</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>d</em></sub></span></td>
<td>d-axis transient reactance</td>
<td>0.302</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="even">
<td><blockquote>
<p>xd2</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′′<sub><em>d</em></sub></span></td>
<td>d-axis sub-transient reactance</td>
<td>0.204</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>xq1</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>q</em></sub></span></td>
<td>q-axis transient reactance</td>
<td>0.500</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="even">
<td><blockquote>
<p>xq2</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′′<sub><em>q</em></sub></span></td>
<td>q-axis sub-transient reactance</td>
<td>0.300</td>
<td></td>
<td>NumParam</td>
<td>z</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Td10</p>
</blockquote></td>
<td><span class="math inline"><em>T</em>′<sub><em>d</em>0</sub></span></td>
<td>d-axis transient time constant</td>
<td>8</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Td20</p>
</blockquote></td>
<td><span class="math inline"><em>T</em>′′<sub><em>d</em>0</sub></span></td>
<td>d-axis sub-transient time constant</td>
<td>0.040</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Tq10</p>
</blockquote></td>
<td><span class="math inline"><em>T</em>′<sub><em>q</em>0</sub></span></td>
<td>q-axis transient time constant</td>
<td>0.800</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Tq20</p>
</blockquote></td>
<td><span class="math inline"><em>T</em>′′<sub><em>q</em>0</sub></span></td>
<td>q-axis sub-transient time constant</td>
<td>0.020</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table>
<colgroup>
<col style="width: 6%" />
<col style="width: 18%" />
<col style="width: 40%" />
<col style="width: 18%" />
<col style="width: 4%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>delta</p>
</blockquote></td>
<td><span class="math inline"><em>δ</em></span></td>
<td><span class="math inline"><em>δ</em><sub>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td><span class="math inline"><em>u</em></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>e1q</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>′<sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>e</em>′<sub><em>q</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>e1d</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>′<sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>e</em>′<sub><em>d</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>e2d</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>″<sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>e</em>″<sub><em>d</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>e2q</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>″<sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>e</em>″<sub><em>q</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Id</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>d</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Iq</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>q</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vd</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>d</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vq</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>V</em><sub><em>q</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>tm</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em></sub></span></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em>0</sub></span></td>
<td>mechanical torque</td>
<td></td>
<td>v_str,v_setter</td>
</tr>
<tr class="even">
<td><blockquote>
<p>te</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>e</em></sub></span></td>
<td><span class="math inline"><em>P</em><sub>0</sub></span></td>
<td>electric torque</td>
<td></td>
<td>v_str,v_setter</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vf</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>f</em></sub></span></td>
<td><span class="math inline"><em>v</em><sub><em>f</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str,v_setter</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psid</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>ψ</em><sub><em>d</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psiq</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em>0</sub></span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psiaq</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em><em>q</em></sub></span></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em><em>q</em>0</sub></span></td>
<td>q-axis air gap flux</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psiad</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em><em>d</em></sub></span></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em><em>d</em>0</sub></span></td>
<td>d-axis air gap flux</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psia</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em></sub></span></td>
<td><span class="math inline">abs (<em>ψ</em><sub><em>a</em>0, <em>d</em><em>q</em></sub>)</span></td>
<td>air gap flux magnitude</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Se</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>e</em></sub>(|<em>ψ</em><sub><em>a</em></sub>|)</span></td>
<td><span class="math inline"><em>S</em><sub><em>e</em>0</sub></span></td>
<td>saturation output</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td></td>
<td>Bus voltage phase angle</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td></td>
<td>Bus voltage magnitude</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 3%" />
<col style="width: 9%" />
<col style="width: 82%" />
<col style="width: 4%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>delta</p>
</blockquote></td>
<td><span class="math inline"><em>δ</em></span></td>
<td><span class="math inline">2<em>π</em><em>f</em><em>u</em>(<em>ω</em>−1)</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td><span class="math inline">$\frac{u \left(- D \left(\omega - 1\right) - \tau_e + \tau_m\right)}{M}$</span></td>
<td>State</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>e1q</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>′<sub><em>q</em></sub></span></td>
<td><span class="math inline">$\frac{- S_e(|\psi_{a}|) \psi_{ad} - e'_{q} + v_{f} - \left(- x \prime_d + x_{d}\right) \left(- I_{d} \left(1 - \gamma_{d1}\right) + I_{d} - \gamma_{d2} e''_{d} + \gamma_{d2} e'_{q}\right)}{T \prime_{d0}}$</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>e1d</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>′<sub><em>d</em></sub></span></td>
<td><span class="math inline">$\frac{S_e(|\psi_{a}|) \gamma_{qd} \psi_{aq} - e'_{d} + \left(- x \prime_q + x_{q}\right) \left(- I_{q} \left(1 - \gamma_{q1}\right) + I_{q} - \gamma_{q2} e''_{q} - \gamma_{q2} e'_{d}\right)}{T \prime_{q0}}$</span></td>
<td>State</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>e2d</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>″<sub><em>d</em></sub></span></td>
<td><span class="math inline">$\frac{- I_{d} \left(x \prime_d - x_{l}\right) - e''_{d} + e'_{q}}{T \prime \prime_{d0}}$</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>e2q</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>″<sub><em>q</em></sub></span></td>
<td><span class="math inline">$\frac{- I_{q} \left(x \prime_q - x_{l}\right) - e''_{q} - e'_{d}}{T \prime \prime_{q0}}$</span></td>
<td>State</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Id</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>d</em></sub><em>x</em>′′<sub><em>d</em></sub> − <em>γ</em><sub><em>d</em>1</sub><em>e</em>′<sub><em>q</em></sub> + <em>ψ</em><sub><em>d</em></sub> − <em>e</em>″<sub><em>d</em></sub>(1−<em>γ</em><sub><em>d</em>1</sub>)</span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Iq</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>q</em></sub><em>x</em>′′<sub><em>q</em></sub> + <em>γ</em><sub><em>q</em>1</sub><em>e</em>′<sub><em>d</em></sub> + <em>ψ</em><sub><em>q</em></sub> − <em>e</em>″<sub><em>q</em></sub>(1−<em>γ</em><sub><em>q</em>1</sub>)</span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vd</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>V</em>sin (<em>δ</em>−<em>θ</em>) − <em>V</em><sub><em>d</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vq</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>V</em>cos (<em>δ</em>−<em>θ</em>) − <em>V</em><sub><em>q</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>tm</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em></sub></span></td>
<td><span class="math inline"> − <em>τ</em><sub><em>m</em></sub> + <em>τ</em><sub><em>m</em>0</sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>te</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>e</em></sub></span></td>
<td><span class="math inline"> − <em>I</em><sub><em>d</em></sub><em>ψ</em><sub><em>q</em></sub> + <em>I</em><sub><em>q</em></sub><em>ψ</em><sub><em>d</em></sub> − <em>τ</em><sub><em>e</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vf</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>f</em></sub></span></td>
<td><span class="math inline"> − <em>v</em><sub><em>f</em></sub> + <em>v</em><sub><em>f</em>0</sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psid</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"> − <em>ψ</em><sub><em>d</em></sub> + <em>u</em>(<em>I</em><sub><em>q</em></sub><em>r</em><sub><em>a</em></sub>+<em>V</em><sub><em>q</em></sub>)</span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psiq</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em></sub></span></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em></sub> + <em>u</em>(<em>I</em><sub><em>d</em></sub><em>r</em><sub><em>a</em></sub>+<em>V</em><sub><em>d</em></sub>)</span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psiaq</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em><em>q</em></sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>q</em></sub><em>x</em>′′<sub><em>q</em></sub> + <em>ψ</em><sub><em>q</em></sub> − <em>ψ</em><sub><em>a</em><em>q</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psiad</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em><em>d</em></sub></span></td>
<td><span class="math inline"><em>γ</em><sub><em>d</em>1</sub><em>e</em>′<sub><em>q</em></sub> + <em>γ</em><sub><em>d</em>2</sub><em>e</em>″<sub><em>d</em></sub>(<em>x</em>′<sub><em>d</em></sub>−<em>x</em><sub><em>l</em></sub>) − <em>ψ</em><sub><em>a</em><em>d</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psia</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em></sub></span></td>
<td><span class="math inline">$- \psi_{a} + \sqrt{\psi_{ad}^{2} + \psi_{aq}^{2}}$</span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Se</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>e</em></sub>(|<em>ψ</em><sub><em>a</em></sub>|)</span></td>
<td><span class="math inline">$\frac{S_{B} z_{0}^{Slt} \left(- S_{A} + \psi_{a}\right)^{2}}{\psi_{a}} - S_e(|\psi_{a}|)$</span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em></span></td>
<td><span class="math inline"> − <em>u</em>(<em>I</em><sub><em>d</em></sub><em>V</em><sub><em>d</em></sub>+<em>I</em><sub><em>q</em></sub><em>V</em><sub><em>q</em></sub>)</span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>V</em></span></td>
<td><span class="math inline"> − <em>u</em>(<em>I</em><sub><em>d</em></sub><em>V</em><sub><em>q</em></sub>−<em>I</em><sub><em>q</em></sub><em>V</em><sub><em>d</em></sub>)</span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

Services

<table>
<colgroup>
<col style="width: 5%" />
<col style="width: 9%" />
<col style="width: 80%" />
<col style="width: 4%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>gd1</p>
</blockquote></td>
<td><span class="math inline"><em>γ</em><sub><em>d</em>1</sub></span></td>
<td><span class="math inline">$\frac{x \prime \prime_d - x_{l}}{x \prime_d - x_{l}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>gq1</p>
</blockquote></td>
<td><span class="math inline"><em>γ</em><sub><em>q</em>1</sub></span></td>
<td><span class="math inline">$\frac{x \prime \prime_q - x_{l}}{x \prime_q - x_{l}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>gd2</p>
</blockquote></td>
<td><span class="math inline"><em>γ</em><sub><em>d</em>2</sub></span></td>
<td><span class="math inline">$\frac{- x \prime \prime_d + x \prime_d}{\left(x \prime_d - x_{l}\right)^{2}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>gq2</p>
</blockquote></td>
<td><span class="math inline"><em>γ</em><sub><em>q</em>2</sub></span></td>
<td><span class="math inline">$\frac{- x \prime \prime_q + x \prime_q}{\left(x \prime_q - x_{l}\right)^{2}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>gqd</p>
</blockquote></td>
<td><span class="math inline"><em>γ</em><sub><em>q</em><em>d</em></sub></span></td>
<td><span class="math inline">$\frac{- x_{l} + x_{q}}{x_{d} - x_{l}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Sa</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>a</em></sub></span></td>
<td><span class="math inline">$0.912870929175277 \sqrt{\frac{S_{1.0}}{S_{1.2}}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>SA</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>A</em></sub></span></td>
<td><span class="math inline">$1.2 + \frac{0.2}{S_{a} - 1}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>SB</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>B</em></sub></span></td>
<td><span class="math inline">30.0<em>S</em><sub>1.2</sub>(<em>S</em><sub><em>a</em></sub>−1)<sup>2</sup>((<em>S</em><sub><em>a</em></sub>&gt;0)+(<em>S</em><sub><em>a</em></sub>&lt;0))</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>_V</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>c</em></sub></span></td>
<td><span class="math inline"><em>V</em><em>e</em><sup><em>i</em><em>θ</em></sup></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>_S</p>
</blockquote></td>
<td><span class="math inline"><em>S</em></span></td>
<td><span class="math inline"><em>P</em><sub>0</sub> − <em>i</em><em>Q</em><sub>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>_Zs</p>
</blockquote></td>
<td><span class="math inline"><em>Z</em><sub><em>s</em></sub></span></td>
<td><span class="math inline"><em>r</em><sub><em>a</em></sub> + <em>i</em><em>x</em>′′<sub><em>d</em></sub></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>_It</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>t</em></sub></span></td>
<td><span class="math inline">$\frac{S}{\operatorname{conj}{\left(V_{c} \right)}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>_Is</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>s</em></sub></span></td>
<td><span class="math inline">$I_{t} + \frac{V_{c}}{Z_{s}}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psia0</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em>0</sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>s</em></sub><em>Z</em><sub><em>s</em></sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psia0_arg</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em><sub><em>ψ</em><em>a</em>0</sub></span></td>
<td><span class="math inline">arg (<em>ψ</em><sub><em>a</em>0</sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psia0_abs</p>
</blockquote></td>
<td><span class="math inline">|<em>ψ</em><sub><em>a</em>0</sub>|</span></td>
<td><span class="math inline">abs (<em>ψ</em><sub><em>a</em>0</sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>_It_arg</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em><sub><em>I</em><em>t</em>0</sub></span></td>
<td><span class="math inline">arg (<em>I</em><sub><em>t</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>_psia0_It_arg</p>
</blockquote></td>
<td><span class="math inline"><em>θ</em><sub><em>ψ</em><em>a</em><em>I</em><em>t</em></sub></span></td>
<td><span class="math inline"> − <em>θ</em><sub><em>I</em><em>t</em>0</sub> + <em>θ</em><sub><em>ψ</em><em>a</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Se0</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>e</em>0</sub></span></td>
<td><span class="math inline">$\frac{S_{B} \left(- S_{A} + |\psi_{a0}|\right)^{2} \left(|\psi_{a0}| \geq S_{A}\right)}{|\psi_{a0}|}$</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>_a</p>
</blockquote></td>
<td><span class="math inline"><em>a</em></span></td>
<td><span class="math inline"><em>S</em><sub><em>e</em>0</sub><em>γ</em><sub><em>q</em><em>d</em></sub>|<em>ψ</em><sub><em>a</em>0</sub>| + |<em>ψ</em><sub><em>a</em>0</sub>|</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>_b</p>
</blockquote></td>
<td><span class="math inline"><em>b</em></span></td>
<td><span class="math inline">(<em>x</em>′′<sub><em>q</em></sub>−<em>x</em><sub><em>q</em></sub>)abs (<em>I</em><sub><em>t</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>delta0</p>
</blockquote></td>
<td><span class="math inline"><em>δ</em><sub>0</sub></span></td>
<td><span class="math inline">$\theta_{\psi a0} + \operatorname{atan}{\left(\frac{b \cos{\left(\theta_{\psi a It} \right)}}{- \theta + b \sin{\left(\theta_{\psi a It} \right)}} \right)}$</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>_Tdq</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub><em>d</em><em>q</em></sub></span></td>
<td><span class="math inline"> − <em>i</em>sin (<em>δ</em><sub>0</sub>) + cos (<em>δ</em><sub>0</sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psia0_dq</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em>0, <em>d</em><em>q</em></sub></span></td>
<td><span class="math inline"><em>T</em><sub><em>d</em><em>q</em></sub><em>ψ</em><sub><em>a</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>It_dq</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>t</em>, <em>d</em><em>q</em></sub></span></td>
<td><span class="math inline">conj (<em>I</em><sub><em>t</em></sub><em>T</em><sub><em>d</em><em>q</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psiad0</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em><em>d</em>0</sub></span></td>
<td><span class="math inline">re (<em>ψ</em><sub><em>a</em>0, <em>d</em><em>q</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psiaq0</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>a</em><em>q</em>0</sub></span></td>
<td><span class="math inline">im (<em>ψ</em><sub><em>a</em>0, <em>d</em><em>q</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Id0</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>d</em>0</sub></span></td>
<td><span class="math inline">im (<em>I</em><sub><em>t</em>, <em>d</em><em>q</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Iq0</p>
</blockquote></td>
<td><span class="math inline"><em>I</em><sub><em>q</em>0</sub></span></td>
<td><span class="math inline">re (<em>I</em><sub><em>t</em>, <em>d</em><em>q</em></sub>)</span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>vd0</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>d</em>0</sub></span></td>
<td><span class="math inline"> − <em>I</em><sub><em>d</em>0</sub><em>r</em><sub><em>a</em></sub> + <em>I</em><sub><em>q</em>0</sub><em>x</em>′′<sub><em>q</em></sub> − <em>ψ</em><sub><em>a</em><em>q</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vq0</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>q</em>0</sub></span></td>
<td><span class="math inline"> − <em>I</em><sub><em>d</em>0</sub><em>x</em>′′<sub><em>d</em></sub> − <em>I</em><sub><em>q</em>0</sub><em>r</em><sub><em>a</em></sub> + <em>ψ</em><sub><em>a</em><em>d</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>tm0</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em>0</sub></span></td>
<td><span class="math inline"><em>u</em>(<em>I</em><sub><em>d</em>0</sub>(<em>I</em><sub><em>d</em>0</sub><em>r</em><sub><em>a</em></sub>+<em>V</em><sub><em>d</em>0</sub>)+<em>I</em><sub><em>q</em>0</sub>(<em>I</em><sub><em>q</em>0</sub><em>r</em><sub><em>a</em></sub>+<em>V</em><sub><em>q</em>0</sub>))</span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>vf0</p>
</blockquote></td>
<td><span class="math inline"><em>v</em><sub><em>f</em>0</sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>d</em>0</sub>(−<em>x</em>′′<sub><em>d</em></sub>+<em>x</em>′<sub><em>d</em></sub>) + <em>I</em><sub><em>d</em>0</sub>(−<em>x</em>′<sub><em>d</em></sub>+<em>x</em><sub><em>d</em></sub>) + <em>S</em><sub><em>e</em>0</sub><em>ψ</em><sub><em>a</em><em>d</em>0</sub> + <em>ψ</em><sub><em>a</em><em>d</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>psid0</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>d</em>0</sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>q</em>0</sub><em>r</em><sub><em>a</em></sub><em>u</em> + <em>V</em><sub><em>q</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>psiq0</p>
</blockquote></td>
<td><span class="math inline"><em>ψ</em><sub><em>q</em>0</sub></span></td>
<td><span class="math inline"> − <em>I</em><sub><em>d</em>0</sub><em>r</em><sub><em>a</em></sub><em>u</em> − <em>V</em><sub><em>d</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>e1q0</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>′<sub><em>q</em>0</sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>d</em>0</sub><em>γ</em><sub><em>d</em>1</sub>(<em>x</em>′<sub><em>d</em></sub>−<em>x</em><sub><em>d</em></sub>) − <em>I</em><sub><em>d</em>0</sub><em>γ</em><sub><em>d</em>2</sub>(−<em>x</em>′<sub><em>d</em></sub>+<em>x</em><sub><em>d</em></sub>)(<em>x</em>′<sub><em>d</em></sub>−<em>x</em><sub><em>l</em></sub>) − <em>S</em><sub><em>e</em>0</sub><em>ψ</em><sub><em>a</em><em>d</em>0</sub> + <em>v</em><sub><em>f</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>e1d0</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>′<sub><em>d</em>0</sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>q</em>0</sub><em>γ</em><sub><em>q</em>1</sub>(−<em>x</em>′<sub><em>q</em></sub>+<em>x</em><sub><em>q</em></sub>) + <em>I</em><sub><em>q</em>0</sub><em>γ</em><sub><em>q</em>2</sub><em>x</em>′<sub><em>q</em></sub>(−<em>x</em>′<sub><em>q</em></sub>+<em>x</em><sub><em>q</em></sub>) + <em>I</em><sub><em>q</em>0</sub><em>γ</em><sub><em>q</em>2</sub><em>x</em><sub><em>l</em></sub>(<em>x</em>′<sub><em>q</em></sub>−<em>x</em><sub><em>q</em></sub>) + <em>S</em><sub><em>e</em>0</sub><em>γ</em><sub><em>q</em><em>d</em></sub><em>ψ</em><sub><em>a</em><em>q</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="even">
<td><blockquote>
<p>e2d0</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>″<sub><em>d</em>0</sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>d</em>0</sub><em>γ</em><sub><em>d</em>1</sub>(<em>x</em>′<sub><em>d</em></sub>−<em>x</em><sub><em>d</em></sub>) − <em>I</em><sub><em>d</em>0</sub>(<em>x</em>′<sub><em>d</em></sub>−<em>x</em><sub><em>l</em></sub>)(−<em>γ</em><sub><em>d</em>2</sub><em>x</em>′<sub><em>d</em></sub>+<em>γ</em><sub><em>d</em>2</sub><em>x</em><sub><em>d</em></sub>+1) − <em>S</em><sub><em>e</em>0</sub><em>ψ</em><sub><em>a</em><em>d</em>0</sub> + <em>v</em><sub><em>f</em>0</sub></span></td>
<td>ConstService</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>e2q0</p>
</blockquote></td>
<td><span class="math inline"><em>e</em>″<sub><em>q</em>0</sub></span></td>
<td><span class="math inline"><em>I</em><sub><em>q</em>0</sub><em>γ</em><sub><em>q</em>1</sub>(<em>x</em>′<sub><em>q</em></sub>−<em>x</em><sub><em>q</em></sub>) + <em>I</em><sub><em>q</em>0</sub><em>γ</em><sub><em>q</em>2</sub><em>x</em>′<sub><em>q</em></sub>(<em>x</em>′<sub><em>q</em></sub>−<em>x</em><sub><em>q</em></sub>) + <em>I</em><sub><em>q</em>0</sub><em>γ</em><sub><em>q</em>2</sub><em>x</em><sub><em>l</em></sub>(−<em>x</em>′<sub><em>q</em></sub>+<em>x</em><sub><em>q</em></sub>) − <em>I</em><sub><em>q</em>0</sub><em>x</em>′<sub><em>q</em></sub> + <em>I</em><sub><em>q</em>0</sub><em>x</em><sub><em>l</em></sub> − <em>S</em><sub><em>e</em>0</sub><em>γ</em><sub><em>q</em><em>d</em></sub><em>ψ</em><sub><em>a</em><em>q</em>0</sub></span></td>
<td>ConstService</td>
</tr>
</tbody>
</table>

Discrete

<table style="width:44%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 19%" />
<col style="width: 15%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Slt</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><em>l</em><em>t</em></span></td>
<td>LessThan</td>
</tr>
</tbody>
</table>

# TurbineGov

> Turbine governor group for synchronous generator.

Common Parameters: u, name

Common Variables: pout

Available models: [TG2](#tg2), [TGOV1](#tgov1)

## TG2

Group [TurbineGov](#turbinegov)

Parameters

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 20%" />
<col style="width: 35%" />
<col style="width: 8%" />
<col style="width: 7%" />
<col style="width: 10%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>syn</p>
</blockquote></td>
<td></td>
<td>Synchronous generator idx</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td>mandatory</td>
</tr>
<tr class="even">
<td><blockquote>
<p>R</p>
</blockquote></td>
<td><span class="math inline"><em>R</em></span></td>
<td>Speed regulation gain under machine base</td>
<td>0.050</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td>ipower</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>wref0</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em>0</sub></span></td>
<td>Base speed reference</td>
<td>1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>pmax</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>Maximum power output</td>
<td>999</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td>power</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>pmin</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>Minimum power output</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td>power</td>
</tr>
<tr class="even">
<td><blockquote>
<p>dbl</p>
</blockquote></td>
<td><span class="math inline"><em>L</em><sub><em>d</em><em>b</em></sub></span></td>
<td>Deadband lower limit</td>
<td>-0.000</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>dbu</p>
</blockquote></td>
<td><span class="math inline"><em>U</em><sub><em>d</em><em>b</em></sub></span></td>
<td>Deadband upper limit</td>
<td>0.000</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>dbc</p>
</blockquote></td>
<td><span class="math inline"><em>C</em><sub><em>d</em><em>b</em></sub></span></td>
<td>Deadband neutral value</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>T1</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub>1</sub></span></td>
<td>Transient gain time</td>
<td>0.200</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>T2</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub>2</sub></span></td>
<td>Governor time constant</td>
<td>10</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Sn</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>m</em></sub></span></td>
<td>Rated power from generator</td>
<td></td>
<td><em>MVA</em></td>
<td>ExtParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>m</em></sub></span></td>
<td>Rated voltage from generator</td>
<td></td>
<td><em>kV</em></td>
<td>ExtParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table>
<colgroup>
<col style="width: 6%" />
<col style="width: 15%" />
<col style="width: 16%" />
<col style="width: 48%" />
<col style="width: 6%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>ll_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>l</em><em>l</em></sub></span></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>m</em><em>G</em></sub></span></td>
<td>State in lead-lag transfer function</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td></td>
<td>Generator speed</td>
<td><em>p.u.</em></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>pout</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>o</em><em>u</em><em>t</em></sub></span></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em>0</sub></span></td>
<td>Turbine final output power</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>wref</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em>0</sub></span></td>
<td>Speed reference variable</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>w_d</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>e</em><em>v</em></sub></span></td>
<td><span class="math inline">0</span></td>
<td>Generator speed deviation before dead band (positive for under speed)</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>w_dm</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>m</em></sub></span></td>
<td><span class="math inline">0</span></td>
<td>Measured speed deviation after dead band</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>w_dmg</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>m</em><em>G</em></sub></span></td>
<td><span class="math inline">0</span></td>
<td>Speed deviation after dead band after gain</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>ll_y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>l</em><em>l</em></sub></span></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>m</em><em>G</em></sub></span></td>
<td>Output of lead-lag transfer function</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>pnl</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>n</em><em>l</em></sub></span></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em>0</sub></span></td>
<td>Power output before hard limiter</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>tm</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em></sub></span></td>
<td></td>
<td>Mechanical power to generator</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 5%" />
<col style="width: 14%" />
<col style="width: 73%" />
<col style="width: 6%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>ll_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>l</em><em>l</em></sub></span></td>
<td><span class="math inline">$\frac{\omega_{dmG} - x'_{ll}}{T_{2}}$</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td><span class="math inline">0</span></td>
<td>ExtState</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>pout</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>o</em><em>u</em><em>t</em></sub></span></td>
<td><span class="math inline"><em>P</em><sub><em>n</em><em>l</em></sub><em>z</em><sub><em>i</em></sub><sup><em>p</em><em>l</em><em>i</em><em>m</em></sup> − <em>P</em><sub><em>o</em><em>u</em><em>t</em></sub> + <em>p</em><sub><em>m</em><em>a</em><em>x</em></sub><em>z</em><sub><em>u</em></sub><sup><em>p</em><em>l</em><em>i</em><em>m</em></sup> + <em>p</em><sub><em>m</em><em>i</em><em>n</em></sub><em>z</em><sub><em>l</em></sub><sup><em>p</em><em>l</em><em>i</em><em>m</em></sup></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>wref</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em>0</sub> − <em>ω</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>w_d</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>e</em><em>v</em></sub></span></td>
<td><span class="math inline"> − <em>ω</em> − <em>ω</em><sub><em>d</em><em>e</em><em>v</em></sub> + <em>ω</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>w_dm</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>m</em></sub></span></td>
<td><span class="math inline"><em>L</em><sub><em>d</em><em>b</em></sub><em>z</em><sub><em>l</em><em>r</em></sub><sup><em>w</em><sub><em>d</em><em>b</em></sub></sup> + <em>U</em><sub><em>d</em><em>b</em></sub><em>z</em><sub><em>u</em><em>r</em></sub><sup><em>w</em><sub><em>d</em><em>b</em></sub></sup> + <em>ω</em><sub><em>d</em><em>e</em><em>v</em></sub>(1−<em>z</em><sub><em>i</em></sub><sup><em>w</em><sub><em>d</em><em>b</em></sub></sup>) − <em>ω</em><sub><em>d</em><em>m</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>w_dmg</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>m</em><em>G</em></sub></span></td>
<td><span class="math inline"><em>G</em><em>ω</em><sub><em>d</em><em>m</em></sub> − <em>ω</em><sub><em>d</em><em>m</em><em>G</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>ll_y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>l</em><em>l</em></sub></span></td>
<td><span class="math inline">$\frac{T_{1} \left(\omega_{dmG} - x'_{ll}\right)}{T_{2}} + x'_{ll} - y_{ll}$</span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>pnl</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>n</em><em>l</em></sub></span></td>
<td><span class="math inline"> − <em>P</em><sub><em>n</em><em>l</em></sub> + <em>τ</em><sub><em>m</em>0</sub> + <em>y</em><sub><em>l</em><em>l</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>tm</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em></sub></span></td>
<td><span class="math inline"><em>u</em>(<em>P</em><sub><em>o</em><em>u</em><em>t</em></sub>−<em>τ</em><sub><em>m</em>0</sub>)</span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

Services

<table style="width:79%;">
<colgroup>
<col style="width: 11%" />
<col style="width: 16%" />
<col style="width: 30%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>gain</p>
</blockquote></td>
<td><span class="math inline"><em>G</em></span></td>
<td><span class="math inline">$\frac{u}{R}$</span></td>
<td>ConstService</td>
</tr>
</tbody>
</table>

Discrete

<table style="width:53%;">
<colgroup>
<col style="width: 11%" />
<col style="width: 20%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>w_db</p>
</blockquote></td>
<td><span class="math inline"><em>w</em><sub><em>d</em></sub><em>b</em></span></td>
<td>DeadBand</td>
</tr>
<tr class="even">
<td><blockquote>
<p>plim</p>
</blockquote></td>
<td><span class="math inline"><em>p</em><em>l</em><em>i</em><em>m</em></span></td>
<td>HardLimiter</td>
</tr>
</tbody>
</table>

## TGOV1

Group [TurbineGov](#turbinegov)

> TGOV1 model. Parameters

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 20%" />
<col style="width: 35%" />
<col style="width: 8%" />
<col style="width: 7%" />
<col style="width: 10%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>syn</p>
</blockquote></td>
<td></td>
<td>Synchronous generator idx</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td>mandatory</td>
</tr>
<tr class="even">
<td><blockquote>
<p>R</p>
</blockquote></td>
<td><span class="math inline"><em>R</em></span></td>
<td>Speed regulation gain under machine base</td>
<td>0.050</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td>ipower</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>wref0</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em>0</sub></span></td>
<td>Base speed reference</td>
<td>1</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>VMAX</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>m</em><em>a</em><em>x</em></sub></span></td>
<td>Maximum valve position</td>
<td>1.200</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td>power</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>VMIN</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>m</em><em>i</em><em>n</em></sub></span></td>
<td>Minimum valve position</td>
<td>0</td>
<td><em>p.u.</em></td>
<td>NumParam</td>
<td>power</td>
</tr>
<tr class="even">
<td><blockquote>
<p>T1</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub>1</sub></span></td>
<td>Valve time constant</td>
<td>0.100</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>T2</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub>2</sub></span></td>
<td>Lead-lag lead time constant</td>
<td>0.200</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>T3</p>
</blockquote></td>
<td><span class="math inline"><em>T</em><sub>3</sub></span></td>
<td>Lead-lag lag time constant</td>
<td>10</td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Dt</p>
</blockquote></td>
<td><span class="math inline"><em>D</em><sub><em>t</em></sub></span></td>
<td>Turbine damping coefficient</td>
<td>0</td>
<td></td>
<td>NumParam</td>
<td>power</td>
</tr>
<tr class="even">
<td><blockquote>
<p>Sn</p>
</blockquote></td>
<td><span class="math inline"><em>S</em><sub><em>m</em></sub></span></td>
<td>Rated power from generator</td>
<td></td>
<td><em>MVA</em></td>
<td>ExtParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td><span class="math inline"><em>V</em><sub><em>m</em></sub></span></td>
<td>Rated voltage from generator</td>
<td></td>
<td><em>kV</em></td>
<td>ExtParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 19%" />
<col style="width: 20%" />
<col style="width: 32%" />
<col style="width: 7%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>LAG_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>A</em><em>G</em></sub></span></td>
<td><span class="math inline"><em>P</em><sub><em>d</em></sub></span></td>
<td>State in lag transfer function</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>LL_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>L</em></sub></span></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>A</em><em>G</em></sub></span></td>
<td>State in lead-lag transfer function</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td></td>
<td>Generator speed</td>
<td><em>p.u.</em></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>pout</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>o</em><em>u</em><em>t</em></sub></span></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em>0</sub></span></td>
<td>Turbine final output power</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>wref</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em>0</sub></span></td>
<td>Speed reference variable</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>pref</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td><span class="math inline"><em>R</em><em>τ</em><sub><em>m</em>0</sub></span></td>
<td>Reference power input</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>wd</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>e</em><em>v</em></sub></span></td>
<td><span class="math inline">0</span></td>
<td>Generator under speed</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>pd</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em>0</sub></span></td>
<td>Pref plus under speed times gain</td>
<td><em>p.u.</em></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>LL_y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>L</em><em>L</em></sub></span></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>A</em><em>G</em></sub></span></td>
<td>Lead-lag Output</td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>tm</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em></sub></span></td>
<td></td>
<td>Mechanical power to generator</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 18%" />
<col style="width: 65%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>LAG_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>A</em><em>G</em></sub></span></td>
<td><span class="math inline">$\frac{LAG_{lim zi} \left(P_{d} - x'_{LAG}\right)}{T_{1}}$</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>LL_x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em>′<sub><em>L</em><em>L</em></sub></span></td>
<td><span class="math inline">$\frac{x'_{LAG} - x'_{LL}}{T_{3}}$</span></td>
<td>State</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>omega</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em></span></td>
<td><span class="math inline">0</span></td>
<td>ExtState</td>
</tr>
<tr class="even">
<td><blockquote>
<p>pout</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>o</em><em>u</em><em>t</em></sub></span></td>
<td><span class="math inline"><em>D</em><sub><em>t</em></sub><em>ω</em><sub><em>d</em><em>e</em><em>v</em></sub> − <em>P</em><sub><em>o</em><em>u</em><em>t</em></sub> + <em>y</em><sub><em>L</em><em>L</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>wref</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td><span class="math inline"><em>ω</em><sub><em>r</em><em>e</em><em>f</em>0</sub> − <em>ω</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>pref</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td><span class="math inline"> − <em>P</em><sub><em>r</em><em>e</em><em>f</em></sub> + <em>R</em><em>τ</em><sub><em>m</em>0</sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>wd</p>
</blockquote></td>
<td><span class="math inline"><em>ω</em><sub><em>d</em><em>e</em><em>v</em></sub></span></td>
<td><span class="math inline"> − <em>ω</em> − <em>ω</em><sub><em>d</em><em>e</em><em>v</em></sub> + <em>ω</em><sub><em>r</em><em>e</em><em>f</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>pd</p>
</blockquote></td>
<td><span class="math inline"><em>P</em><sub><em>d</em></sub></span></td>
<td><span class="math inline"><em>G</em>(<em>P</em><sub><em>r</em><em>e</em><em>f</em></sub>+<em>ω</em><sub><em>d</em><em>e</em><em>v</em></sub>) − <em>P</em><sub><em>d</em></sub></span></td>
<td>Algeb</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>LL_y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em><sub><em>L</em><em>L</em></sub></span></td>
<td><span class="math inline">$\frac{T_{2} \left(x'_{LAG} - x'_{LL}\right)}{T_{3}} + x'_{LL} - y_{LL}$</span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>tm</p>
</blockquote></td>
<td><span class="math inline"><em>τ</em><sub><em>m</em></sub></span></td>
<td><span class="math inline"><em>u</em>(<em>P</em><sub><em>o</em><em>u</em><em>t</em></sub>−<em>τ</em><sub><em>m</em>0</sub>)</span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

Services

<table style="width:79%;">
<colgroup>
<col style="width: 11%" />
<col style="width: 16%" />
<col style="width: 30%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>gain</p>
</blockquote></td>
<td><span class="math inline"><em>G</em></span></td>
<td><span class="math inline">$\frac{u}{R}$</span></td>
<td>ConstService</td>
</tr>
</tbody>
</table>

Discrete

<table style="width:71%;">
<colgroup>
<col style="width: 15%" />
<col style="width: 27%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>LAG_lim</p>
</blockquote></td>
<td><span class="math inline"><em>l</em><em>i</em><em>m</em><sub><em>l</em><em>a</em><em>g</em></sub></span></td>
<td>AntiWindupLimiter</td>
</tr>
</tbody>
</table>

# Undefined

Common Parameters: u, name

Available models: [Area](#area), [Toggler](#toggler), [PI2](#pi2)

## Area

Group [Undefined](#undefined)

Parameters

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 16%" />
<col style="width: 21%" />
<col style="width: 10%" />
<col style="width: 9%" />
<col style="width: 12%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Bus</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>RefParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>ACTopology</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>RefParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Vn</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>ExtParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table style="width:96%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 16%" />
<col style="width: 22%" />
<col style="width: 19%" />
<col style="width: 9%" />
<col style="width: 18%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>a</em></span></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>v</em></span></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Equations

<table style="width:76%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 16%" />
<col style="width: 34%" />
<col style="width: 15%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>a</p>
</blockquote></td>
<td><span class="math inline"><em>a</em></span></td>
<td><span class="math inline">0</span></td>
<td>ExtAlgeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>v</p>
</blockquote></td>
<td><span class="math inline"><em>v</em></span></td>
<td><span class="math inline">0</span></td>
<td>ExtAlgeb</td>
</tr>
</tbody>
</table>

## Toggler

Group [Undefined](#undefined)

Parameters

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 12%" />
<col style="width: 40%" />
<col style="width: 8%" />
<col style="width: 7%" />
<col style="width: 11%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>model</p>
</blockquote></td>
<td></td>
<td>Model or Group of the device with this timer</td>
<td></td>
<td></td>
<td>DataParam</td>
<td>mandatory</td>
</tr>
<tr class="even">
<td><blockquote>
<p>dev</p>
</blockquote></td>
<td></td>
<td>Idx of the device with this timer</td>
<td></td>
<td></td>
<td>IdxParam</td>
<td>mandatory</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>t</p>
</blockquote></td>
<td></td>
<td>switch time for connection status</td>
<td>-1</td>
<td></td>
<td>TimerParam</td>
<td>mandatory</td>
</tr>
</tbody>
</table>

## PI2

Group [Undefined](#undefined)

Parameters

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 17%" />
<col style="width: 22%" />
<col style="width: 11%" />
<col style="width: 10%" />
<col style="width: 13%" />
<col style="width: 14%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Description</th>
<th>Default</th>
<th>Unit</th>
<th>Type</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>u</p>
</blockquote></td>
<td><span class="math inline"><em>u</em></span></td>
<td>connection status</td>
<td>1</td>
<td><em>bool</em></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>name</p>
</blockquote></td>
<td><span class="math inline"><em>n</em><em>a</em><em>m</em><em>e</em></span></td>
<td>device name</td>
<td></td>
<td></td>
<td>DataParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Kp</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Ki</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Wmax</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Wmin</p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>NumParam</td>
<td></td>
</tr>
</tbody>
</table>

Variables

<table style="width:99%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 19%" />
<col style="width: 22%" />
<col style="width: 19%" />
<col style="width: 9%" />
<col style="width: 18%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Initial Value</th>
<th>Description</th>
<th>Unit</th>
<th>Properties</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>uin</p>
</blockquote></td>
<td><span class="math inline"><em>u</em><em>i</em><em>n</em></span></td>
<td><span class="math inline">0</span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em></span></td>
<td><span class="math inline">0.05</span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em></span></td>
<td><span class="math inline">0.05</span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
<tr class="even">
<td><blockquote>
<p>w</p>
</blockquote></td>
<td><span class="math inline"><em>w</em></span></td>
<td><span class="math inline">0.05</span></td>
<td></td>
<td></td>
<td>v_str</td>
</tr>
</tbody>
</table>

Equations

<table>
<colgroup>
<col style="width: 3%" />
<col style="width: 7%" />
<col style="width: 84%" />
<col style="width: 4%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Equation (x'=f or g=0)</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>uin</p>
</blockquote></td>
<td><span class="math inline"><em>u</em><em>i</em><em>n</em></span></td>
<td><span class="math inline">$\begin{cases} 0 &amp; \text{for}\: t_{dae} \leq 0 \\1 &amp; \text{for}\: t_{dae} \leq 2 \\-1 &amp; \text{for}\: t_{dae} &lt; 6 \\1 &amp; \text{otherwise} \end{cases}$</span></td>
<td>State</td>
</tr>
<tr class="even">
<td><blockquote>
<p>x</p>
</blockquote></td>
<td><span class="math inline"><em>x</em></span></td>
<td><span class="math inline"><em>K</em><em>i</em><em>u</em><em>i</em><em>n</em><em>z</em><sub><em>i</em></sub><sup><em>H</em><em>L</em></sup></span></td>
<td>State</td>
</tr>
<tr class="odd">
<td><blockquote>
<p>y</p>
</blockquote></td>
<td><span class="math inline"><em>y</em></span></td>
<td><span class="math inline"><em>K</em><em>p</em><em>u</em><em>i</em><em>n</em> + <em>x</em> − <em>y</em></span></td>
<td>Algeb</td>
</tr>
<tr class="even">
<td><blockquote>
<p>w</p>
</blockquote></td>
<td><span class="math inline"><em>w</em></span></td>
<td><span class="math inline"><em>W</em><em>m</em><em>a</em><em>x</em><em>z</em><sub><em>u</em></sub><sup><em>H</em><em>L</em></sup> + <em>W</em><em>m</em><em>i</em><em>n</em><em>z</em><sub><em>l</em></sub><sup><em>H</em><em>L</em></sup> − <em>w</em> + <em>y</em><em>z</em><sub><em>i</em></sub><sup><em>H</em><em>L</em></sup></span></td>
<td>Algeb</td>
</tr>
</tbody>
</table>

Discrete

<table style="width:47%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 18%" />
<col style="width: 19%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Symbol</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>HL</p>
</blockquote></td>
<td><span class="math inline"><em>H</em><em>L</em></span></td>
<td>HardLimiter</td>
</tr>
</tbody>
</table>
