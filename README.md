Download Link: https://assignmentchef.com/product/SOLVED-ME-370-Fall-2025

<p></p>
<p>
	<b><span>ME 370 Fall 2025</span></b>
</p>

	<p>
		<b>Due (12/18/2025)</b>
	</p>
	<p>
		<b>Instructions:</b>
	</p>
	<p>
		1- You are allowed to work in groups of&nbsp;up&nbsp;to&nbsp;four&nbsp;students.
	</p>
	<p>
		2- Groups can be formed from students in different&nbsp;sections. Please&nbsp;ensure you list&nbsp;each&nbsp;student’s&nbsp;section in the report.
	</p>
	<p>
		3- Only one report and one m-file per group&nbsp;should be&nbsp;submitted.
	</p>
	<p>
		4- List all members' names in the report and the m-file.
	</p>
	<p>
		5- Include a statement in your report clearly describing the contribution of&nbsp;each member. <b>(-10</b><b>&nbsp;</b><b>points if not included)</b>
	</p>
	<p>
		6- Thereport&nbsp;should&nbsp;be&nbsp;typed&nbsp;in&nbsp;Word—<b>NO</b><b>&nbsp;</b><b>HANDWRITTEN</b><b>&nbsp;</b><b>REPORTS</b><b>&nbsp;</b><b>ALLOWED</b>.
	</p>
	<p>
		7- Include your plots in the report.
	</p>
	<p>
		8- Make sure your code is working before uploading it to Canvas. <b>IF CODE DOES NOT RUN,</b><b>&nbsp;YOU'LL AUTOMATICALLY LOSE 50% OF THE PROBLEM'S </b><b>GRADE.</b>
	</p>
	<p>
		9- Documents submitted past the deadline will not be accepted.
	</p>
	<p>
		10- Do not include your MATLAB code in the report
	</p>
	<p>
		<b>NOTE: For questions about MATLAB,</b><b>&nbsp;please contact your class TA. For any other</b><b>&nbsp;</b><b>inquiries, feel free to</b><b>&nbsp;</b><b>ask</b><b>&nbsp;</b><b>me.</b>
	</p>

<p>
	<br>
</p>
<p>
	<b><u>Problem</u></b><b><u>&nbsp;</u></b><b><u>1:</u></b>
</p>
<p align="justify">
	The shear building structure is a mechanical system with an infinite number of&nbsp;DOF, but it&nbsp;can&nbsp;be&nbsp;modeled&nbsp;as&nbsp;an&nbsp;equivalent&nbsp;spring-mass&nbsp;system,&nbsp;thereby&nbsp;creating&nbsp;a&nbsp;lumped&nbsp;mass&nbsp;system.&nbsp;This&nbsp;is&nbsp;commonly&nbsp;done&nbsp;to&nbsp;facilitate&nbsp;analysis,&nbsp;since&nbsp;in&nbsp;some&nbsp;engineering&nbsp;applications,&nbsp;the&nbsp;parameters&nbsp;of&nbsp;interest are the frequency and vibration modes. The minimum number of&nbsp;coordinates necessary to&nbsp;describe&nbsp;the&nbsp;motion&nbsp;of&nbsp;the&nbsp;lumped&nbsp;masses&nbsp;and&nbsp;rigid&nbsp;bodies&nbsp;defines&nbsp;the&nbsp;number&nbsp;of&nbsp;degrees&nbsp;of freedom &nbsp;of&nbsp;the &nbsp;system. &nbsp;The &nbsp;system &nbsp;can &nbsp;be &nbsp;modeled &nbsp;as &nbsp;unidimensional &nbsp;due &nbsp;to &nbsp;its &nbsp;vibration&nbsp;characteristic&nbsp;(i.e., the&nbsp;horizontal&nbsp;vibration&nbsp;is&nbsp;more&nbsp;representative&nbsp;than&nbsp;the&nbsp;others).&nbsp;A&nbsp;three-story shear&nbsp;building is studied and modeled as a 3-DOF spring-mass system. Figure&nbsp;1 shows a schematic&nbsp;of&nbsp;the&nbsp;shear&nbsp;building&nbsp;structure.
</p>
<p align="justify">
	
</p>
<p align="justify">
	<b>Figure 1. </b>a) Experimental model ofa three-story shear building; and b) Equivalent spring-mass model.
</p>
<p>
	a. &nbsp;&nbsp;Use Newton’s second law of&nbsp;motion to derive the system’s EOM. <b>(Show FBDs</b><b>&nbsp;</b><b>and</b><b>&nbsp;</b><b>all</b>
</p>
<p>
	<b>derivations to receive fu</b><b>ll credit)</b><b>&nbsp;</b><b>(10 points)</b>
</p>
<p>
	b. &nbsp;&nbsp;Assume:
</p>
<p>
	<i>m</i>1&nbsp;= <i>m</i>2&nbsp;= <i>m</i>3&nbsp;=&nbsp;5,000 kg
</p>
<p>
	<i>k</i>1&nbsp;= <i>k</i>2&nbsp;= <i>k</i>3&nbsp;= <i>k </i>= 2 kN/m
</p>
<p>
	<b>Using modal analysis, calculate the steady-state responses for:</b>
</p>
<p>
	<b>Note: Both forces are applied</b><b>&nbsp;</b><b>to</b><b>&nbsp;</b><b>the</b><b>&nbsp;</b><b>first</b><b>&nbsp;</b><b>floor</b>
</p>
<p>
	1)&nbsp;&nbsp;F(t)&nbsp;=&nbsp;300 cos 20t&nbsp;<b>N (10 points)</b>
</p>
<p>
	2)&nbsp;&nbsp;F(t)&nbsp;=&nbsp;300δ(t)&nbsp;<b>N (10</b><b>&nbsp;</b><b>points)</b>
</p>
<p>
	<br>
</p>

	<p>
		•&nbsp;&nbsp;&nbsp;<b>For each case, clearly sho</b><b>w your steps in your report and MATLAB</b><b>&nbsp;</b><b>code</b><b>&nbsp;</b><b>(your code</b><b>&nbsp;should be organized similarly to “Exa</b><b>mple_431.m”).</b>
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;<b>Include your MATLAB code with your submission (as a separate m-fi</b><b>le). If</b><b>&nbsp;</b><b>your</b><b>&nbsp;code doesn’t work, you will automatica</b><b>lly lose 50%.</b>
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;<b>Your code should plot both modal an</b><b>d physical solutions.</b>
	</p>
	<p>
		c. &nbsp;&nbsp;List the system’s natural frequencies in order and&nbsp;draw conceptually&nbsp;the three mode&nbsp;shapes&nbsp;ofthe&nbsp;equivalent&nbsp;lumped&nbsp;mass&nbsp;system.&nbsp;<b>(5 </b><b>points</b><b>)</b>
	</p>
	<p>
		d. &nbsp;&nbsp;In reality, the material will exhibit some damping, preventing unbounded resonance&nbsp;responses. Assume a small damping ratio of&nbsp;ξ &nbsp;=&nbsp;0.02&nbsp;for all three modes. Redo the&nbsp;steady-state analysis, including damping, for the same input&nbsp;forces&nbsp;from part b.&nbsp;<b>(15</b><b>&nbsp;</b><b>points)</b>
	</p>

<p>
	<br>
</p>
<p>
	<b><u>Problem 2:</u></b>
</p>
<p align="justify">
	With the development of social economy and construction technology, tall buildings are&nbsp;increasingly built in large cities, which&nbsp;are&nbsp;sensitive&nbsp;to&nbsp;earthquake&nbsp;and&nbsp;wind&nbsp;excitations.&nbsp;A&nbsp;tuned&nbsp;mass&nbsp;damper&nbsp;(TMD) is&nbsp;one&nbsp;of&nbsp;the&nbsp;most&nbsp;traditional&nbsp;vibration&nbsp;control&nbsp;devices, usually&nbsp;consisting&nbsp;of mass,&nbsp;stiffness,&nbsp;and&nbsp;damping&nbsp;elements. A pendulum&nbsp;TMD&nbsp;(PTMD)&nbsp;is&nbsp;a kind&nbsp;of&nbsp;horizontal&nbsp;TMD&nbsp;usually&nbsp;used&nbsp;to&nbsp;protect&nbsp;a&nbsp;tall&nbsp;building&nbsp;against&nbsp;horizontal&nbsp;vibration,&nbsp;where&nbsp;the&nbsp;pendulum&nbsp;provides the&nbsp;stiffness&nbsp;element&nbsp;ofTMD. The&nbsp;natural&nbsp;frequency&nbsp;of&nbsp;PTMD&nbsp;is&nbsp;a&nbsp;single&nbsp;value&nbsp;corresponding&nbsp;to the&nbsp;pendulum's length. You are&nbsp;helping design&nbsp;vibration control for a 3-story&nbsp;building in downtown&nbsp;Philadelphia (usually used for high buildings, but we will make an exception in this project). Your&nbsp;goal is to&nbsp;prevent excessive sway during storms and small&nbsp;seismic events. Using the shear-building&nbsp;model and a pendulum TMD mounted on the&nbsp;top&nbsp;floor,&nbsp;your&nbsp;team&nbsp;must&nbsp;tune&nbsp;the&nbsp;PTMD&nbsp;to&nbsp;ensure&nbsp;the upper floor motion stays below safe thresholds
</p>
<p align="justify">
	
</p>
<p align="justify">
	<b>Figure</b><b>&nbsp;</b><b>2.</b><b>&nbsp;</b><span>a)&nbsp;A&nbsp;simplified&nbsp;building&nbsp;model&nbsp;including&nbsp;a&nbsp;pendulum&nbsp;swinging&nbsp;from&nbsp;the&nbsp;top&nbsp;lumped&nbsp;mass&nbsp;as&nbsp;a&nbsp;tuned&nbsp;mass&nbsp;damper&nbsp;for&nbsp;motion&nbsp;reduction.&nbsp;b)&nbsp;The&nbsp;equivalent&nbsp;spring-mass-pendulum&nbsp;system used to tune the tuned-mass-damper.</span>
</p>
<p>
	a. &nbsp;&nbsp;Derive the system’s EOM using the <b>Euler-Lagrange method</b>. <b>Clearly show the system's</b><b>&nbsp;</b><b>kinetic</b><b>&nbsp;</b><b>and</b><b>&nbsp;</b><b>potential</b><b>&nbsp;</b><b>energies.</b><b>&nbsp;</b><b>Show</b><b>&nbsp;</b><b>all</b><b>&nbsp;</b><b>your</b><b>&nbsp;</b><b>de</b><b>rivations</b><b>&nbsp;</b><b>to</b><b>&nbsp;</b><b>receive</b><b>&nbsp;</b><b>full</b><b>&nbsp;</b><b>credit.</b><b>&nbsp;</b><b>(15</b><b>&nbsp;</b><b>points)</b>
</p>
<p>
	b. &nbsp;&nbsp;Choose the values for m4 &nbsp;and L that will keep the oscillations ofthe third floor around <b>7&nbsp;</b><span>cm peak-to-peak in response to the impulse force from problem&nbsp;1 hitting the first&nbsp;floor.&nbsp;Keep in mind that &nbsp;0&nbsp;&lt;&nbsp;m! &nbsp;≤ &nbsp;3000 kg and 0 &lt; L≤ &nbsp;1 m. </span><b>(15 points)</b>
</p>
<p>
	<span>c. &nbsp;&nbsp;Repeat part b, including a damping ratio ξ &nbsp;=&nbsp;0.02 for all three modes. Comment&nbsp;on the&nbsp;results and how they differ from part b. </span><b>(1</b><b>5</b><b>&nbsp;</b><b>points)</b>
</p>
<p>
	d. &nbsp;&nbsp;In your own words, describe what makes the PTMD reduce the oscillations ofall stories and discuss how the oscillations are affected by the values of&nbsp;m4&nbsp;and L.&nbsp;<b>(5</b><b>&nbsp;</b><b>points)</b>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com