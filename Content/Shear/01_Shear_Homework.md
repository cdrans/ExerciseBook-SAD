# Homework
These are the recommended homework problems for the topic of **Transverse Shear**. 

```{warning} Remember

You are not limited to the use of a scientific calculator for homework problems. You may use a graphing calculator or computer to aid you in repetitive calculations or plotting functions for visualization.

```
## Shear Centres

### Exercise 1

````{exercise} 
:label: hw_shear_1

Consider the thin-walled I-beam profile with symmetric angled flanges shown below with dimensions shown parametrically in terms of variable $a$. Derive an expression for the location of the shear centre in terms of the geometric variables in the figure below.

```{figure} ./Figures/hw_shear_1.svg
:alt: Thin-walled I-beam profile with symmetric angled flanges. The length of the flanges is 2a, the hieght of the web is 4a, and the thickness of the web and flanges is t.
:width: 60%
:align: center
```
````

````{solution} hw_shear_1
:class: dropdown
::::{tab-set}
:::{tab-item} Final Answer

```{figure} ./Figures/hw_shear_1_sol1.svg
:alt: Sketch of the beam profile showing the location of the shear center as laying on the line of symmetry and to the left of the web.
:width: 40%
:align: center
```

$\xi  = 2a\left( {\frac{{\sin \theta \cos \theta }}{{16 + {{\sin }^2}\theta }}} \right)$


:::
:::{tab-item} Intermediate Answers

${I_{xx}} = \left( {\frac{{64}}{3} + \frac{4}{3}{{\sin }^2}\theta } \right)t{a^3}$
:::
::::
````

### Exercise 2

````{exercise} 
:label: hw_shear_2

Consider the thin-walled beam profile shown below. Derive the position of the shear centre, $\xi$, relative to the intersection point of the two semi-circular halves of the cross-section.

```{figure} ./Figures/hw_shear_2.svg
:alt: Thin-walled symmetric E-beam profile comprised of semi-circular segments. Key elements include radius lines marked "r," uniform thickness "t," horizontal distance to the shear centre "ξ," and centroid of the section "C" on the x-axis.
:width: 40%
:align: center
```
````

````{solution} hw_shear_2
:class: dropdown
::::{tab-set}
:::{tab-item} Final Answer


$\xi = \frac{{\pi r}}{3}$


:::
:::{tab-item} Intermediate Answers

Needed Section Prperties

${I_{xx}} = 3\pi t{r^3}$


:::
::::
````


### Exercise 3

````{exercise} 
:label: hw_shear_3

Consider the symmetric thin-walled channel profile shown below. The flanges each have a length $a$ and the web has a height $h$. The thickness of the flanges vary linearly from $t_1$ at their free ends to $t_2$ at their intersection with the web, while the web has a thickness of $t_3$. Derive the expression for the shear centre relative to the centre of the web ($\xi$ in the figure below).

```{figure} ./Figures/hw_shear_3.svg
:alt: Thin-walled symmetric channel profile with a constant thickness web and linearly variying thickness flanges. The web has a height $h$ and thickness $t_3$ while the flanges have a length $a$ and vary in thickness from $t_1$ at their free ends to $t_2$ at their intersection with the web.
:width: 60%
:align: center
```
````

````{solution} hw_shear_3
:class: dropdown
::::{tab-set}
:::{tab-item} Final Answer


$\xi  = \frac{{{a^2}\left( {2{t_1} + {t_2}} \right)}}{{3a\left( {{t_1} + {t_2}} \right) + h{t_3}}}$


:::
:::{tab-item} Intermediate Answers

Relevant Section Properties:

${I_{xx}} = \frac{{{h^2}}}{{12}}\left( {{t_3}h + 3\left( {{t_1} + {t_2}} \right)a} \right)$
:::
::::
````


### Exercise 4

````{exercise} 
:label: hw_shear_4

Consider the non-symmetric thin-walled channel profile shown below. Derive the expressions for the vertical and horizontal positions of shear centre relative to the intersection of the lower flange and web ($\xi$ and $\eta$ in the figure below).

```{figure} ./Figures/hw_shear_4.svg
:alt: Thin-walled symmetric channel profile with a constant thickness web and linearly variying thickness flanges. The web has a height $h$ and thickness $t_3$ while the flanges have a length $a$ and vary in thickness from $t_1$ at their free ends to $t_2$ at their intersection with the web.
:width: 40%
:align: center
```
````

````{solution} hw_shear_4
:class: dropdown
::::{tab-set}
:::{tab-item} Final Answer

$\xi  = \frac{{45}}{{97}}a$

$\eta  = \frac{{46}}{{97}}a$



:::
:::{tab-item} Intermediate Answers

Relevant Section Properties for coordinate frame $x$ positive to the left and $y$ positive down:

${I_{xx}} = \frac{{16}}{3}{a^3}t$

${I_{yy}} = \frac{{53}}{{24}}{a^3}t$

${I_{xy}} =  - {a^3}t$
:::
::::
````

### Exercise 5


````{exercise} 
:label: hw_torsion_5

Consider the symmetric thin-walled channel profile shown below. Derive the location of the shear centre of the section. Make sure to define clear references for its position.

```{figure} ./Figures/hw_shear_5.svg
:alt: Thin-walled symmetric open quarter-circle profile with tangent linear extensions of length equal to the radius of the quarter-circle region. The profile has a constant thickness of t.
:width: 40%
:align: center
```

````

````{solution} hw_torsion_5
:class: dropdown
::::{tab-set}
:::{tab-item} Final Answer

The shear centre is located $1.2r$ to the left of point $O$ along the horizontal reference passing through point $O$.

:::
:::{tab-item} Intermediate Answers

Relevant Section Properties for coordinate frame $x$ positive to the left and $y$ positive down:

${I_{xx}} = 2.32t{r^3}$

:::
::::
````

## Shear Flow in Open Sections

You effictively already practice this when calculating shear centre locations and when analyzing closed sections and make the cut to analyze them as open sections first.

## Shear Flow in Closed Sections

### Exercise 6


````{exercise} 
:label: hw_torsion_6

Consider the closed thin-walled quarter-circle cross-section with constant thickness $t$ as shown below. Calculate the shear flow distribution around the section for a vertical internal shear force $V$ that is tangential to the curved segment of the section.

```{figure} ./Figures/hw_shear_6.svg
:alt: Thin-walled symmetric closed quarter-circle profile with a constant thickness of t. The profile is subjected to a shear load V perpendicular to the line of symmetry and tangent to the quarter circle arc.
:width: 40%
:align: center
```
````

````{solution} hw_torsion_6
:class: dropdown
::::{tab-set}
:::{tab-item} Final Answer

Using the following references and assumed shear flow directions:
```{figure} ./Figures/hw_shear_6_key.svg
:alt: Question profile with reference s directions and assumed shear flow directions established.
:width: 40%
:align: center
```
The shear flow distributions relative to the above references and assumed directions are:

${q_{O1}\left( \theta \right)} = \frac{V}{r}\left( {1.61\cos \theta  - 0.80} \right)$

${q_{12}\left( s \right)} = \frac{V}{{{r^3}}}\left( {0.57{s^2} - 1.14rs + 0.33{r^2}} \right)$

${q_{32}\left( {s'} \right)} = -{q_{12}\left( {s'} \right)}$

${q_{3O}\left( \theta \right)} = \frac{V}{r}\left( {1.61\cos \theta  - 0.80} \right)$

Please note that since $\theta$ is measured counterclockwise from the $x$-axis in our reference setup, then $\theta$ is negative along segment $3O$.

:::
:::{tab-item} Intermediate Answers

Relevant Section Properties for coordinate frame $x$ positive to the left and $y$ positive down:

${I_{xx}} = 0.62t{r^3}$

:::
::::
````

### Exercise 7


````{exercise} 
:label: hw_torsion_7

Consider the closed thin-walled hexagonal cross-section with constant thickness $t$ as shown below. All sides of the hexagon have an equal length $a$. Calculate the shear flow at points 1 through 8 for a vertical internal shear force $V$ that is aligned with the rightmost vertical web of the section.

```{figure} ./Figures/hw_shear_7.svg
:alt: Thin-walled symmetric closed hexagonal profile with a constant thickness of t. The profile is subjected to a vertical shear load V aligned with the right vertical web.
:width: 50%
:align: center
```
````

````{solution} hw_torsion_7
:class: dropdown
::::{tab-set}
:::{tab-item} Final Answer

Using the following references and assumed shear flow directions:
```{figure} ./Figures/hw_shear_7_key.svg
:alt: Question profile with reference s directions and assumed shear flow directions established.
:width: 50%
:align: center
```
The shear flow at each vertex is given by (assumed positive direction is counterclockwise):

${q_1} =  - \frac{{0.52V}}{a}$

${q_2} = {q_8} =  - \frac{{0.47V}}{a}$

${q_3} = {q_7} =  - \frac{{0.17V}}{a}$

${q_4} = {q_6} =  \frac{{0.13V}}{a}$

${q_5} =  \frac{{0.18V}}{a}$



:::
:::{tab-item} Intermediate Answers

The relevant section property needed to solve this problem is: ${I_{xx}} = \frac{5}{2}{a^3}t$

:::

:::{tab-item} Recommended Approach
```{figure} ./Figures/hw_shear_7_approach.png
:alt: Illustration of how to break up homework problem into a super-position of a torsion and symmetric transverse shear problem.
:width: 100%
:align: center
```


:::

::::
````

### Exercise 8


````{exercise} 
:label: hw_torsion_8

Consider the closed thin-walled symmetric box girder cross-section $ABCDEO$ shown below. The section has a variable thickness with segment $BCD$ having a thickness of $8~mm$, segments $DE$ and $AB$ having a thickness of $10~mm$, and segment $EOA$ having a thickness of $12~mm$. Calculate the shear flow distributions and maximum shear stress in the section for an internal vertical shear force of $500~kN$ acting through along the line of symmetry of the cross-section.

```{figure} ./Figures/hw_shear_8.svg
:alt: Thin-walled symmetric box girder profile ABCDEO. The profile is subjected to a vertical shear load of 500 kN acting through its shear centre.
:width: 70%
:align: center
```

````

````{solution} hw_torsion_8
:class: dropdown
::::{tab-set}
:::{tab-item} Final Answer

Using the following references and assumed shear flow directions:
```{figure} ./Figures/hw_shear_8_key.svg
:alt: Question profile with reference s directions and assumed shear flow directions established.
:width: 50%
:align: center
```
The shear flow distribution is described by:

${q_{OA}} = \left( {0.25\frac{N}{{m{m^2}}}} \right){s_1}$

${q_{AB}} = \left( {0.21\frac{N}{{m{m^2}}}} \right){s_2} - \left( {2.14 \times {{10}^{ - 4}}\frac{N}{{m{m^3}}}} \right)s_2^2 + 250\frac{N}{{mm}}$

${q_{BC}} = \left( { - 0.17\frac{N}{{m{m^2}}}} \right){s_3} + 246\frac{N}{{mm}}$

The shear flows are symmetric across the line of symmetry.

$\tau_{max} = 30.8~MPa$ and occurs in BD at points B and D

**NOTE:** The maximum shear stress does not act at the point of maximum shear flow in this case (which would be the midpoint of AB and ED). Although the shear flow is smaller at points B and D than at the N.A., since the thickness is smaller in the upper flange than the webs, the shear stress is actually higher at in the flanges.

:::
:::{tab-item} Intermediate Answers

Relevant section properties: $I_{xx} = 101.25 \times 10^8~mm^4$

The location of the maximum shear stress will correspond to the location of the N.A. for the internal moment that will develop as a result of the vertical shear force.

:::
::::
````