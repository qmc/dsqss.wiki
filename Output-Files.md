### 出力ファイル
`dla` writes results of the simulation to an output file depicted in the following sample.
The initial character of each line indicates the type of line:
`C` for Comment line, `P` for input Parameter, `R` for Result, and `I` for Information.

```
 C This is DSQSS ver.1.1
 
 P D       =            1
 P L       =            4
 P BETA    =       0.1000000000000000
 P NSET    =          100
 P NMCSE   =           10
 P NMCSD   =          100
 P NMCS    =          500
 P SEED    =     71314416
 P NSEGMAX =        10000
 P NVERMAX =        10000
 P NCYC    =            3
 P ALGFILE = algorithm.xml
 P LATFILE = lattice.xml
 P OUTFILE = qmc.log.000
 R anv    = 1.2600000000e-03 1.3228374768e-04
 R ene    = -8.7389634535e-02 2.6235724952e-03
 R spe    = 9.1045055233e-03 1.3488158010e-04
 R len    = 1.0483210915e-01 7.7857156133e-05
 R xmx    = 2.6208027288e-01 1.9464289033e-04
 R amzu   = 4.1600000000e-02 1.1751638613e-03
 R bmzu   = 4.1600000000e-02 1.1751638613e-03
 R smzu   = 2.6832000000e-01 1.4617258376e-03
 R xmzu   = 2.6832000000e-01 1.4617258376e-03
 R amzs   = -1.6000000000e-04 1.1371344456e-03
 R bmzs   = -1.1044073693e-04 1.1322290343e-03
 R smzs   = 2.3536000000e-01 1.2430834910e-03
 R xmzs   = 2.3497127399e-01 1.2410218249e-03
 I [the maximum number of segments]          = 13
 I [the maximum number of vertices]          = 9
 I [the maximum number of reg. vertex info.] = 3
 ```

- Observables
    - Mean value and statistical error are calculated.
    - Users can define other observable by editing `measure_specific.h` and `measure_specific.cc`.

The average number of vertex<br>
<img src="math_png/anv.png" alt="equation"/>
<br/>

Energy density<br>
<img src="math_png/ene.png" alt="equation"/>
<br/>

The average length of worm paths<br>
<img src="math_png/len.png" alt="equation"/>
<br/>

Transverse susceptibility<br>
<img src="math_png/xmx.png" alt="equation"/>
<br/>

Magnetization (uniform, τ=0)<br>
<img src="math_png/amzu.png" alt="equation"/>
<br/>

Magnetization (uniform, τ-integrated)<br>
<img src="math_png/bmzu.png" alt="equation"/>
<br/>

Structure factor (uniform)<br>
<img src="math_png/smzu.png" alt="equation"/>
<br/>

Susceptibility (uniform）<br>
<img src="math_png/xmzu.png" alt="equation"/>
<br/>

Magnetization (staggered, τ=0)<br>
<img src="math_png/amzs.png" alt="equation"/>
<br/>

Magnetization (staggered, τ-integrated)<br>
<img src="math_png/bmzs.png" alt="equation"/>
<br/>

Structure factor (staggered)<br>
<img src="math_png/smzs.png" alt="equation"/>
<br/>

Susceptibility (staggered)<br>
<img src="math_png/xmzs.png" alt="equation"/>
<br/>

<br>
<img src="math_png/cov.png" alt="equation"/>
<br/>

<img src="math_png/canonical_expectation_output.png" alt="equation"/>
<br/>
<img src="math_png/MC_expect_output.png" alt="equation"/>
<br/>
<img src="math_png/ene_density.png" alt="equation"/>
<br/>
<img src="math_png/specheat.png" alt="equation"/>
<br/>
<img src="math_png/mag_component.png" alt="equation"/>
<br/>
<img src="math_png/str_factor.png" alt="equation"/>
<br/>
<img src="math_png/suscep.png" alt="equation"/>
<br/>
<img src="math_png/Ham.png" alt="equation"/>
<br/>
<img src="math_png/temperature.png" alt="equation"/>
<br/>
<img src="math_png/nvertex.png" alt="equation"/>
<br/>
<img src="math_png/energy_base.png" alt="equation"/>
<br/>
<img src="math_png/nvertex.png" alt="equation"/>
<br/>
<img src="math_png/mag_q.png" alt="equation"/>
<br/>
<img src="math_png/NCYC.png" alt="equation"/>
<br/>
<img src="math_png/zerovec.png" alt="equation"/>
<br/>
<img src="math_png/pivec.png" alt="equation"/>
<br/>

<img src="math_png/Tprod.png" alt="equation"/>
<br/>
<img src="math_png/Qtilde.png" alt="equation"/>
<br/>
<img src="math_png/QQ.png" alt="equation"/>
<br/>

