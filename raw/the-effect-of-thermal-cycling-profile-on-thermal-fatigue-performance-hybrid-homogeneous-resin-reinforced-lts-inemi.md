Source: https://thor.inemi.org/webdownload//2023/Conferences/SMTAI/Burkholder.pdf
Retrieved: 2026-10-24

Originally published in the proceedings of the
SMTA International, October 9 - October 12, 2023
The Effect of Thermal Cycling Profile on Thermal Fatigue Performance
of an 84-Pin Thin Core BGA with Hybrid, Homogeneous, and
Resin Reinforced Low Temperature Solder Interconnects
Dan Burkholder1, Raiyo Aspandiar2, Yunfei Wang2, Russ Brown3, Richard Coyle4, Babak Arfaei5, Vasu Vasudevan6, Aileen
Allen7, Keith Howell8, Qin Chen9, Derek Daily10, Haley Fu11, Carol Handwerker12, Ralph Lauwaert13, Daniel Werkhoven13,
Kei Murayama14, Hongwen Zhang15, Francis Mutuku15, Huaguang Wang15, Morgana Ribas16, and Murali Sarangapani17
1Intel Corporation, Chandler, AZ, USA, 2Intel Corporation, Hillsboro, OR, USA, 3Intel Corporation, Folsom, CA, USA,
4Nokia, Murray Hill, NJ, USA, 5Binghamton University, Binghamton, NY, USA, 6Dell Technologies, Round Rock, TX,
USA, 7HP, Inc., Palo Alto, CA, USA, 8Nihon Superior Co., Ltd., Osaka, Japan, 9Eunow, Suzhou, China, 10Senju Comtek
Corp, Santa Clara, CA, 11iNEMI, Shanghai, China, 12Purdue University, West Lafayette, IN, USA, 13Interflux Electronics
NV, Belgium, 14Shinko Electric Industries Co. LTD., Nagano, Japan, 15Indium Corporation, Clinton, NY, USA,
16MacDermid Alpha Electronics Solutions, Bengaluru, India, 17Heraeus Materials Singapore Pte Ltd, Singapore
dan.s.burkholder@intel.com raiyo.f.aspandiar@intel.com
ABSTRACT manufactured with LTS solder spheres is soldered to the PCB
There is an increasing interest in many market segments to using a LTS solder paste with matching composition. A JRP
use solder alloys with lower melting temperatures for joint is a special type of hybrid joint that has resin fillets that
electronics assembly. Low temperature solders can provide form during reflow to enhance joint support.
manufacturing, economic, and environmental benefits. Since
To address the resources required for a comprehensive
2015, the International Electronics Manufacturing Initiative
evaluation of low temperature solder technology, the
(iNEMI) Low Temperature Solder Process and Reliability
International Electronic Manufacturing Initiative (iNEMI)
(LTSPR) Project has been evaluating Low Temperature
launched the BiSn-based Low Temperature Soldering
Solder (LTS) paste formulations based on the Bi-Sn system.
Process and Reliability (LTSPR) Project in 2015. Now in this
This paper summarizes the findings from a thermal cycling
third iNEMI LTSPR phase, testing is conducted with two
test to evaluate the effect of thermal cycling profile on
distinct Accelerated Temperature Cycling (ATC) profiles,
thermal fatigue performance of low temperature solders.
0/100° C (IPC-9701B, TC1) and -15/85° C (selected due to
The study uses a daisy chained printed circuit board and two homologous temperature considerations between Sn-Ag-Cu
daisy chained ball grid array (BGA) test vehicles, a 192-pin and Bi-Sn solder and maintaining a similar delta T [100° C]
chip array BGA (CABGA192) and an 84-pin thin core BGA across both ATC profiles). This interim paper reports the
(CTBGA84). The test matrix includes multiple LTS solder thermal cycling results for the 84-pin thin core BGA
alloys designated by code names. The alloys are down component (CTBGA84) tested with the -15/85° C profile and
selected from the larger project alloy matrix based on compares these results (as a companion paper) to the
assembly effectiveness and mechanical test performance. CTBGA84 tested with the 0/100° C profile, presented in a
There are two types of solder alloys, so-called ductile previous publication [61]. Weibull statistics, microstructural
metallurgies that employ alloy modifications to improve the characterization, and failure mode analysis are used to
properties of the basic Bi-Sn alloy, and joint reinforced pastes compare the differences in alloy performance and to compare
(JRP) that employ resin additions that generate in situ fillets the performance of hybrid and homogeneous solder joint
during reflow to provide joint support. Components configurations.
manufactured with the established SAC305 (Sn3.0Ag0.5Cu)
At the time of writing this paper, two of the seven -15/85 °C
composition are used as the baseline for the study.
profile legs had not yet reached the N63 failure criteria per
Three types of LTS solder joints are evaluated, IPC-9701B (homogeneous Sultan 2 at 19% failure rate with
homogeneous, hybrid (heterogeneous), and hybrid formed 25,000 cycles run and hybrid Beserah JRP at 58% failure rate
with joint reinforced pastes (JRP). Hybrid joints have a SAC with 28,500 cycles run). However, as many cycles have
BGA soldered with a ductile metallurgy LTS solder paste. already been completed for this experiment and the Weibull
The resultant solder joint consists of an unmelted SAC region slope (β) and Correlation Coefficient (r2) for these two legs
at the package side of the joint and a melted region at the PCB are healthy, only a relatively small change in the final
side containing Bi from the solder paste. A hybrid joint also Weibull statistics are expected once N63 is reached. The
may be described as heterogeneous because it contains two Weibull statistics data will be updated again when this
regions with clearly distinct microstructures, compositions, experiment finishes completely.
and properties. Homogeneous joints are created when a BGA
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 294

Key words: Low temperature solder, thermal fatigue elemental additions that promote grain refinement,
reliability, thermal cycling, accelerated temperature cycling, precipitate hardening or solid solution strengthening [3]. In
hybrid solder joints, homogeneous solder joints, joint this way, the Bi-Sn microstructure is modified to combine its
reinforced solder pastes, resin, bismuth, solder ball drift. inherent mechanical strength with better ductility and fatigue
resistance to withstand mechanical stresses due to shock or
INTRODUCTION cyclic stresses, such as those associated with mechanical
Low Temperature Solder shock or thermal cycling, respectively. LTS alloys with
The development and implementation of Low Temperature enhanced properties due to elemental additions often are
Solders (LTS) for electronic assembly is being driven by referred to as ductile metallurgies. Another option is the
technical, economic, and environmental requirements. A reinforcement of the solder joint by incorporating resin in the
notable motivation for implementing low temperature solder solder paste. In this case, the resins contained in the solder
processes is to minimize dynamic warpage (flatness as a paste cure during the reflow, forming a physical
function of temperature) of ball grid array (BGA) reinforcement layer that acts as a mechanical barrier around
components and printed circuit boards. Warpage during the metallic solder joint [17]. LTS alloys with enhanced
solder reflow can reduce assembly yields and result in properties due to resin additions are referred to as joint
unpredictable early field failures by creating defects such as reinforced pastes (JRP).
head on pillow (HoP), Non-Wet Open (NWO), and solder
ball bridging (SBB) [1]. Aspandiar et al. [2] and Mokler et al. The primary focus of recent industry LTS studies is on the
[3] have presented data that suggest component warpage assembly and reliability challenges of hybrid (also called
could be minimized if reflow is performed in the range of 160 heterogeneous, or mixed metallurgy) ball grid array (BGA)
to 180 °C. This temperature range is well-below the current solder joints. A hybrid LTS solder joint is defined as a SAC
Sn-Ag-Cu (SAC) reflow range of 240-260 °C. The Mokler BGA that is reflow assembled with LTS solder paste. LTS
study shows a 30-50 % reduction in warpage in a flip chip hybrid BGA solder joints consist of an upper region of
BGA (FCBGA) when reflowed below 180 °C. However, unmelted SAC solder and a lower region of melted SAC
replacing the current SAC alloys with low temperature solder mixed with the Bi-Sn solder paste. Figure 1 shows a
solders requires characterizing thermal fatigue performance back scattered electron (BSE) image of a hybrid solder joint.
of low temperature solders to ensure they meet reliability The Bi presents as the bright white phase in the backscattered
performance expectations. Additionally, assembly processes imaging mode. Independent evaluations of Bi-Sn solders
may need to be created or adapted to support implementation with ductile alloying or resin reinforcement have
of these alloys. demonstrated promising results resisting mechanical shock
[3, 18, 19] and thermal fatigue [20] in hybrid SAC-BiSn BGA
Low temperature soldering, in the context of these current assemblies.
industry discussions, refers to reflow at a peak temperature
below 200 °C. The leading solder alloy candidates for reflow
below 200 ºC are based on the Bi-Sn binary alloy system that
has a melting point of 138 ºC at its eutectic composition of
approximately 42 wt.% Sn and 58 wt.% Bi [4]. The
metallurgy and technology of low temperature solder alloys
is evolving rapidly and detailed information on solder
assembly processing, alloy development, and reliability
testing can be found in several comprehensive reviews [5-
10]. The 42Sn-58Bi binary eutectic alloy initially was
considered a viable Pb-free candidate to replace Sn-Pb solder,
so there are already many available reports on its
performance [11-15]. However, independent investigations
confirmed the poor mechanical shock resistance [16] and
lower fatigue life [14] of 42Sn-58Bi, which was attributed to
its brittle two-phase lamellar microstructure.
Figure 1. A cross-sectional back scattered scanning electron
Since those earlier evaluations of the 42Sn-58Bi binary
image of a hybrid or heterogenous ball grid array solder joint
eutectic alloy, solder suppliers have developed new low
(figure published previously [37]).
temperature solder pastes to improve the reliability
limitations of the binary 42Sn-58Bi alloy. For example, the
ductility of the Bi-Sn alloy can be enhanced by incorporating
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 295

The initial applications for low temperature solder have been Board Assembly Parameters
in portable consumer electronics such as laptop computers Experimental Design
[21], thus most of the hybrid reliability testing has been The experimental design information for this experiment can
focused on mechanical shock and drop requirements [18, 19, be found in a prior publication [62]. Appendix B, Table B-1,
22-27]. However, some applications also require acceptable contains the 7 experimental legs for these temperature
thermal fatigue reliability, and there are much fewer thermal cycling tests [37].
cycling studies compared to drop/shock studies. Existing data
are limited in scope, mostly due to the large number of Stencil Design and Printed Solder Paste Volume
variables under consideration such as solder processing The stencil design and printed solder paste volume
parameters, alloy compositions, paste formulations, and information for this experiment can be found in a prior
component type [1, 9, 20, 23, 28, 29]. Despite more recent publication [62]. Appendix C, Figure C-1, contains the stencil
thermal cycling activity [30-34], many gaps remain in aperture designs for the two components (CABGA192 and
thermal fatigue data for hybrid solder joints. CTBGA84) on the Alloy ATC TV board [37]. Appendix C,
Figure C-2, contains the variability chart for the printed
To address the resources required for an unbiased and solder paste transfer efficiency for the solder pastes used in
comprehensive evaluation of low temperature solder this study to assemble the Alloy ATC TV board [37, 61, 62].
technology, the International Electronic Manufacturing
Initiative (iNEMI) launched the BiSn-based Low Reflow Soldering Profiles
Temperature Soldering Process and Reliability (LTSPR) The reflow soldering profiles information for this experiment
Project in 2015. The project is supported by multiple can be found in a prior publication [62]. Appendix D, Table
stakeholders, including a diverse mix of Original Design D-1, contains the Bi weight%, Ag weight%, initial melting
Manufacturers (ODMs), Original Equipment Manufacturers and liquidus temperatures of the five solder pastes used in this
(OEMs), Electronic Manufacturing Services (EMS), material study [37]. Appendix D, Figure D-1, contains the peak reflow
suppliers, and universities. The first two phases of the project temperature (PRT) and Time Above Liquidus (TAL)
explored material selection, development, and optimization information for the alloys used in this study [37]. Appendix
of surface mount processes specific to low temperature D, Figure D-2, contains the thermocouple locations used on
solders, and evaluation of mechanical shock performance the Alloy ATC TV board. Appendix D, Figures D-3, D-4, D-
[22, 24, 26, 27, 35, 36]. The project is currently in its third 5, D-6, D-7, D-8 and D-9 [37, 61, 62], contain the reflow
phase, which is evaluation of thermal cycling performance. profiles for all 7 experimental legs.
The iNEMI LTSPR thermal cycling test matrix includes Post Reflow Soldering Daisy Chain Resistances
multiple LTS solder alloys that were down selected from the The post reflow soldering daisy chain resistance information
first two phases based on assembly effectiveness and for this experiment can be found in a prior publication [62].
mechanical test performance. These alloys include the ductile Appendix E, Figure E-1, Resistances of the Daisy Chains for
metallurgies that employ alloy modifications to improve the the two Component Types on the Alloy ATC TV boards after
properties of the basic Bi-Sn alloy, and joint reinforced pastes reflow soldering for 16 components of each type on each
(JRP) that employ resin additions that generate in situ fillets board after they were reflow soldered [37, 61, 62]. Some
during reflow to provide joint support. Components daisy chain resistance values for the CTBGA84 in the hybrid
manufactured with the established SAC305 (Sn3.0Ag0.5Cu) Golden Pillow 2 leg are outliers (as denoted by the red square
composition are used as the control for the study. data points in Figure E-1). Figure 2 shows 3D Computer
Tomography (CT) X-ray images and scanning electron
EXPERIMENTAL microscopy images, in the backscattered electron (BSE)
Test Vehicle mode of joints, with an appearance like that of a Head-on-
Component and Test Board Description Pillow (HoP) solder defect, in the hybrid Golden Pillow 2
The test vehicle components and test board information for JRP leg for the CTBGA84 component [37, 61].
this experiment can be found in a prior publication [62].
Appendix A, Table A-1, contains the attributes of the BGA
package and PCB [37] used in this experiment. Appendix A,
Figure A-1, contains the CABGA192 and CTBGA84 daisy
chained components and pin diagrams with die sizes and
locations [37, 39]. Appendix A, Figure A-2, contains a fully
populated, daisy chained PCB and the daisy chained
CABGA192 and CTBGA84 components [37].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 296

Accelerated Temperature Cycling
Accelerated temperature cycling (ATC), or thermal cycling
(TC), is the recognized technique for evaluating the thermal
fatigue performance of solder attachments. Daisy chained
components and circuit boards enable electrical continuity
testing after surface mount assembly and in situ, continuous
monitoring during thermal cycling. The thermal cycling plan
|     |     |     |     |     |     | includes  | two  distinct  | thermal  | cycling  |     | profiles,  | 0/100  | °C  |
| --- | --- | --- | --- | --- | --- | --------- | -------------- | -------- | -------- | --- | ---------- | ------ | --- |
and -15/85 °C. The 0/100 °C profile is designated as TC1 in
|     |     |     |     |     |     | the  IPC-9701B  |                 | performance  |              | document  | that     | provides  |     |
| --- | --- | --- | --- | --- | --- | --------------- | --------------- | ------------ | ------------ | --------- | -------- | --------- | --- |
|     |     |     |     |     |     | guidance        | for  assessing  |              | reliability  | of        | surface  | mount     |     |
attachments [44]. Both ATC profiles used in this study had a
|     |     |     |     |     |     | nominal hot and cold ramp and dwell times of 10 minutes,  |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- |
Figure 2. Examples of HoP-like solder joints in the hybrid  resulting in a total cycle time of 40-minutes.
Golden Pillow 2 JRP leg of CTBGA84 components (figures

published previously [37, 61]).   The -15/85 °C profile is not part of the IPC-9701B standard,
|     |     |     |     |     |     | but there was a particular reason for using this thermal  |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- |
Similar solder joint structures were reported in the Process
cycling profile, a reason directly related to the lower melting
development phase of the current iNEMI LTSPR project
temperature of the Bi-Sn solder.
| [22]. These defects are believed to form by the premature  |     |     |     |     |     |     |     |     |     |     |     |     |     |
| ---------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
gelling of the resin in the JRP paste before the solder has
|     |     |     |     |     |     | The homologous temperature, T |     |     | h  is defined as the ratio of the  |     |     |     |     |
| --- | --- | --- | --- | --- | --- | ----------------------------- | --- | --- | ---------------------------------- | --- | --- | --- | --- |
become molten and has wet the BGA SAC sphere. This issue
|     |     |     |     |     |     | temperature a material is at, T, and its melting point, T |     |     |     |     |     |     | , with  |
| --- | --- | --- | --- | --- | --- | --------------------------------------------------------- | --- | --- | --- | --- | --- | --- | ------- |
m
was mostly seen with the finer pitch CTBGA84 component.  the calculation done on the Kelvin scale; T  = T(K)/T (K).
|     |     |     |     |     |     |     |     |     |     |     | h   |     | m   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Increasing the initial reflow ramp rate to >3°C/sec (from 1- Material degradation processes, such as creep that occurs
2°C/sec) for the hybrid Golden Pillow 2 leg is one suggested
when subjected to fatigue stresses, as well as annealing
method to eliminate these defects [22], but this was difficult  processes, such as recrystallization and grain growth of the
to achieve on the ATV test board.  microstructure within metals, occur at T  greater than 0.4
h

|     |     |     |     |     |     | [45].  At  | temperatures  | where  | T h |   is  greater  | than  | 0.9,  | the  |
| --- | --- | --- | --- | --- | --- | ---------- | ------------- | ------ | --- | -------------- | ----- | ----- | ---- |
Microstructural Characterization and Failure Analysis
strength and hardness of metals reduces precipitously. This
Baseline characterizations were performed on representative  thermal cycling profile was used mainly due to the concern
board level assemblies from each of the test cells to document
that the upper dwell temperature of 100 °C in the original
the solder joint quality and basic solder microstructure at time
|     |     |     |     |     |     | temperature  | cycling  | profile  | (0/100  | °C)  | was  | above  | a   |
| --- | --- | --- | --- | --- | --- | ------------ | -------- | -------- | ------- | ---- | ---- | ------ | --- |
zero, before the start of temperature cycling. This enabled  homologous temperature of 0.9 for BiSn solders.
comparisons to be made between samples at time zero to

| samples  | that  were  removed  | subsequently  |     | from  | the  |            |           |      |             |     |              |     |       |
| -------- | -------------------- | ------------- | --- | ----- | ---- | ---------- | --------- | ---- | ----------- | --- | ------------ | --- | ----- |
|          |                      |               |     |       |      | Figure  3  | displays  | the  | homologous  |     | temperature  |     | (T )  |
h
temperature cycling chamber (after sample electrical failure  comparison between  Sn-Ag-Cu  solder  and  Bi-Sn  solder.
had occurred, opportunistically, at different cycle read points
Since Bi-Sn solder has a lower melting point (~138 °C) than
| during  | the  test)  for  characterization  |     | and  | failure  | mode  |     |     |     |     |     |     |     |     |
| ------- | ---------------------------------- | --- | ---- | -------- | ----- | --- | --- | --- | --- | --- | --- | --- | --- |
Sn-Ag-Cu solder (~217 °C), its homologous temperature line
analysis.
is above that of Sn-Ag-Cu. At the upper dwell temperature of

|     |     |     |     |     |     | 100 °C for the 0/100 °C thermal cycling test, T |     |     |     |     |     |  for Bi-Sn  |     |
| --- | --- | --- | --- | --- | --- | ----------------------------------------------- | --- | --- | --- | --- | --- | ----------- | --- |
Microstructural characterizations and failure mode analyses  h
|                                                            |                       |     |        |            |     | solder is 0.92. To lower the T |     |                                          |  below 0.90, 85 °C was chosen  |                    |     |          |     |
| ---------------------------------------------------------- | --------------------- | --- | ------ | ---------- | --- | ------------------------------ | --- | ---------------------------------------- | ------------------------------ | ------------------ | --- | -------- | --- |
| were done using metallographic cross-sectioning and using  |                       |     |        |            |     |                                |     |                                          | h                              |                    |     |          |     |
|                                                            |                       |     |        |            |     | as  the upper dwell            |     | temperature                              |                                | for  an alternate  |     | thermal  |     |
| the  Scanning                                              | Electron  Microscope  |     | (SEM)  | operating  | in  |                                |     |                                          |                                |                    |     |          |     |
|                                                            |                       |     |        |            |     | cycling profile. The T         |     |  for Bi-Sn solder at 85 °C is 0.87. The  |                                |                    |     |          |     |
| Backscattered Electron (BSE) imaging mode. With BSE        |                       |     |        |            |     |                                |     | h                                        |                                |                    |     |          |     |
 for SAC is 0.73 at 85 °C.
| imaging, the number of electrons reaching the detector is  |     |     |     |     |     | T h |     |     |     |     |     |     |     |
| ---------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

proportional to the atomic number (Z), which makes it
| effective     | for  differentiating       | phases.  | This     | has  | been  |     |     |     |     |     |     |     |     |
| ------------- | -------------------------- | -------- | -------- | ---- | ----- | --- | --- | --- | --- | --- | --- | --- | --- |
| demonstrated  | for  SAC  microstructures  |          | [41-43]  | and  | is    |     |     |     |     |     |     |     |     |
particularly useful for differentiating the high-Z Bi phase in
solder microstructures [26, 41, 43]. The SEM operating in
the secondary electron imaging (SEI) mode was used to
observe the resin fillets.

Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 297

Figure 4a through Figure 4d, and hybrid assemblies are
shown in Figure 4e and Figure 4f [61]. As discussed in the
assembly section, the stencil aperture was designed to
produce an initial solder-paste volume-to-BGA ball volume
(PBV) ratio of between 0.5 and 0.6 for all four hybrid
assemblies.
Despite a constant volume ratio, there is a noticeable
variation in the amount of Bi mixing in the solder joints
imaged in Figure 4. This variation in Bi mixing could result
from different peak reflow temperatures and time above
Figure 3: Homologous Temperature (T ) Comparison
h liquidus (Appendix, Figure D-1), different flux chemistries,
between Sn-Ag-Cu solder and Bi-Sn solder [45].
as well as compositional differences in Bi content and minor
alloy additions of the pastes.
The difference between the two thermal cycling dwell
temperature extremes (∆T) is a critical parameter when
selecting thermal cycling test profile since in the literature,
many acceleration models that have been widely used to
predict the lifetimes of solder joints of electronic packages
include ∆T as a key factor [46-49]. Hence, the same 100 °C
∆T was set for the second thermal cycling profile to match
the original 0/100 °C profile. Consequently, the dwell
temperature extremes for this second profile were set at
-15 °C to 85 °C.
Nonetheless, since the paramount goal in this work was to
compare the temperature cycling fatigue resistance of SAC
and Bi-Sn BGA solder joints, setting the upper dwell
temperature of the second thermal cycling profile at the same
T of that for SAC at 100 °C would have been most
h
appropriate. However, from Figure 3 it is apparent that this
would require the upper dwell temperature to be at 40 °C.
Using a -40 to 40 °C temperature profile would be impractical
since the time needed to get adequate solder joint failures
would extend beyond 3 to 5 years.
Figure 4. Cross sectional images of as-assembled hybrid and
During thermal cycling, the solder joints are monitored using JRP CTBGA84 LTS solder joints before thermal cycling.
an event detector set at a resistance limit of ≥1000 ohms. Bismuth mixing is revealed using BSE imaging in a) Beserah
Failure data are reported as characteristic lifetime η (the JRP and b) Golden Pillow 2 JRP. Resin fillet formation is
number of cycles to achieve 63.2% failure), Weibull slope β, outlined in the SEI images in c) Beserah JRP and d) Golden
Correlation Coefficient r2, and 1% Cumulative Failure from Pillow 2 JRP. Bismuth mixing is revealed using BSE imaging
a two-parameter (2-P) Weibull analysis. in e) hybrid Red Flesh and f) hybrid Sultan 2 (figures
published previously [61]).
RESULTS AND DISCUSSION
Solder Joint Characterization The amount of Bi mixing was estimated using ImageJ, a
During the reflow assembly process, the SnBi-based solder public domain Java image processing program available from
paste melts and wets the SAC balls and Cu metallization on the National Institute of Health (NIH)) [52]. Sixteen solder
the PCB pads. Sn and Cu dissolve into the melt until it joints for each leg were imaged using the SEM and the back
reaches equilibrium. The microstructure and Bi distribution scattered detector. The area of Bi mixed region was measured
of hybrid joints after SMT reflow depend on variables such with respect to the area of entire joint. Figure 5 shows the
as reflow peak temperature, initial solder paste to solder ball average values of Bi mixing for the four hybrid experimental
volume ratio, cooling rate, and solder composition [55, 56]. legs. For the CTBGA84 hybrid solder joints, hybrid Beserah
Figure 4 shows low magnification BSE and SEI images of as JRP has the lowest average Bi mixing and hybrid Sultan 2 has
assembled CTBGA84 samples. JRP assemblies are shown in the highest average Bi mixing.
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 298

Accelerated Temperature Cycling Results
This section includes the CTBGA84 component Accelerated
Temperature Cycling (ATC) Weibull statistics, distribution
plots and a summary analysis of the data, comparing results
of the 0/100 °C with the -15/85 °C thermal cycling profiles.
Figure 7 is a bar chart comparing the characteristic lifetime
statistics, and Figure 8 is a bar chart comparing the 1%
cumulative failure statistics, for all LTS alloy test legs from
the 0/100 °C (results published previously [61]) and -15/85
°C ATC profiles. Figure 9 and Figure 10 are bar charts
including the 1% cumulative failure and characteristic
lifetime statistics from the 0/100 °C (results published
Figure 5. A bar chart of the average solder joint Bi mixing
previously [61]) and -15/85 °C thermal cycling profiles
levels in the four hybrid legs for the CTBGA84 component.
respectively.
Bismuth mixing was estimated using the ImageJ processing
program (figure published previously [61]).
Figure 11 are composite Weibull distribution plots for all test
legs from the -15/85 °C ATC profile (the bottom plot includes
Figure 6 shows the solder joint microstructures of as-
90% confidence intervals). Figure 12 are two Weibull
assembled CTBGA84 homogeneous Red Flesh (Figure 6a)
distribution plots, for the hybrid Red Flesh, hybrid Sultan 2
and homogeneous Sultan 2 (Figure 6b) samples before
and SAC305 baseline legs from the -15/85 °C ATC profile
thermal cycling [61]. One key difference between Red Flesh
(the bottom plot includes 90% confidence intervals). Figure
and Sultan 2 is the weight percent of Bi is much greater for
13 are two Weibull distribution plots, for the homogeneous
Sultan 2 (56-58%) than Red Flesh (40%). In general, the
Red Flesh, homogeneous Sultan 2 and SAC305 baseline legs
distributions of the Bi phase in both homogeneous assemblies
from the -15/85 °C ATC profile (the bottom plot includes
are similar. There are two distinct Bi precipitate
90% confidence intervals). Figure 14 are two Weibull
morphologies, with large primary Bi particles and small
distribution plots, for the hybrid Beserah JRP, hybrid Golden
plate-like precipitates. Sultan 2 has more prominent large
Pillow 2 JRP and SAC305 baseline legs from the -15/85 °C
primary Bi precipitates and finer, close spaced plate-like
ATC profile (the bottom plot includes 90% confidence
precipitates. These findings are consistent with the work of
intervals). The Weibull statistics for both ATC profiles are
Belyakov et al. who identified two types of Bi phases in Bi
then summarized in Table 1 (results for 0/100 °C were
containing solders. They described the two Bi morphologies
published previously [61]).
as large, chunky Bi particles that form in the grain boundary
during solidification and as small Bi plates that precipitate in
the solid state [53].
Figure 7. A bar chart comparing the characteristic lifetime
statistics of the CTBGA84 component for all LTS alloy test
legs from the 0/100 °C (results published previously [61]) and
Figure 6. Cross sectional solder joint images of as-assembled -15/85 °C ATC profiles.
CTBGA84 a) homogeneous Red Flesh and b) homogeneous
Sultan 2 before thermal cycling (results published previously
[61]).
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 299

Figure 8. A bar chart comparing the 1% cumulative failure
statistics of the CTBGA84 component for all LTS alloy test
legs from the 0/100 °C (results published previously [61]) and
-15/85 °C ATC profiles.
Figure 11. CTBGA84 composite Weibull distribution plots
showing thermal cycling results for all 6 LTS legs and the
SAC305 baseline from the -15/85 °C ATC profile (the bottom
plot includes 90% confidence intervals).
Figure 9. A bar chart showing the CTBGA84 component 1%
cumulative failure and characteristic lifetime statistics from
the 0/100 °C ATC profile (results published previously [61]).
Figure 10. A bar chart showing the CTBGA84 component
1% cumulative failure and characteristic lifetime statistics
from the -15/85 °C ATC profile.
Figure 12. CTBGA84 Weibull distribution plots showing
thermal cycling results for hybrid Red Flesh, hybrid Sultan 2
and SAC305 baseline from the -15/85 °C ATC profile (the
bottom plot includes 90% confidence intervals).
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 300

Table 1. Summary of Weibull statistics for the CTBGA84
component run in the 0/100 °C ATC profile (results published
previously [61]) and in the -15/85C °C ATC profile.
Figure 13. CTBGA84 Weibull distribution plots showing
thermal cycling results for homogeneous Red Flesh, From the Weibull characteristic lifetime analysis shown in
homogeneous Sultan 2 and SAC305 baseline from the T a b l e 1 and Figures 7-14, all LTS legs in the less aggressive
-15/85 °C ATC profile (the bottom plot includes 90% -15/85 °C profile had comparable or exceeded the
confidence intervals). characteristic lifetime performance of the SAC305 baseline,
when adding 90% confidence intervals. In the more
aggressive 0/100 °C profile, all LTS legs had comparable or
exceeded the characteristic lifetime performance of the
SAC305 baseline, when adding 90% confidence intervals,
except for hybrid Red Flesh which had a lower characteristic
lifetime performance (as presented in a previous publication
[61]).
From the Weibull 1% cumulative failure analysis shown in
Table 1 and Figures 7-14, when adding 90% confidence
intervals in the less aggressive -15/85 °C profiles, all LTS
legs had comparable 1% cumulative failure performance
except for hybrid Golden Pillow 2 JRP, which had a very
different slope than the other legs (β=1.1), with first failures
starting as early as 507 cycles. In the more aggressive 0/100
°C profile, all LTS legs had comparable or exceeded the 1%
cumulative failure performance of the SAC305 baseline,
when adding 90% confidence intervals, except for
homogeneous Red Flesh which had a lower 1% cumulative
failure performance (as presented in a previous publication
[61]).
Figure 14. CTBGA84 Weibull distribution plots showing The early 1% cumulative failures, in the -15/85 °C profile
thermal cycling results for hybrid Beserah JRP, hybrid hybrid Golden Pillow 2 leg, indicate a time zero SMT quality
Golden Pillow 2 JRP and SAC305 baseline from the -15/85 defect (HoP-like solder joints as shown in Figure 2). These
°C ATC profile (the bottom plot includes 90% confidence defects are believed to form by the premature gelling of the
intervals). resin in the JRP paste before the solder has become molten
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 301

and has wet the BGA SAC sphere. Increasing profile leg. The results show the factor by which the -15/85
the initial reflow profile ramp rate to >3°C/sec (from 1- °C 1% cumulative failure was either increased or decreased
2°C/sec) for the Golden Pillow 2 leg is one suggested method relative to the 0/100 °C 1% cumulative failure for each leg.
to eliminate these defects [22]. For example, if an alloy had the same 1% cumulative failure
performance across the two different ATC profiles, the ratio
Table 2. CTBGA84 component characteristic lifetime ratio would result in 1X. This analysis shows that the CTBGA84
comparison of the 0/100 °C ATC profile (results published component SAC305 baseline 1% cumulative failure was
previously [61]) and the -15/85 °C ATC profile. increased by 1.57X in the -15/85 °C profile then the 0/100 °C
profile. Homogenous Red Flesh (2.36X) and homogeneous
Sultan 2 (2.05X) were both increased beyond the SAC305
baseline 1% cumulative failure ratio, while hybrid Red Flesh
(1.30X), hybrid Beserah JRP (0.96X), hybrid Sultan 2
(0.81X) and hybrid Golden Pillow 2 JRP (0.03X) were all
decreased.
Failure Mode Analysis
The microstructural response of SAC solder joints during
thermal cycling is well known. The coarsening of the network
Table 2 shows the CTBGA84 component characteristic of Ag Sn precipitates is followed by recrystallization and
3
lifetime ratio comparisons, which were calculated by propagation of cracks along the newly formed Sn grain
dividing the characteristic lifetime of the -15/85 °C thermal boundaries. BGA thermal fatigue failures in Sn-based solders
cycling profile leg by the characteristic lifetime of the 0/100 typically have a crack path through the strain-localized region
°C profile leg. The results show the factor by which the o f t h e bulk solder, although propagation may proceed close
-15/85 °C characteristic lifetime was either increased or to the IMC interfacial layer. The fracture path is characterized
decreased relative to the 0/100 °C characteristic lifetime for by local recrystallization, global recrystallization, crack
each leg. For example, if an alloy had the same characteristic branching, and cavitation at boundary triple points (for
lifetime performance across the two different ATC profiles, example, at the triple junction between the solder, land and
the ratio would result in 1X. This analysis shows that all solder mask). These are common fracture characteristics for
CTBGA84 component LTS legs had characteristic lifetime SAC solder thermal fatigue failures and are consistent with
increases of 1.9X on average in the -15/85 °C profile than in those reported first by Dunford in 2004 [54] and confirmed
the 0/100 °C profile, which is the same amount that the in many previous publications [37, 41, 42, 43, 55, 56, 61, 62].
SAC305 Baseline characteristic lifetime was extended
(1.9X). Hybrid Red Flesh (2.7X), homogeneous Sultan 2 Figure 15 shows backscattered SEM image of two thermal
(2.4X) and homogeneous Red Flesh (1.9X) were all increased cycled solder joints from a CTBGA84 SAC305 baseline
beyond the SAC305 baseline characteristic lifetime ratio, sample, -15/85 °C profile. Crack initiation and propagation is
while hybrid Sultan 2 (1.2X), hybrid Golden Pillow 2 JRP within the bulk solder close to the package side interface.
(1.4X), and hybrid Beserah JRP (1.7X) were all decreased. Mostly partial cracking was observed near the PCB interface.
This aligns with similar results from the 0/100 °C profile
Table 3. CTBGA84 component 1% cumulative failure ratio (results published previously [61]).
comparison of the 0/100 °C ATC profile (results published
previously [61]) and the -15/85 °C ATC profile.
Table 3 shows the CTBGA84 component 1% cumulative
failure ratio comparisons, which were calculated by dividing
the 1% cumulative failure of the -15/85 °C thermal cycling
profile leg by the 1% cumulative failure of the 0/100 °C
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 302

coarsened Bi phase that has accumulated near the
intermetallic (IMC) layer.
Figures 18-19 show failures in homogeneous Red Flesh and
homogeneous Sultan 2 solder joints. Homogeneous solder
joints fail in the strain localized region near the package side.
The cracks likely initiate at an incoherent boundary between
Bi and Sn phases and propagate either along Sn grain
boundaries, along a phase boundary between Bi precipitates
and the Sn matrix, or through a large, coarsened Bi phase that
has accumulated near the intermetallic (IMC) layer. This
aligns with similar results from the 0/100 °C profile (results
published previously [61]).
Figures 18-19 also show voids in the failed CTBGA84
homogeneous solder alloy assemblies. The voiding is located
at adjoining large Bi precipitates or at Bi/Sn interfaces.
Because minimal voiding was detected before thermal
Figure 15. Backscattered SEM images of two thermal cycled
cycling (Figure 4), it is assumed that the voids formed during
solder joints from a CTBGA84 SAC305 baseline sample,
thermal cycling [57]. During thermal cycling, saturated Bi
-15/85 °C ATC profile (electrical failure detected at 15,019
that is in solid solution in the Sn matrix transforms into a
cycles, removed from the chamber at 19,000 cycles).
secondary Bi precipitate. It has been estimated that the
precipitation of Bi causes about a 25% reduction in the
Figures 16 through 21 show thermally cycled solder joints
localized volume [57]. This volume misfit generates an
from the hybrid, homogeneous, and hybrid JRP CTBGA84
elastic strain energy that is proportional to the volume change
samples from the -15/85 °C profile. In general, most hybrid
during the phase transformation of precipitation. In turn, a
test legs exhibit the same basic failure characteristics of the
tensile stress is introduced at the boundary between the Bi
SAC305 baseline, with thermal fatigue cracking through the
precipitate and the Sn matrix. This eventually causes
bulk solder near the package side. However, there is some
separation between the phases resulting in the formation of a
evidence of mixed mode failures, which is a combination of
void [58]. This process is analogous to the cavitation voiding
solder fatigue and interfacial cracking. Mixed mode failures
at boundary triple points in SAC solders that is responsible
are shown in hybrid Red Flesh, -15/85 °C (Figure 16), hybrid
for tertiary creep during thermal cycling [54, 59].
Sultan 2, 0/100 °C (results published previously [61]),
Beserah JRP, -15/85 °C (Figure 20) and Beserah JRP, 0/100
°C (results published previously [61]).
It is noteworthy that hybrid Red Flesh (Figure 16, 40%
weight percent of Bi) shows Bi particles in the package side
region, in the -15/85 °C profile. The predominant fatigue
failure location is at the package side in the unmelted SAC
region. Less fatigue cracking was detected in the Bi-mixed
region of some hybrid and JRP solder joints. Mostly partial
cracking was observed in the Bi rich region near the PCB
interface in some JRP and hybrid solder joints. This is
consistent with Weibull plots for the hybrid and JRP
assemblies that show no evidence of a bimodal distribution
indicative of more than a single solder joint failure
mechanism or crack propagation path. An example of a
thermal fatigue failure in a Bi mixed region is shown in the
lower image of Figure 20 (hybrid Beserah JRP) -15/85 °C
ATC profile. The crack likely initiates at an incoherent Figure 16. Backscattered SEM images of two thermal cycled
boundary between Bi and Sn phases and propagates either solder joints from a CTBGA84 hybrid Red Flesh sample,
along Sn grain boundaries, along a phase boundary between -15/85 °C ATC profile (electrical failure detected at 20,158
Bi precipitates and the Sn matrix, or through a large, cycles, removed from the chamber at 27,908 cycles).
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 303

Figure 17. Backscattered SEM images of two thermal cycled Figure 19. Backscattered SEM images of two thermal cycled
solder joints from a CTBGA84 hybrid Sultan 2 sample,
solder joints from a CTBGA84 homogeneous Sultan 2
-15/85 °C ATC profile (electrical failure detected at 22,617
sample, -15/85 °C ATC profile (electrical failure detected at
cycles, removed from the chamber at 27,908 cycles).
22,513 cycles, removed from the chamber at 24,408 cycles).
Figure 18. Backscattered SEM images of two thermal cycled
solder joints from a CTBGA84 homogeneous Red Flesh
sample, -15/85 °C ATC profile (electrical failure detected at
15,411 cycles, removed from the chamber at 15,500 cycles).
Figure 20. Backscattered SEM images of two thermal cycled
solder joints from a CTBGA84 hybrid Beserah JRP sample,
-15/85 °C ATC profile (electrical failure detected at 23,883
cycles, removed from the chamber at 27,908 cycles).
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 304

From the Weibull 1% cumulative failure analysis of the
CTBGA84 component, when adding 90% confidence
intervals in the -15/85 °C profiles, all LTS legs had
comparable 1% cumulative failure performance except for
hybrid Golden Pillow 2 JRP, which had a very different slope
than the other legs (β=1.1), with first failures starting as early
as 507 cycles. These early 1% cumulative failures indicate a
time zero SMT quality defect (HoP-like solder joints). These
defects are believed to form by the premature gelling of the
resin in the JRP paste before the solder has become molten
and has wet the BGA SAC sphere. Increasing the initial
reflow profile ramp rate to >3°C/sec (from 1-2°C/sec) for the
Golden Pillow 2 leg is one suggested method to eliminate
these defects [22].
In the more aggressive 0/100 °C profile, all CTBGA84
Figure 21. Backscattered SEM images of two thermal cycled component LTS legs had comparable or exceeded the 1%
solder joints from a CTBGA84 hybrid Golden Pillow 2 JRP cumulative failure performance of the SAC305 baseline,
sample, -15/85 °C ATC profile (electrical failure detected at
when adding 90% confidence intervals, except for
13,345 cycles, removed from the chamber at 19,000 cycles).
homogeneous Red Flesh which had a lower 1% cumulative
failure performance (presented in previous publication [61]).
SUMMARY
The thermal fatigue resistance of six Low Temperature
Metallographic cross-sectional failure analysis on the
Solder (LTS) alloys was assessed using a CTBGA84 ball grid
CTBGA84 component, from both ATC profiles, showed that
array test vehicle and accelerated thermal cycling profiles of
fatigue cracking near the package side within the bulk solder
0 to 100 °C (IPC-9701B, TC1) and -15 to 85 °C. The original
was the predominant failure mode. However, some mixed
concern with the accelerated 0/100 °C thermal profile was
mode interfacial/fatigue failures were detected in some of the
that the Bi-Sn might not perform as well with the higher
hybrid test legs. Non-fatigue failures in hybrid solder joints
acceleration provided at an upper temperature extreme of 100
may be related to Bi diffusion into the SAC region during
°C. As 100 °C is close to the onset of the low temperature
thermal cycling, which strengthens the SAC solder. Fatigue
solder melting temperature, it may result in a decrease in the
cracking at the package side in the SAC region is found to
strength of the solder, possibly lowering the characteristic
lifetime. Additionally, most computer products, used by initiate at boundary triple points and propagate in solder
consumers, do not operate continuously at 100 °C. For both material, which is commonly characterized by local
reasons, another profile with a lower upper temperature recrystallization, global recrystallization, crack branching,
extreme was also used for this study. Thus the -15/85 °C and cavitation at boundary triple points [37, 41, 42, 43, 54,
accelerated profile was selected due to homologous 55, 56, 61, 62].
temperature considerations between Sn-Ag-Cu and Bi-Sn
solder and maintaining a similar delta T [100° C] across both A much smaller amount of fatigue cracking was detected in
ATC profiles. the Bi-mixed region of hybrid and JRP solder joints. The
fatigue cracking at the PCB side in the Bi-mixed region
From the Weibull characteristic lifetime analysis of the proceeds typically along phase boundaries, recrystallized Sn
grains, and occasionally by cleavage through Bi precipitates.
CTBGA84 component, all LTS legs in the -15/85 °C profile
had comparable or exceeded the characteristic lifetime
FUTURE WORK
performance of the SAC305 baseline, when adding 90%
At the time of writing this interim paper, two of the -15/85 °C
confidence intervals. In the more aggressive 0/100 °C profile,
profile legs had not yet reached the N63 failure criteria per
all LTS legs had comparable or exceeded the characteristic
IPC-9701B. This experiment will continue running until the
lifetime performance of the SAC305 baseline, when adding
failure criteria is reached. The Weibull information will then
90% confidence intervals, except for hybrid Red Flesh which
be updated at that time.
had a lower characteristic lifetime performance (as presented
in a previous publication [61]).
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 305

ACKNOWLEDGEMENTS [7] Y. Liu and K.N. Tu, “Low melting point solders based on
The iNEMI LTSPD project achievements rely heavily on the Sn, Bi, and In elements,” Materials Today Advances, 1-16, 8,
engagement, great effort and contribution of the whole 100115, 2020.
participating project team members. These members include [8] Fengjiang Wang, Hong Chen, Yiang Huang, Luting Liu,
engineers from the following corporations: Intel, Celestica, and Zhijie Zhang, “Recent progress on the development of
Wistron, IBM, Lenovo, Nokia, HP, Flex, Indium, Senju, Sn-based low-temperature Pb-free solders,” J. Materials
MacDermid Alpha Electronics Solutions, Interflux, Eunow, Science: Materials in Electronics, 30, 3222-3243, 2019.
Shinko Electric Industries, Nihon Superior, Heraeus, Dell, [9] Morgana Ribas, Tom Hunsinger, Traian Cucu,
Keysight, Abbott, Safran, Binghamton University, and Ramakrishna H V, Garian Lim and Mike Murphy, The
Purdue University. The LTSPD Project Team also Printed Circuit Assembler’s Guide to Low-Temperature
acknowledges the in-kind contribution of materials, Soldering, I-Connect007, eBook ISBN: 978-0-9998648-4-
components, and PCBs to our project from ASE, FIT, ITEQ, 5, © 2018 BR Publishing, Inc., Rohnert Park, CA 94927,
Lotes, Molex, Panasonic, Tamura, Tripod, Yincae, Shengyi U.S.A.
Technology and Shengyi Electronics. iNEMI also [10] Hiren R. Kotadia, Philip D. Howes, Samjid H. Mannan,
acknowledges the contributions for accelerated temperature “A review: On the development of low melting temperature
cycling, test monitoring, and analytical support from the Pb-free solders,” Microelectronics Reliability, 54, 1253-
management of Nokia Bell Labs in Murray Hill, NJ and the 1273, 2014.
management of Intel’s CQN Lab in Folsom, CA and Intel’s [11] F. Hua, Z. Mei and J. Glazer, “Eutectic Sn-Bi as an
Failure Analysis Lab in Hillsboro, OR. Alternative as to Pb-Free Solders”, Proceedings of the IEEE
Electronic Components and Technology Conference
REFERENCES (ECTC), 277-283. 1998
[1] Shubhada Sahasrabudhe, Scott Mokler, Mukul Renavikar, [12] NCMS Report 0401RE96, “Lead-Free Solder Project –
Sandeep Sane, Kevin Byrd, Eric Brigham, Owen Jin, Pubudu Final Report”, National Center for Manufacturing Sciences
Goonetilleke, Nilesh Badwe and Satish Parupalli, “Low (NCMS), August 1997.
Temperature Solder – A Breakthrough Technology for [13] K-W. Moon, W.J. Boettinger, U.R. Kattner, C.A.
Surface Mounted Devices,” Proceedings 68th Electronic Handwerker, D-J Lee, “The Effect of Pb Contamination on
Components and Technology Conference, 1455-1464, San the Solidification Behavior of Sn-Bi Solders”, J. Electron.
Diego, CA, May 29-June 1, 2018. Mater., 30(1), 45-52. 2001,
[2] R. Aspandiar, K. Byrd, K.K. Tang, L. Campbell, and S. [14] J. Glazer, “Microstructure and Mechanical Properties of
Mokler, “Investigations of Low Temperature Solders to Pb-Free Solder Alloys for Low-Cost Electronic Assembly" A
Reduce Reflow Temperature, Improve SMT Yields and Review”. J. Electron. Mater., 23(8), 1994, pp. 693-700.
Realize Energy Savings,” Proceedings of the 2015 APEX [15] E. Ferrer, H. Holder, “57Bi-42Sn-1Ag: A Lead Free,
Conference, San Diego, CA, February 2015. Low Temperature Solder for the Electronic Industry,” IPC
[3] Scott Mokler, Raiyo Aspandiar, Kevin Byrd, Olivia Chen, JEDEC 4th International Conference on Lead-Free
Satyajit Walwadkar, Kok Kwan Tang, Mukul Renavikar and Electronic Components and Assemblies, San Jose, CA,
Sandeep Sane, “The Application of Bi-Based Solders for March 22‐25, 2003.
Low Temperature Reflow to Reduce Cost while Improving [16] J. Wang, L. Wen, J. Zhou, and M. Chung, “Mechanical
SMT Yields in Client Computing System, Proceedings of Properties and Joint Reliability Improvement of Sn-Bi
SMTAI 2016, 318-326, Rosemont, IL, September 2016. Alloy,” Proceedings of the IEEE Electronic Components and
[4] Max Hansen, Constitution of Binary Alloys, 2nd edition, Technology Conference (ECTC), 492-496, 2011.
McGraw-Hill, 1175-1177, 1958. [17] O. H. Chen, K. Byrd, S. Mokler, K. K. Tang, and R.
[5] H. Kang, S. H. Rajendran, J. P. Jung, “Low Melting Aspandiar, “Comparison Of The Mechanical Shock/Drop
Temperature “Sn-Bi Solder: Effect of Alloying and Reliability Of Flip Chip BGA (FCBGA) Solder Joints
Nanoparticle Addition on the Microstructural, Thermal, Formed By Soldering With Low Temperature BiSn-Based
Interfacial Bonding, and Mechanical Characteristics.” Metals Resin Reinforced Solder Pastes,” Proceedings of the 2015
11, 364, 2021. International Conference on Soldering and Reliability
[6] Raiyo Aspandiar, Nilesh Badwe, and Kevin Byrd, (ICSR), Toronto, Canada, May 2015.
“Chapter 5: Low Temperature Lead-Free Alloys and Solder [18] O. H. Chen, A. Molina, R. Aspandiar, K. Byrd, S.
Pastes,” in Lead‐free Soldering Process Development and Mokler, and K. K. Tang, “Mechanical Shock and Drop
Reliability, Jasbir Bath, editor, 95-154, John Wiley & Sons, Reliability Evaluation of the BGA Solder Joint Stack-Ups
Inc. Print July 28, 2020, ISBN 9781119482031, online July Formed by Reflow Soldering SAC Solder Balls BGAs With
3, 2020, ISBN 9781119482093. BiSnAg And Resin Reinforced BiSn-Based Solder Pastes,”
Proceedings of the 2015 SMTA International Conference,
215-222, Rosemont, IL, September 2015.
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 306

[19] O. H. Chen, J. Gao, T. C.C. Pan, K. K. Tang, R. Solder Pastes – Part III: Mechanical Shock Tests on POP
Aspandiar, K. Byrd, B. Zhou, S. Mokler, and A. Molina, BGA Assemblies”, Proceedings of the 2018 International
“Solder Joint Reliability on Mixed SAC-BiSn Ball Grid Conference on Electronics Packaging (IECP), Kuwana,
Array Solder Joints Formed with Resin Reinforced Bi-Sn Japan, April, 2018.
Metallurgy Solder Pastes,” Proceedings of the 2016 SMTA [27] M. Ribas, S. Chegudi, A. Kumar, R. Pandher, R. Raut,
International Conference, 216-228, Rosemont, IL, S. Mukherjee, S. Sarkar, and B. Singh, “Development of
September 2016. Low-Temperature Drop Shock Resistant Solder Alloys for
[20] R. Coyle, R. Aspandiar, M. Osterman, C. Johnson, R. Handheld Devices,” Proceedings of the IEEE 15th
Popowich, R. Parker and D. Hillman, “Thermal Cycle Electronics Packaging Technology Conference, 53-57,
Reliability of a Low Ag Ball Grid Array Assembled with Tin Singapore. December 2013.
Bismuth Solder Paste,” Proceedings of 2017 SMTA [28] Chongyang Cai, Jiefeng Xu, Huayan Wang, S.B. Park,
International Conference, 72-83, Rosemont, IL, September “A comparative study of thermal fatigue life of Eutectic Sn-
2017. Bi, Hybrid Sn-Bi/ SAC and SAC solder alloy BGAs,”
[21]https://news.lenovo.com/pressroom/press- Microelectronics Reliability, vol. 119, 2021.
releases/lenovo-announces-breakthrough-innovative-pc- https://doi.org/10.1016/j.microrel.2021.114065.
manufacturing-process/ Lenovo™ Announces Breakthrough, [29] Charmaine Johnson, Richard Coyle, Martin Anselm,
Innovative PC Manufacturing Process. Lenora Clark, Ajitesh Singh Parihar, Richard Popowich,
[22] Haley Fu, Jagadeesh Radhakrishnan, Pubudu Tayler Swanson, Jason Fullerton, and Chen Xu, “Attachment
Goonetilleke, Kei Murayama, Raiyo Aspandiar, Babak Quality and Thermal Fatigue Reliability of a Surface Mount
Arfaei, Kevin Byrd, Antonio Caputo, Jimmy Chen, Qin Chip Resistor Assembled with a Low Temperature Solder,”
Chen, Richard Coyle, Derek Daily, Sophia Feng, Carol Proceedings of SMTAI, 457-464, Rosemont, IL, September
Handwerker, Ralph Lauwaert, Francis Mutuku, Morgana 2019.
Ribas, Murali Sarangapani, Kok Kwan Tang, Kris Troxel, [30] Richard Coyle, Martin Anselm, Faramarz Hadian,
Vasu Vasudevan, Daniel Werkhoven, Greg Wu, Hongwen Sahana Kempaiah, Anto Raj, Richard Popowich, Lenora
Zhang, Wilson Zhen, “iNEMI Project on Process Clark, Jason Fullerton, and Charmaine Johnson, “The Effect
Development of BiSn-based low temperature solder pastes - of Peak Reflow Temperature on Thermal Cycling
Part VII: Mechanical Shock Test and Failure Analysis on Performance and Failure Mode of Hybrid Low Temperature
Mixed SnAgCu-BiSn Solder Joints of FCBGA Solder Joints,” Proceedings of SMTAI 2021, 386-399,
Components,“ Proceedings of the 2020 SMTA International Minneapolis, MN, November 2021.
Virtual Conference, September 2020. [31] Luke Wentlent, James Wilcox, and Michael Meilunas,
[23] M. Ribas, P. Augustine, P. Choudhury, R.R. Rangaraju, “Thermal Cycling Behaviors of Hybrid and Homogeneous
A. Kumar, S. Sarkar, “Low Temperature Soldering: Thermal Low Temperature Solder Interconnects,” Proceedings of
Cycling Reliability Performance,” Proceedings of the 2019 SMTAI 2021, 547-563, Minneapolis, MN, November 2021.
APEX Conference, S05-02, San Diego, CA, February 4-6, [32] Sahana Marur Kempaiah, Martin K Anselm, Richard
2019. Coyle, and Faramarz Hadian, “Thermal Reliability of Mixing
[24] H. Fu, J. Radhakrishnan, M. Ribas, R. Aspandiar, B. Bismuth-Containing Solder Paste with SAC BGAs at Low
Arfaei, K. Byrd, A. Caputo, J. Chen, S. Cheng, Q. Chen, R. Reflow Temperatures - Part II,” Proceedings of SMTAI 2021,
Coyle, D. Daily, S. Feng, P. Goonetilleke, R. Lauwaert, F. 478-485, Minneapolis, MN, November 2021.
Mutuku, M. Sarangapani, K. K. Tang, K. Troxel, D. [33] Andrew Mawer, Mollie Benson, A.R. Nazmus Sakib,
Werkhoven, G. Wu, A. Zhang, W. Zhen, “iNEMI Project on Nihaar Mahatme, Anirban Roy, Paul Ngan, and Catherine
Process Development of BiSn-based low temperature solder Pronga, “Hybrid Assembly and Reliability of Conventional
pastes - Part VI: Mechanical Shock Results of Resin Pb-Free BGAs Using Low Temperature Solder Paste for
Reinforced Mixed SnAgCu-BiSn Solder Joints of FCBGA Temperature Sensitive IC Applications,” Proceedings of
Components”, Proceedings of the 2019 SMTA International SMTAI 2021, 486-494, Minneapolis, MN, November 2021.
Conference, Rosemont, IL, October 2019. [34] Kevin Byrd, Jason Stafford, Prithvi Kotian, Pubudu
[25] Pritha Choudhury, Morgana Ribas, Raghu Raj Goonetilleke, and Brian Franco, “SAC-SnBi Solder Joint
Rangaraju and Siuli Sarkar, “High Reliability Low Failure Location vs. Acceleration Condition,” Proceedings
Temperature Solder Alloys, “ Proceedings of the 2019 SMTA of SMTAI 2021, 366-371, Minneapolis, MN, November
International Conference, Rosemont, IL, October 2019. 2021.
[26] H. Fu, J. Radhakrishnan, M. Ribas, R. Aspandiar, K. [35] Haley Fu, Raiyo Aspandiar, Jimmy Chen, Shunfeng
Byrd, J. Chen, S. Cheng, Q. Chen, R. Coyle, S. Feng, B. Cheng, Qin Chen, Richard Coyle, Sophia Feng, Bill Hardin,
Hardin, M. Krmpotich, S. Mokler, B. Sandy-Smith, K. K. Mark Krmpotich, Scott Mokler, Jagadeesh Radhakrishnan,
Tang, G. Wu, A. Zhang, and W. Zhen, “iNEMI Project on Morgana Ribas, Brook Sandy-Smith, Kok Kwan Tang, Greg
Process Development of BiSn-Based Low Temperature
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 307

Wu, Anny Zhang, Wilson Zhen, “iNEMI Project on Process [43] Richard Coyle, Charmaine Johnson, Dave Hillman,
Development of BiSn-Based Low Temperature Solder Pastes Richard Parker, Michael Osterman, Joe Smetana, Tim
Proceedings of SMTA International, 207-220, September 7 - Pearson, Babak Arfaei, Keith Howell, Stuart Longgood,
21, 2017, Rosemont, IL. Andre Kleyner, Julie Silk, Andre Delhaise, Hongwen Zhang,
[36] Haley Fu, Raiyo Aspandiar, Jimmy Chen, Shunfeng Jie Geng, Ranjit Pandher, Eric Lundeen, “Thermal Cycling
Cheng, Qin Chen, Richard Coyle, Sophia Feng, Bill Hardin, Reliability and Failure Mode of Two Ball Grid Array
Mark Krmpotich, Scott Mokler, Jagadeesh Radhakrishnan, Packages with High Reliability Pb-Free Solder Alloys,”
Morgana Ribas, Brook Sandy-Smith, Kok Kwan Tang, Greg Proceedings of SMTA International, 436-456, September 22-
Wu, Anny Zhang, Wilson Zhen, “iNEMI Project on Process 26, 2019, Rosemont, IL.
Development of BiSn-Based Low Temperature Solder [44] IPC-9701B, “Thermal Cycling Test Method for Fatigue
Pastes: Characterization of Mixed Alloy BGA Solder Joints, Life Characterization of Surface Mount Attachments,” IPC,
Proceedings of Pan Pacific Microelectronics Symposium,” Bannockburn, IL, 2021.
February 5-8, 2018, Hawaii, HI. [45] W.D. McCallister, Materials Science and Engineering:
[37] Richard Coyle, Raiyo Aspandiar, Faramarz Hadian, An Introduction, John Wiley & Sons, 2003, Chap 7.
Sahana Kempaiah, Vasu Vasudevan, Aileen Allen, Anto Raj, [46] L. Coffin, Jr., Met. Eng. Q., Vol 3, p. 15 (1963).
Pubudu Goonetilleke, Dan Burkholder, Morgana Ribas, [47] S. Manson, Thermal Stress and Low-Cycle Fatigue,
Jagadeesh Radhakrishnan, Carol Handwerker, Hongwen McGraw-Hill, New York (1966).
Zhang, Babak Arfaei, Haley Fu, Qin Chen, Derek Daily, [48] K.C. Norris and A. H. Landzberg, “Reliability of
Ralph Lauwaert, Francis Mutuku, Kei Murayama, Murali Controlled Collapse Interconnections,” IBM J. Res. Dev.,
Sarangapani, Daniel Werkhoven, “Interim Thermal Cycling Vol. 13, No. 3, pp. 266-271 (1969).
Report on Hybrid and Homogeneous LTS Solder Joints,” [49] W. Engelmaier, "Fatigue Life of Leadless Chip Carrier
Proceedings of SMTAI 2021, 400-425, Minneapolis, MN, Solder Joints During Power Cycling", IEEE Transactions on
November 2021. Components, Hybrids, and Manufacturing Technology,
[38] Gregory Henshall, Keith Sweatman, Keith Howell, Joe vol.6, no.3, pp. 232-237, September 1983
Smetana and Richard Coyle, Richard Parker, Stephen [50] F. Hadian, M. Genanu, R. Owen, and E. J. Cotts, “The
Tisdale, Fay Hua, Weiping Liu, Robert Healey, Ranjit S. dependence of the microstructure of SnAgCu/SnBiAg mixed
Pandher, Derek Daily, Mark Currie, Jennifer Nguyen, assemblies on reflow temperature,” in Proceedings of SMTA
“iNEMI Lead-Free Alloy Alternatives Project Report: International, 2020, pp. 326–332.
Thermal Fatigue Experiments and Alloy Test Requirements,” [51] M. Genanu, F. Hadian, R. Owen, and E. J. Cotts, “The
Proceedings of SMTAI, 317-324, San Diego CA, 2009. effect of thermal history on the microstructure of
[39] Amkor Technology Datasheets: CABGA DS550T (Rev. SnAgCu/SnBiAg mixed assemblies,” J. Electron. Mater., no.
11/15) and CTBGA DSS550N (Rev. 1/07), Amkor In Press, 2020, doi: https://doi.org/10.1007/s11664-020-
Technology, www.amkor.com, Tempe, AZ. 08474-3.
[40] R. Aspandiar, N. Badwe, K. Byrd, K.K. Tang, L. [52] “ImageJ: Image Processing and Analysis in Java,”
Campbell and S. Mokler, “Investigation of Low Temperature https://imagej.nih.gov/ij/index.html
Solders to Reduce Reflow Temperature, Improve SMT [53] S. A. Belyakov J. Xian, G. Zeng, K. Sweatman, T.
Yields and Realize Energy Savings,” Proceedings of the 2015 Nishimura, T. Akaiwa, C. M. Gourlay., “Precipitation and
APEX Conference, San Diego, CA, S14-03, February 2015. coarsening of bismuth plates in Sn–Ag–Cu–Bi and Sn–Cu–
[41] Richard Coyle, Dave Hillman, Richard Parker, Ni–Bi solder joints,” J. Mater. Sci. Mater. Electron., vol. 30,
Charmaine Johnson, Michael Osterman, Jasbir Bath, Babak [54] S. Dunford, S. Canumalla, and P. Viswanadham,
Arfaei, Andre Delhaise, Keith Howell, Brook Sandy-Smith, “Intermetallic Morphology and Damage Evolution Under
Joe Smetana, Stuart Longgood, “The Effect of Bismuth, Thermomechanical Fatigue of Lead (Pb)-Free Solder
Antimony, or Indium on the Thermal Fatigue of High Interconnections,” Proceedings of Electronic Components
Reliability Pb-Free Solder Alloys,” Proceedings of SMTAI, Technology Conference, 726-736, Las Vegas, NV, June 1-4,
Rosemont, IL, October 2018. 2004.
[42] Richard Coyle, Dave Hillman, Charmaine Johnson, [55] Liang Yin, Luke Wentlent, Linlin Yang, Babak Arfaei,
Richard Parker, Brook Sandy-Smith, Hongwen Zhang, Jie Awni Oasaimeh, and Peter Bargemen, “Recrystallization and
Geng, Michael Osterman, Babak Arfaei, Andre Delhaise, Precipitate Coarsening in Pb-Free Solder Joints During
Keith Howell, Jasbir Bath, Joe Smetana, Stuart Longgood, Thermomechanical Fatigue,” J. Electronic Materials, Vol. 41,
Andre Kleyner, Julie Silk, Ranjit Pandher, Eric Lundeen, and No. 2, 241-252, 2011.
Jerome Noiray “Alloy Composition and Thermal Fatigue of [56] Babak Arfaei, Francis Mutuku, Richard Coyle, Eric
High Reliability Pb-Free Solder Alloys,” Proceedings of Cotts, and Jim Wilcox, “Failure Mechanism and
SMTAI, Rosemont, IL, October 2018. Microstructural Evolution of Pb-free Solder Alloys in
Thermal Cycling Tests: Effect of Solder Composition and Sn
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 308

Grain Morphology,” Proceedings 65th Electronic
Components and Technology Conference, 118-126, 2015.
[57] André Delhaise, “Solid-State Diffusion of Bismuth in
Tin-Rich , Lead-Free Solder Alloys,” A thesis submitted in
conformity with the requirements for the degree of Doctor of
Philosophy, Department of Materials Science & Engineering
University of Toronto, 67, 2018
[58] David A. Porter, Kenneth E. Easterling, and Mohammed
Y. Sherif, Phase Transformations in Metals and Alloys,
Third Edition, 112, CRC Press Taylor, 2009.
[59] J. W. Morris, Jr, J. L. Freer Goldstein, and Z. Mei,
‘‘Microstructural Influences on the Mechanical Properties of
Solder’’, in The Mechanics of Solder Alloy Interconnects,
edited by D. Frear, H. Morgan, S. Burchett, and J. Lau, Van
Nostrand Reinhold, New York, 1994.
[60] L. Wentlent, J. Wilcox, and M. Meilunas, “Reliability
Behavior of Surface Mount Devices Assembled with
Bismuth Bearing Low-Melt Solder Pastes,” Proceedings of
SMTAI Virtual, 442-450, September 28- October 23, 2020.
[61] Richard Coyle, Faramarz Hadian, Raiyo Aspandiar,
Vasu Vasudevan, Aileen Allen, Morgana Ribas, Keith
Howell, Jagadeesh Radhakrishnan, Dan Burkholder, Pubudu
Goonetilleke, Hongwen Zhang, Carol Handwerker, Babak
Arfaei, Qin Chen, Derek Daily, Ralph Lauwaert, Francis
Mutuku, Huaguang Wang, Haley Fu, Kei Murayama, Murali
Sarangapani, and Daniel Werkhoven, “Thermal Cycling
Performance of Hybrid, Homogeneous, and Resin
Reinforced Low Temperature Solder Ball Grid Array
Interconnects,” Proceedings of SMTA International 2022,
461-492, Minneapolis, MN, October 31 – November 3, 2022.
[62] Dan Burkholder, Russ Brown, Raiyo Aspandiar,
Jagadeesh Radhakrishnan, Pubudu Goonetilleke, Yunfei
Wang, Richard Coyle, Faramarz Hadian, Babak Arfaei, Vasu
Vasudevan, Aileen Allen, Keith Howell, Qin Chen, Derek
Daily, Haley Fu, Carol Handwerker, Ralph Lauwaert, Daniel
Werkhoven, Kei Murayama, Hongwen Zhang, Francis
Mutuku, Huaguang Wang, Morgana Ribas, and Murali
Sarangapani, “The Effect of Thermal Cycling Profile on
Thermal Fatigue Performance of a 192-Pin Chip Array BGA
with Hybrid, Homogeneous, and Resin Reinforced Low
Temperature Solder Interconnects,” Proceedings of SMTA
International 2022, 493-528, Minneapolis, MN, October 31
– November 3, 2022.
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 309

APPENDIX A
Experimental Test Vehicle – Component and Test Board Information
Table A-1. BGA package and PCB attributes [37].
Figure A-1. The CABGA192 and CTBGA84 daisy chained components
and pin diagrams with die sizes and locations [37, 39].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 310

Figure A-2. A fully populated, daisy chained PCB and the daisy chained CABGA192 and CTBGA84 components [37].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 311

APPENDIX B
Board Assembly Parameters – Experimental Design
Table B-1. The 7 Experimental Legs for the Temperature Cycling Tests [37].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 312

APPENDIX C
Board Assembly Parameters – Stencil Design and Printed Solder Paste Volume
Figure C-1: Stencil aperture designs for the two components on the Alloy ATC TV board [37].
Figure C-2: Solder Paste Transfer Efficiency for the Solder Pastes used in this study to assemble the Alloy ATC TV board
[37, 61, 62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 313

APPENDIX D
Board Assembly Parameters – Reflow Soldering Profiles
Table D-1. Wt.% Bi, Wt.% Ag, Initial Melting and Liquidus Temperatures of the five solder pastes used in this study [37].
Figure D-1. The Peak Reflow Temperature (C) and Time Above Liquidus (seconds) for the alloys used in this study [37].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 314

Figure D-2. The location of the thermocouples on the Alloy ATC TV board for measurement the Reflow Profiles of various
experimental legs [37, 61, 62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 315

Figure D-3. Reflow Profile for the Raja Kunyit paste used in Leg #1, the SAC Baseline category [37, 61, 62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 316

Figure D-4. Reflow Profile for the Beserah paste used in Leg #2, the JRP Resin category [37, 61, 62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 317

Figure D-5. Reflow Profile for the Golden Pillow 2 paste used in Leg #3, the JRP category [37, 61, 62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 318

Figure D-6. Reflow Profile for the Red Flesh paste used in Leg #4, the Hybrid (Heterogeneous) Ductile BiSn category [37,
61, 62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 319

Figure D-7. Reflow Profile for the Sultan 2 paste used in Leg #5, the Hybrid (Heterogeneous) Ductile BiSn category [37, 61,
62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 320

Figure D-8. Reflow Profile for the Red Flesh paste used in Leg #6, the Homogeneous Ductile BiSn category [37, 61, 62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 321

Figure D-9. Reflow Profile for the Sultan 2 paste used in Leg #7, the Homogeneous Ductile BiSn category [37, 61, 62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 322

APPENDIX E
Board Assembly Parameters – Post Reflow Soldering Daisy Chain Resistances
Figure E-1. Resistances of the Daisy Chains for the two Component Types on the Alloy ATC TV Boards after reflow
soldering for all Legs in this Study [37, 61, 62].
Proceedings of SMTA International, Oct 9 - 12, 2023, Minneapolis, MN, USA. 323
