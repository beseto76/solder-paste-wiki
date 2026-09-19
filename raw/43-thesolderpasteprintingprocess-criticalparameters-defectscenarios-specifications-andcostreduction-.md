The solder paste printing process: critical parameters, defect scenarios, specifications,and cost reduction
Chien-Yi Huang, Yueh-Hsun Lin and Kuo-Ching Ying
Department of Industrial Engineering and Management, National Taipei University of Technology, Taipei, Taiwan, and
Chen-Liang Ku Process Technology Enabling and Materials Characterization Div. Operations, Wistron Corporation, Taipei, Taiwan
Abstract Purpose – The purpose of this paper is to comprehensively explore the effects of critical parameters on solder deposition and to establish a systematic approach for determining guidelines for solder paste inspection (SPI) workstations. Design/methodology/approach – This study explored the effects of process parameters, stencil and printed circuit board designs on solder deposition and identified the major post-reflow defect scenarios. Through the investigation of correlation between the results of SPI analysis and post-reflow defective scenarios, SPI specifications are suggested for minimizing the total cost of poor quality. Findings – The higher the printing pressure the lower the solder deposition. There was a significant difference in solder deposition between the front squeegee and the rear squeegee. Insufficient distance between the stencil aperture and the initial printing location resulted in irregular solder paste and variations in solder deposition. A stencil with a higher area ratio resulted in greater solder deposition and less variation. Stencil apertures parallel to the direction of printing were superior to a 458 vector print. Further, the nominal solder thickness should take into account the thicknesses of the solder mask and the legend ink. There was an offset in the results of SPI measurements between the solder mask defined (SMD) pads and non-SMD pads. The specifications for solder deposition with irregular stencil apertures need to be adjusted. Originality/value – To address the arbitrariness of existing industry practice, this study was a joint effort with a Taiwan-based electronics manufacturing service company. Real data were taken from a mass production environment and inferences were then made based on a statistical analysis.
Keywords Printing process, Stencil, Solder paste inspection, Post-reflow defects, SPI specifications, Cost of poor quality, Solder mask, Printing industry, Solder paste
Paper type Research paper
1. Introduction
Miniaturization and high functionality are critical trends in the
semiconductor packaging industries. Engineering teams
encounter the challenges of increased functional density and
reduced input/output (I/O) spacing (Wang et al., 2007;
Durairaj et al., 2001; Huang et al., 2009). In the printed
circuit assembly process with surface mount technology, solder
paste consisting of solder particles and flux is deposited onto
the printed circuit board (PCB) bonding pads using stencil
printing. The electronic components are then placed onto the
PCB by a pick-and-placement machine. During reflow
soldering, the solder paste melts and solidifies to form reliable
solder joints. Industry reports indicate that approximately 50-
70 per cent of soldering defects are attributable to the solder
paste printing process (Pan et al., 2004; Tsai, 2008; Huang,
2004). Thus, for the desired process yield and reliable
interconnections, variations in the solder paste deposition
should be minimized.
Researchers have investigated the printing performance of
different solder paste materials, PCB pad designs, stencil
aperture designs and printing process parameters (Arra et al.,
2004; Ladani et al., 2008). An and Wu (2010) developed a
print tester that measured the characteristics of the squeegee/
stencil interaction to monitor the printability of solder paste.
Greene and Srihari (2008) determined how fast a selection of
lead-free pastes could be successfully printed. Mannan et al.
(1994) and Pan (2000) reported that stencil aperture design
significantly influenced the ability to achieve appropriate
paste volume. Pan et al. (2004) examined the effects of
aperture size, aperture shape, board finish, stencil thickness,
solder type and print speed. These findings are useful for
understanding the various process issues involved in assembly
yield and the factors that affect it. However, the inferences
made from these studies are based on a limited quantity of
experimental data. Nevertheless, stencil printing still exhibits
sophisticated characteristics owing to the nature of the process
and unavoidable random variations, especially in the mass
production environment. While an excessive amount of solder paste deposition may
cause solder bridging (electrical shorts), insufficient solder
will result in unreliable solder joints or electrical opens.
The current issue and full text archive of this journal is available at
www.emeraldinsight.com/0954-0911.htm
Soldering & Surface Mount Technology
23/4 (2011) 211–223
*q*Emerald Group Publishing Limited [ISSN 0954-0911]
[DOI 10.1108/09540911111169057]
Received: 14 February 2011 Revised: 13 April 2011 Accepted: 29 May 2011
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX8vY48i9tJikRDQVmE7I-Gm2Z-jKODDWvUv0BJn4dDv8DALGea-tvytW_i95IgqY_tagkOu6g4HhJqxVqKA3wLbQPWN3ZDGr859pGGu4An9khCnd3XsEH-tH0QTTgHJKHhAwOI96w=w47-h67-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX9DqgzkSXJpe3FyLkOJcCmQIz8jTig8jfbFZraX8mE4k8RBA0sY4J4pQzuDt4YirPowtTmBiEtEpN2isTssmAc_CkhPvI1jNeiM7CHO3zSBfUkT5qT1EgVmVVXl1Kzwe9r1L5nFfg=w340-h74-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX8GrYxBwLGIJkHO1VppRuLm_Uhxz9zawtYM8tBlPJs1JJKMo3IDm25F5BF6S2dejfDJ5Y3Od35XtGyIvBjWwJ9iosWJc6EQelYSCTJUu9WByyKkH7YvCl4eAQ5dh0hkahfqoOKsBg=w613-h378-v0?authuser=0)

Hence, after the printing process, a solder paste inspection
(SPI) system is generally used to examine the solder paste
deposition (Figure 1) (Huang, 2010). SPI inspection refers to
the three-dimensional (3D) measurement of solder thickness,
area, volume and regularity of the solder deposition through
laser-based scanning technology. The template frame is used
to determine the area of solder deposition (Figure 1). An SPI
system is capable of examining solder deposition to identify
both systematic and random printing errors before boards are
sent for subsequent component placement (Tsai, 2008). After
programming for the locations of the bonding pads on the
PCB, automatic online inspection is carried out. Defective
boards with inappropriate solder printing are screened for
rework (Durairaj et al., 2008; Greene and Srihari, 2008;
Barajas et al., 2008). This continuous, real-time feedback was
expected to improve the process yield. Currently, the inspection criterion for solder thickness used
in the electronics assembly industry is determined
subjectively, with a certain percentage of the stencil
thickness, such as ^70 per cent. A review of the literature
indicates that there is little research on the determination of
reasonable inspection criteria. Huang (2010) defined the
specifications for distinguishing acceptable PCB samples from
defective ones. In his study, the Mahalanobis distance of the
solder thickness from the verification samples was compared
to the threshold. This was to confirm if the model was capable
of differentiating normal/abnormal PCB samples (Huang,
2010). However, while solder printing is only an intermediate
process in electronics assembly, decisive defects occur only
after the reflow soldering. Therefore, an effective
determination of the SPI criterion should be based on the
occurrence of post-reflow defects, defects observed during the
automatic optical inspection (AOI) stage after reflow
soldering.
2. Research objective and methodology
To address the arbitrariness of existing industry practice, this
study was a joint effort with a Taiwan-based electronics
manufacturing service company. Real data were taken from a
mass production environment and inferences were then made
based on a statistical analysis. The objective was to
comprehensively explore the effects of critical parameters on
solder deposition and to establish a systematic approach for
determining guidelines for SPI workstations in electronics
manufacturing environments. This study utilized experimental design to explore the effects
of process parameters, stencil apertures and PCB designs on
solder deposition and to identify the major post-reflow defect
scenarios. The Weibull probability distribution was used to
describe the occurrence of defects. Through the investigation
of correlation between the results of SPI analysis and post-
reflow defective scenarios, the SPI specifications are suggested
by minimizing the total cost of poor quality (CoPQ).
3. The effects of process parameters, stencil and PCB designs on transfer ratio during solder paste deposition
Solder paste printing is complex, with many interactions
between influential factors, and it exhibits nonlinear
characteristics owing to the nature of the process and
unavoidable random variations (Tsai, 2008). This study
investigated the data collected from the production
environment and determined the critical factors that
influenced the solder paste deposition. The transfer ratio of
the solder thickness, the solder area and the solder volume are
defined as the ratio of the stencil features (stencil thickness,
stencil aperture size, stencil aperture volume) to the actual
solder paste deposition (solder paste thickness, solder paste
area, solder volume). The coefficient of variations (CV) is
defined as the standard deviation (of solder paste thickness, area
or volume) divided by its average.
3.1 Printing process parameters
The critical process parameters that influence the printing
quality were investigated. Factors considered include printing
pressure, front/rear squeegee and the distances from the stencil
aperture to the initial printing location and to the board edge.
The deposition of solder paste for 0402 passive components
was measured on a server product in the manufacturing
facility.
Figure 1 Solder paste inspection
Template frame
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX-uTrXGgy6JSja0SzxqnKYYrtN5BuDeYqsMJb20PlVXmdO1mql6RGCEuJs4xzAczx2rMzh-I-ttamNX8uD3Q_a0tCRAX8dIYaJYt0puapVf6L-AooiU0tnzkGJ_bbAv7w2102L0dw=w589-h339-v0?authuser=0)

3.1.1 Printing pressure The thickness (mm) of solder deposition using printing pressures of 7.4 and 8.4 kg was evaluated for pads at six
regions on the board. The results showed that a higher printing pressure resulted in a lower amount of solder deposition with respect to the solder thickness (Table I and
Figure 2). This is because solder paste is scooped away if excessive pressure is applied during printing.
3.1.2 Front/rear squeegee The stencil printing machine used in this study had two squeegees, one for the forward stroke and the other for the reverse stroke. Odd-numbered boards were printed with the
front squeegee and even numbered with the rear squeegee. The solder depositions resulting from the two squeegees (front and rear) were compared. A printing pressure of 8.2 kgwas used.
Table II and Figure 3 show the thickness (mm) of solder depositions at three regions on the boards. The results show that
the amount of solder deposition by the rear squeegee was
significantly larger than from the front squeegee. This
phenomenon also occurred with other models of products
made in the manufacturing facility. Figure 4 shows the
configurations of the fixtures of the front squeegee and the rear
squeegee. It is apparent that the rod applying printing pressure
was not properly aligned on top of the fixture (squeegee) for the
rear squeegee. Therefore, the pressure applied to the rear
squeegee during the printing process was lower than the set print
pressure. In this case, the reverse scooping phenomenon
occurred: a lower printing pressure resulted in a larger amount
of solder deposition due to the absence of scooping.
3.1.3 Distances to the initial printing location The solder depositions from both the front and rear squeegees
were evaluated to investigate the influence of the distances of
the stencil aperture to the initial printing location. The
thickness (mm) of the solder depositions on the two regions
(regions A and B) was measured (Figure 5). As shown in
Table III and Figure 6, a more severe variation in solder
deposition at region B appeared if the front squeegee was
used. By the same token, more severe variations in solder
deposition were observed at region A if the rear squeegee was
used. Region A (region B) was less distant from the initial
print location if the front squeegee (rear squeegee) was used.
This was because during the printing process, the solder paste
was rolling and became smooth and uniform during its travel
in front of the squeegee (Figure 7). The smoothness of the
rolled solder paste depended on how far it travelled on the
stencil. An insufficient distance from the stencil aperture to
the initial printing location resulted in irregular solder paste
and thus more severe variation in solder deposition.
Figure 2 Effects of printing pressure on the solder deposition at various
regions
T he
s ol
de r
de po
si tio
n (m
m )
1 8.4
The printing pressure (kg) at various regions
1 7.4
2 8.4
2 7.4
3 8.4
3 7.4
4 8.4
4 7.4
5 8.4
5 7.4
6 8.4
6 7.4
Regions Pressure
0.21
0.20
0.19
0.18
0.17
0.16
0.15
0.14
0.13
0.12
Table II Solder deposition thickness resulting from the front squeegee and the rear squeegee
Rear squeegee Front squeegee
Average SD Sample size Average SD Sample size
Region 1 0.1349 0.0041 20 0.1302 0.0028 20
Region 2 0.1362 0.0052 18 0.1688 0.0047 18
Region 3 0.1351 0.0041 20 0.1649 0.0065 20
Table I Solder deposit thickness using printing pressures of 7.4 and 8.4 kg
8.4 kg 7.4 kg
Printing
pressure Average SD
Sample
size Average SD
Sample
size
Region 1 0.1361 0.0044 20 0.1423 0.0034 20
Region 2 0.1329 0.0034 20 0.1744 0.0115 20
Region 3 0.1323 0.0035 20 0.1714 0.0055 20
Region 4 0.1351 0.0035 20 0.1743 0.0055 20
Region 5 0.1347 0.0046 28 0.1390 0.0056 28
Region 6 0.1352 0.0033 20 0.1440 0.0043 20
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX9egsEC5QjZpy0p5n1O2TmoIGnb_xcg3POr7Qs4gCYk8CJ8MSK7SiWXztSyndIfqrTcZV-jX1jW4h0ZqzcUzkCys9uO_t6nw4EjzKs9Ra6HEekfZzrnoXpMLzNIxkftzrU9DWssOA=w246-h326-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX_16INp-XHOd7dmpXmukKhrlL6Jfeh6ldq9HKan9dBv8Msm4S2pEDhwucKugGYnVXshFlV3WUz7g5ZKmioSWdN3PeAiG4r605vXw8BNUNpa3xdCM6C14Eb286YmqDUdziNpLmCa=w627-h388-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX_DIB4sDOx_uhJKOWtxg4PJS9OzXeVgjaDXzinMu5VSlOESigd-PaYYlLMsQLYQX6VtgBxOlESmhfJLA3XXHjReBk8rSR08PQ94A55oaEma9wyOH0LGLn-u7y7WGVPiC_dsRv5C=w718-h315-v0?authuser=0)

3.1.4 Distances to the board edge To further assess variation in solder deposition across the
PCB, a total of ten sample boards were printed consecutively.
Odd-numbered boards were printed with the front squeegee,
even-numbered with the rear squeegee. The boards were
433mm in length and 242mm in width. The entire board was
divided into 11 regions of 22mm in width (as shown in
Figure 5). For each region, solder depositions on a total of
30 bonding pads were measured. Figure 8 shows the average
solder deposition (thickness in mm) across the 11 regions for
the ten boards. Results show that the solder thickness
in regions numbers 1 and 11 (near the edge of the board)
were significantly higher than in the other regions. This was
due to a gap between the stencil and the board surface at the
board edge that results from the presence of the fixture that
secures the PCB on the conveyor (as shown in Figure 9).
Figure 4 Configuration of fixtures on the front and rear squeegees
Fixture of the front squeegeeFixture of the
rear squeegee
Rod Rod
Figure 3 The effects of front/rear squeegee on the solder deposition
Region 2
rear squeegee
Region 2
front squeegee
Region 1
rear squeegee
Region 1
front squeegee
Region 3
rear squeegee
Region 3
front squeegee
0.12
0.13
0.14
0.15
0.16
0.17
0.18
So ld
er  th
ic kn
es s
(m m
)
Figure 5 The PCB to be measured for the solder deposition
The initial printing location of front squeegees
The initial printing location of rear squeegees
#11
#1
#10 #9 #8 #7 #6 #5 #4 #3
region
#2
A
B
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX9O7XQVJysA41fMUfrqexN73QTvZpoktsHKClNhqnqrg7k_f52JMmJxTiF4r2DsaQXxXetZ8__yUSzSAfLjG-ssGgJNapgFKi5JU1J5XazGGasZMGRsbibybewcYBauuBUgaLChIw=w190-h62-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX-fFjF3rO9NqiXuIrxK9gr3c33Bi-UvDRMHXPTcpp9YGNFIvfRGCCUoq4NolBFyn7slEHMM69E1kLyeSKGbCQ2DEjfUk8MAatoBlvwntemUZRJC20j0_v1BnN2CXFddH0oG71dv=w648-h404-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX_XC7-CZHgFHk0bR-IAD8CBh6yD1CkOT_9iG9Ob4IVfRCvfkuNy0Pjc0gS4ZSJ0kFO0-C8EknJcfnge7hAFmM00rftUQuuUblhLuVCvte7a5bZlA9N7OXUahucurRHiCIJhAsNdTg=w496-h96-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX8Djn08YmNxnxD_LkTTr9JyT6X1ZBHxbHl_s1ZC8wruiucCjI0CiRvktjXtzBtg-qTJLSLNULCZh0yHXGJr4VWV9Rx48j8UtsCpeCwJY6N_7yi-8wSxZPNbTNXoGS12n_9ezKRL4A=w427-h310-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX8SY9ondBYxjGZxpIxUFTytOl5E7drxY5EfljzEkbmzchrqynGcL2Jp4o-pMq7aB_THWNmY_TUF3gDPHSSQQy24EoVggm0b678UBXYTRuzaw8c9DE1KQwsgQqkCQvboT4Du2VSF=w458-h111-v0?authuser=0)

Consequently, an additional amount of solder was deposited
on the bonding pads at regions near the board edge. Results also show that the solder depositions on the first
and second boards were significantly lower than on the other
boards, because air blisters in the newly supplied solder paste
caused irregularities on the paste surface. Therefore, a test
printing of at least two boards is essential at the beginning of
mass production. In addition, the results again confirmed that the solder
deposition of the rear squeegee (Figure 8, dotted line) was
significantly greater than from the front squeegee (Figure 8,
solid line).
3.2 Stencil design parameters
The stencil design plays an important role in the deposition of
solder paste during the printing process. The occurrence of
stencil thickness variation and influences of aperture features
are investigated in this section.
Figure 6 Effect of distance from the stencil aperture to the initial printing location
0.12
0.13
0.14
0.15
0.16
0.17
0.18
So ld
er  th
ic kn
es s
(m m
)
Region A
front squeegee
Region A
rear squeegee
Region B
front squeegee
Region B
rear squeegee
Figure 7 Solder paste rolling outcomes
**(a) Paste not rolled smoothly (b) Paste rolling smoothly**
Figure 8 Solder depositions across the 11 regions of the sample boards
0.12
0.15
0.18
0.21
The eleven regions of the entire board 1 2 3 4 5 6 7 8 9 10 11
BD1
BD2
BD3
BD4
BD5
BD6
BD7
BD8
BD9
BD10
Figure 9 Gap between the stencil and the board surface at the board edge
**Gap**
**Pad**
Stencil
PCB
**Fixture Fixture**
**Gap Solder paste**
Stencil aperture
Table III The thickness of solder depositions with different distances of the stencil aperture to the initial printing location
Rear squeegee Front squeegee
Average SD Sample size Average SD Sample size
Region A 0.1481 0.0141 16 0.1534 0.0077 16
Region B 0.1383 0.0090 16 0.1549 0.0110 16
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX_3hGXO8vZ19zLiSBkWtoqZF-Nmb1caYvCcgEbjitwef3bHBrUSefIRcbRYoHs4yD_h3FbtgMazIQ1paZD7bVp3aU-stmaivPH_TdIYoUXsfrl3SYq-LXrv4xRVNqHFT0wFaJ9spQ=w468-h345-v0?authuser=0)

3.2.1 Variation in stencil thickness Variation in stencil thickness occurs in the stencil
manufacturing process and results in the variability of solder
deposition. The amount of variation depends on the nominal
(designed) stencil thickness. This study evaluated stencils with
thicknesses of 0.12 and 0.10mm and nine regions in the stencil
samples, each with a size of 15mm £ 15mm, were considered
(Figure 10). Each stencil coupon (region) was measured for its
thickness at three locations through cross-sectional analysis.
While the industry standard indicates that the stencil
manufacturing tolerance is ^0.005mm, the specifications for
the 0.12- and 0.10-mm stencils were in the ranges of 0.115-
0.125 and 0.095-0.105mm, respectively. For the 0.12-mm
stencil, the results showed that three out of the 27 readings
exceeded the specification (Table IV). Out of 27 readings, eight
exceeded the specification for the 0.10-mm stencil. However,
there was no significant difference from a statistical point of
view. In addition, stencil thickness variation can also occur as a
result of wearing during the printing process. Results (from the
0.12-mm stencil) showed that several printing regions (2, 5, 6,
8 and 9) exhibited lower thickness.
3.2.2 Directions of stencil aperture The stencil aperture is typically based on the dimensions of the
pad designs. For rectangular bonding pads (for components
such as quad flat package (QFP) or SOIC), the stencil
apertures are usually either parallel or vertical to the direction
of stencil printing. Nevertheless, a special design may have a 458 vector print. For 458 aperture designs, the squeegee is in contact with the sharp corner of the stencil aperture, which may impact the solder deposition. In this study, stencil apertures (with dimensions of 0.67mm £ 0.60mm) were oriented to 0 and 458 with respect to the direction of printing. The resulting transfer ratios (ratio of solder thickness to the stencil thickness) are shown in Table V and Figure 11. The transfer ratio on bonding pads of 458 printing was significantly less than that of 08 printing. The sharp corner appeared to impede the transfer of solder paste during the printing process.
3.2.3 Aspect ratio and area ratio of stencil aperture design The aspect ratio is defined as the ratio of aperture width to the stencil thickness, while the area ratio is defined as the ratio of aperture area to the area of aperture wall surface. Industry standard IPC 7525 specifies that, for effective printing, the aspect ratio and area ratio of a stencil design should be greater than 1.5 and 0.66, respectively. Practical data of solder transfer ratio using different stencil designs (aspect ratio and area ratio) were collected from the manufacturing line. It should be noted that, in addition to the different stencil designs, data were also taken from various printing process parameter settings. Figure 12 shows that solder transfer ratio (with respect to the area) increased with larger aspect ratio (and area ratio) designs. The CV in solder transfer ratio decreased with larger aspect ratio designs. This is because the solder paste tended to adhere to the stencil aperture wall during the release of the stencil from the board. This scenario was more severe for applications with a smaller aspect ratio (and area ratio). Finally, while the trend showing the correlation between solder transfer ratio and stencil aspect ratio design does exist (Figure 12), the fluctuation of the data is due to the fact that data were collected from various printing process parameter settings as mentioned above.
3.3 PCB design parameters
In this section, the solder mask thickness was measured and the results compared to the industrial standard. Further, the influence of bonding pad definition methods on the SPI measuring result (solder thickness) is explored.
3.3.1 Solder mask thickness The surface of a PCB is typically covered by solder mask and legend ink to prevent solder bridging and to denote the location of components. Typical specifications for solder mask
Figure 10 Regions of the 0.12-mm stencil under evaluation
Regions of printing
Table IV The thicknesses of the stencils at various regions
0.12mm 0.10mm
Location 1 Location 2 Location 3 Location 1 Location 2 Location 3
No.1 0.1214 0.1218 0.1216 0.0950a 0.0910a 0.0938a
No.2b 0.1223 0.1211 0.1223 0.0955 0.0950a 0.0953
No.3 0.1204 0.1205 0.1214 0.0958 0.0941a 0.0938a
No.4 0.1229 0.1225 0.1238 0.0967 0.0970 0.0943a
No.5b 0.1247 0.1205 0.1185 0.0954 0.0952 0.0965
No.6b 0.1162 0.1122a 0.116 0.0967 0.0968 0.0963
No.7 0.1213 0.1215 0.1206 0.0977 0.0965 0.0979
No.8b 0.1185 0.1172 0.1174 0.0972 0.0996 0.0975
No.9b 0.1143a 0.1151 0.1149a 0.0942a 0.0962 0.0965
Notes: aRegions with thickness out of specification; bregions worn-out by the squeegee during the printing process
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX-ElZKY2Ojg1MPfVBmWVVn9_BX-LZDAOvdREX0Id8VhndFVvKHUnQklfyQE0Kg77TkDq5Cx7TWKumIEwrXMoxsMmRBURxFiAOmc52wE-Mj2_CUow4aWyW_I7hJIAtwVndHOGO5O6g=w648-h417-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX9337vhnaEmM-xWLw-gP_R15wwlbxuitRTQ_YF30pWFfVFNvdQemdO-B2wIJFH8RFPK8-aqnY8z61TRbMc4-p4RMq5tC77kzFqWv7p8t2bvoTZdIq-_KWkLLqaiaS1goOzSVK_-3Q=w516-h403-v0?authuser=0)

thickness are in the range of 0.007-0.017mm and the total
thickness of the solder mask and the legend ink should not
exceed 0.035mm. Measurements of 20 PCB samples taken
from the production line all exceeded the 0.035mm
specification and the average was 0.038mm with a standard
deviation of 0.0032mm (Figure 13). This suggests that the
nominal solder thickness during stencil printing was the
thickness of the stencil plus 0.038mm.
3.3.2 Bonding pad definition Twomethods are commonly used to determine the dimensions
of the exposed bonding pads, namely solder mask defined
(SMD) and the non-SMD (NSMD). SMD is when the
solder mask is in contact with the bonding pad, while there
is clearance between the solder mask and bonding pad for
NSMD (Figure 14). In this section, the influence of pad
definitionmethods on the SPImeasurement results is explored.
Figure 14 shows the pad design of a QFP component for
Figure 11 Effect of stencil aperture orientation on the transfer ratio
Rear squeegee
0˚ print 0˚ print45˚ print 45˚ print
Rear squeegee Front squeegee Front squeegee 120
130
140
150
160
T ra
ns fe
r ra
tio  o
f th
ic kn
es s
(% )
Figure 12 Correlation between solder transfer ratio and stencil aspect ratio design
V ar
ia tio
n of
s ol
de r
ar ea
d ep
os iti
on  (
m m
2 )
T ra
ns fe
r ra
tio n
of  a
re a
(% )
0
20
40
60
80
100
120
Area ratio
Aspect ratio
0.1
0.09
0.08
0.07
0.06
0.05
0.04
0.03
0.02
0.01
0 0.98
3.17
1.08
4.00
1.10
4.00
1.16
5.33
1.22
4.42
1.34
6.33
1.49
6.33
2.09
9.50
2.36
7.17
2.39
9.42
Table V The resulting transfer ratios on bonding pads of 0 and 458 printing
Rear squeegee Front squeegee
Average
(%) SD Sample size
Average
(%) SD Sample size
08 print 146.37 0.0836 100 147.61 0.0902 52
458 print 138.51 0.0624 96 137.71 0.0696 52
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX8N7SmwZJstK0wheBkpChF1RYulWy79fAv4-l5nBnZU4QokGYE_SBTHltD-oK9ohNdI0GH7qmF6I04AWdb3DDT_evBLAZXcuMcKlNT4xRq7K9IfnRi9q-iCdrNlgUpgTrYUXefBiA=w403-h304-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX98TT8hajHVOOyeFRyMsn7GaPyiWXjbBVW1Rj0TU_n0jVISZ6IfgM6zv-jXfGSnKOU0pUyyhwZATjukmg8ig1UXFYXLwBLk13X9o5LFXsQYOL1NjKv2k3aGQawH0YtKGPHl9S3kvA=w715-h111-v0?authuser=0)

notebook computers. An SMD pad (bonding pad B) lies between the two NSMD pads (bonding pads A and C). In this case, the actual solder thicknesses are similar among the three pads. However, SPI measurement results showed that solder deposition on the SMD pads was significantly less than on the NSMD pads, by around 0.01mm (Figure 15). The explanation for this result is that the algorithm for theSPI
apparatus was originally designed for measuring solder deposition on NSMD bond pads. A “reference scan” was performed on the bare board (without solder deposition) prior to themeasurement. Figure 16 shows the frequency of different measuring heights during the reference scan. The x-axis values (height) of the first and the second peakswere used to define the heights of the PCB surface (reference plane) and the pad surface, respectively. The solder paste thickness measurement may then begin. The location of the third peak (shown in Figure 16) represents the solder paste height. The solder paste thickness was then determined by subtracting pad height from the solder paste height. For the SMD pads, as mentioned earlier, there was no clearance between the solder mask and the bonding pad. The SPI system thus incorrectly defines the first and the second peaks as the pad height and the solder mask height. The paste thickness was therefore (incorrectly) determined as paste height minus solder mask height (instead of pad height). Thus, an offset occurred in the paste thickness of the SPI measurements between the SMD pads and NSMD pads. The amount of offset is the solder mask thickness minus the pad thickness. Therefore, the SPI specification (nominal solder thickness) for SMD pads should be compensated by the above-mentioned offset.
4. The correlation between the solder deposition and occurrence of post-reflow defects
Commonly seen post-reflow defects include missing components, misaligned components, solder opens, solder shorts and tombstones. Defects that relate to the amount of
solder deposition, solder opens, solder shorts and tombstones
were investigated in this study. The SPI data and corresponding post-reflow defects were analyzed from a total of 37 models across product categories including servers, notebook computers and smart cards. A total of approximately 23,000 PCBs were evaluated. Figures 17 and 18 and Tables VI and VII
show the correlation between the solder volume/area (in mm3/mm2) and the various types of post-reflow defects. The data in the figures are based on individual bonding pads. The upper part of the figures displays the occurrence of the defects and their corresponding solder volume/area. Themiddle
parts of the figures display the distribution of solder volumes/ areas on the bonding pads with location identical to the pads with occurrence of defects. The lower parts of the figures display the distribution of solder volumes/areas including all the
bonding pads of the component type with occurrence of defects. These figures and tables help to show the solder volume/ area of the defective bonding pads relative to that of the rest of the pads on the identical location/component.
4.1 Tombstoning
A tombstone is a defect of a passive component in which one side of the electrode is lifted and is not in contact with the bonding pad. Though solder on one side of the electrode has climbed onto the electrode, the volume of solder on the other side of electrode is insufficient to counteract the lifting of the
component. This can be the result of an excessive difference in the solder volume between the two bonding pads of a passive component. Tombstoneswere found on a total of ten passive components.
Figure 17(a) and (b) shows the difference in solder volume (collected fromSPI) between the two electrodes for a 0603 chip resistor and a LED lamp, respectively. Results show that the defective bonding pads had more significant differences in solder volume (between the two electrodes) compared to all
remaining pads of the components. This indicates that tombstoning is likely to occur when the differences in solder volume reach 0.0102 and 0.02446mm3 for the 0603 chip resistor and LED lamp, respectively.
4.2 Solder opens
Insufficient solder is the primary cause of a solder open. A total of six bonding pads were found to have solder opens. The defective bonding pads (with occurrence of solder opens) did not appear to have lower solder volume than non-defective
pads. Given this, possible causes of solder opens are poor solderability of component electrodes and inadequate lead coplanarity.
4.3 Solder shorts
Solder shorts result from: . excessive solder volume deposition; and/or . increased solder area due to low solder paste viscosity,
causing slumping.
Figure 13 Total thickness of the solder mask and the legend ink
Legend ink
Solder mask 0.038 mm
Copper trace
0'0380
Figure 14 The configuration of SMD and NSMD pads
Pad A (NSMD) Pad B (SMD) Pad C (NSMD) Clearance
Solder paste
PCB
Pad Solder mask
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX-yfILNY-BNW1IeOT1_XV6dkVRG7XjA9BcFcXORHB4UL2mwgLVz69Rg0Acr32Nw1UuMgIvs8DctvYJSwMex6yH-RGyVUkhgkW_Rat8pfQ2NtyQXSkDWHTKdwdR4S-wQ9gIXRz3EzA=w334-h207-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX-qLibvDHfyoaqJxKjSlaogiYBCG3eM7YVksGOxCAyVPrMXhiKZQmiGvBIf9VvEt62RlmFgAihVyLAroQou5rwYidhPUq2V3d9Q4dqybOwYrWg_rWPAtUJfumWlBhVHuUq-dF-25w=w432-h292-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX-75kwnCpuqHOyh5MshXGxCy8xaDN-ht49Yp_lAnsntMsVGh8grynEntkXzH-ENVdWiXdH9n3OiWcmeSuYqLruBsoF12h3HUT0pjK5VJLppyp_C2u18IGqPt6fHqvOyF9VZ-zf3tQ=w533-h473-v0?authuser=0)

In this section, the deposited solder volume and solder area
are investigated. A total of 47 bonding pads were found to
have solder shorts. Figure 18(a) and (b) shows the solder areas (collected from SPI) for 0.4-mm pitch and 0.5-mm
pitch QFP components, respectively. The results show that
the defective bonding pads had larger solder areas compared to all remaining pads of the components. In addition, when
compared to the 0.5-mm pitch QFP components, the solder
area of the 0.4-mm pitch defective QFP components was significantly less than that of the non-defective bonding pads
(Figure 18). This inference is valid from both the solder
volume and solder area perspectives and indicates that solder shorts are more likely to occur with fine pitch components.
5. Research on SPI specifications
The appropriateness of the SPI specifications (with respect to
the solder thickness and solder area) currently used on the
manufacturing shop floor for the 0402 chip components are now assessed and modifications suggested. The capability of accuracy (Ca) (equation (1)) is used as indication of the effectiveness of the specification. Further, a new SPI specification for the 0.4-mm pitch thin small outline package (TSOP) is suggested based on estimation of the CoPQ.
5.1 Adjusting the SPI specifications 5.1.1 Solder thickness specification As mentioned in Section 3.3.1, the presence of the solder mask and the legend ink affects the thickness of the solder deposition. The thickness of solder mask plus legend ink was found to be around 0.038mm (Figure 13). Therefore, the SPI specification should be the stencil thickness þ0.038mm ^70 per cent. The solder depositions on both oval and rectangular bonding pads (of 0402 components) were used to verify the effectiveness of the specification. The stencil used had a thickness of 0.12mm. Results show that the distribution of the solder thickness was well centralized at 0.158mm, which is the sum of stencil thickness (0.12mm) and 0.038mm.
5.1.2 Solder area specification The template frame currently used for the SPI apparatus to determine the area of solder deposition is either circular or rectangular. The rectangular frame is used when the stencil aperture is “irregular” (neither circular nor rectangular). Thus, the area of the rectangular frame is considered as the nominal (target) value of the solder deposition and ^70 per cent as specification tolerance. However, in the real world, the 0402 chip components may have concave or oval pad designs (see Figure 19, which shows the distributions of solder area depositions on concave and oval pads). The distributions of these solder areas are not centralized at the specified target (Figure 19(a) and (b)). Thus, the actual area
Figure 15 SPI measuring results on the SMD pads and the NSMD pads
0.17
0.16
0.15
0.14
0.153023
0.141587
0.151062
0.13 Pad A (NSMD) Pad B (SMD) Pad C (NSMD)
Figure 16 Histogram of SPI measurements
Reference Plane
Many occurrences around this height value - in this case it indicates the substrate height.
The second peak in this histogram is a copper pad. However, the magnitude of  copper and substrate peaks can be reversed.
The location of  this peak represents the paste height. When identifying the reference plane, SE 300 software masks solder paste areas to remove this peak from the histogram.
Offset Paste height
Height
**Source: CyberOptics Corp.**
Fr eq
ue nc
y of
O cc
ur re
nc e
100 µm
80
60
40
20
0 200 µm 300 µm 400 µm
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX8axipoMbCSAA5nnpop9mMsGJJxNEmWI5PFqMDlpDhTUxu_RaZiifdmcxw181NT6suZc6k7pX7ubPenLwnncVyDV34MmqFwnXZsalMj-LRK79xdbCRLTqls2ojGQdU_cBPcf36HVw=w309-h207-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX-iPYtSm375cmlGZGAmYjnOD9tDKKXnH6CzwCR6KNABa3XQ_gJJ4FHWEmht_jP6hdRGzB3bqVldopBEac2vbJhEU2Brah7TMWPO8VwldOfUHGqtiWLttEzK3fCG9cHWI-ke2DJu2A=w307-h207-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX8jhxZ5R8HOsEQ-2bLlEHop8xt2CMfKYUMG8gOFRxgJ7fA_bjIdrwESC3tLeCtqfx1Im8pLvRj7q_8Zrp71o4ZPLVHZrjuJ1l2JqiaazqzARZXQHXLgg1Z6yi6WwPtwcIdEvysO=w498-h139-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX9RCKbBoXzB1noGheotLbGcMOxFCUVjasIN508Vk8Nf1PoQsYPJk7z8fAGkT1iabl-ZQ0ZcHqeMJ1RUvWBDq7uSkYBAOAeVIcjxoSoijmv8U1AFkLeWCMDL0Bpb9EaDEL4XOaGY=w498-h152-v0?authuser=0)

of the stencil aperture should be calculated to define the
appropriate nominal value for the inspection specification
(Figure 19(c) and (d)). As a result of the adjustments for SPI
specifications, the values of Ca were improved from 19.4 to
5.1 and from 50 to 24 per cent for concave and oval pads,
respectively:
Ca ¼ jððUSL þ LSLÞ=2Þ2 m̂j ðUSL 2 LSLÞ=2 ð1Þ
where USL is the upper specification limit, LSL is the lower
specification limit and m̂ is the estimated average.
5.2 Establish SPI specification based on the CoPQ
As mentioned earlier, a total of 47 bonding pads were found
to have solder shorts. The majority of these defective samples
were fine-pitch leaded components. In this section, a TSOP
with 0.4-mm pitch has been used to determine the desired
SPI specification (USL). It is assumed that the cost of
a “false alarm” is $1. A “false alarm” is defined as a non-
defective sample rejected during the SPI stage and washed/
re-printed. This involves manpower and material expenses
Figure 18 Deposition of solder area for different QFP components
With shorts
Without shorts
0.096 0.320 0.392 0.6670.1170.544
Solder area
**(a) 0.4 mm pitch (b) 0.5 mm pitch**
Solder area
Figure 17 Differences in solder volume between the two bonding pads of a passive component
With tombstone The upper part
The middle part
The lower part
0.0000 0.0016 0.0032 0.0048 0.0064 0.0080 Solder volume
0.0096 0.0112
Without tombstone
The upper part
The lower part
0.0000 0.0035 0.0070 0.0105 0.0140 0.0175 0.0210 0.0245
Solder volume
**(a) 0603 chip resistor**
**(b) LED lamp**
With tombstone
Without tombstone
Table VII The solder area for 0.4-mm pitch QFPs and 0.5-mm pitch QFPs
0.4-mm pitch QFP 0.5-mm pitch QFP
Average SD
Sample
size Average SD
Sample
size
Up part 0.2898 0.0269 4 0.4919 0.0242 7
Middle part 0.3038 0.0136 758 0.3782 0.0121 1,526
lower part 0.2843 0.0164 65,268 0.3790 0.0132 17,360
Table VI The difference in solder volume between the two electrodes for 0603 chip resistors and LED lamps
0603 chip resistor LED lamp
Average SD
Sample
size Average SD
Sample
size
Up part 0.0101 – 1 0.0073 0.0101 4
Middle part 0.0057 0.0023 67 – – –
Lower part 0.0038 0.0028 117 0.0058 0.0035 218
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX_qlt3MoXHnJrNvKXcytSEIk5iXWwtIDRqKtJdYzggGAsTXt7YMxm9HNPrEKqONhy4GOLtrAZQLSHjssgzI0w0PAIuNY_qW3DmrHkSHlSVo6_K3D-_pOWQYfqmdz38eyLzUJC7O=w104-h61-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX9sAN9pJpd1XtnB872Y3HnG-RnVb5LVvH30e42YYEEcz8WuVpkDTenROUxuL4n6tIDhHGjW2OdJIkIHJzAC8U50w431DWv1iBXGm6T3W53bin_IKciLAuSYXmwakqdgm5_klKywfg=w103-h60-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX9huD1dq0BR3evtVT9mskFwAGacZe_F_gr7ZFbdFa6O6vBphj45xTdITeGEvUXXhVTZczWp3ub6irjSSai8qwjMyPC3zSkNsIzAjsm7Pdq1wEsHafG7wNZFvaWYR22Tr4oeysv4kg=w104-h61-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX88dyQvatkQhsV4dlsd-CB_ZA9xLpR4XMbni3V5PjJuc9441Hq9Mw0hlnA9QtUcpBwum4TTpyujXbgybSZzu5cDQeNEt-S6WQvtcMGHpfvO5DnOEVLDQlUphyHFnYGUv0gYR_uj_g=w104-h60-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX9K2kxt2MSYOrqaEGQb0YRB0e4skPYHHddRmmC-U7Aqe81P_zu_zF-78h7UUnx9Q0lsfzMDV6rfmw-2mLquuwPZYwlDiWO4Fur1NU-p_U6D9JOOOLjxgm63uQlTSwO2wbVTvWzW=w229-h218-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX_EixtKnTQ1Vd2CTipAtWR-xLeEYkDKWf7nFkmHD6iQ0LTohS1HXFticBUUAeXQjw6X9eYvE6vHi9_KkTwpKDGRgxlia5EV_thHplv2Ksg1cllG44wfVviEaBiW7dzoWMx09dFn=w229-h218-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX8G8HkKOs73ft6gPuRLr6E1YOijxMV5Xa1pj4jZbxU6I9G84RVApOvoFVfn5lVDm_rj6LCzI6bcCtC1CepWQzPHfCHSYpYPrtsN3TvXwXmMTLyo8fePFihRpjEgfgD305REUyIO=w224-h220-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX8SuV6RV3TVFFlAoFs0ai7ehmX2vSmXrnCuTYtBo79trNYSV_ij6WZ_NRslXR2gkDtoXtQylOVNfP3wg3ouOXHl-FACkKyb6pofSN0GvU-x7dYqXIJ1emVj8Lti9QuvScEpObeuQw=w229-h221-v0?authuser=0)

![image](https://lh3.googleusercontent.com/notebooklm/AKYWMX-vF_7nCuDJnJlPlXu4yhCT3yXho4kHwDNPl_boQ3PkPckCBpedgOyIqGvLL-IwoFNJmimd5iRBiWG7SI_Grz2_16qgB502adbkAqHpv6oRKI22mKrrUQrKcWcXuaLyA_yUXs4sIQ=w606-h392-v0?authuser=0)

during the repairing process. It has also been assumed that the
cost of an “escaped” sample is $2. An “escaped” sample is
defined as a sample with excessive solder volume deposition
but not rejected during the SPI stage, in which a solder
short is detected at the AOI stage and therefore needs to be
de-soldered/repaired after the reflow soldering process.
In additional to the above-mentioned repair expenses, the
de-soldering process also involves the risk of damage to the
bonding pad. The USL may then be determined by
minimizing the total cost. Figure 20 shows the distributions of solder volume (in mm3)
depositions on the pads with and without shorts. The amount
of solder deposition follows a normal distribution; the
occurrence of samples with more excessive solder volume
was less frequent. The samples were categorized based on the
solder volume deposition (equation (2)). This helped to show
the correlation between the solder volume and probability of
the occurrence of solder shorts. Table VIII displays the set
boundaries of each class, the number of samples with and
without shorts and the probability of occurrence in defective
parts per million (DPPM). Data from the first three classes
exhibited no shorts and were therefore removed from further
calculation. The remaining data were assumed to follow a
Weibull distribution (equation (3)). The accumulative
probability functions of each class were calculated and used
to determine the parameters of the Weibull distribution, shape
parameter b and scale parameter u. For the data with shorts, b and u were 8.197 and 0.05451,
respectively. For data without shorts, b and u were 7.370 and
0.04856, respectively. The assumption that the data follow a
Weibull distribution was then verified through the K-S
hypothesis test at a confidence level of 0.05. The probabilities
of escapes and false alarms with solder depositions in the
range of 0.035-0.060mm3 were calculated based on the
pre-determined Weibull distribution (Table IX). The total
CoPQ can therefore be determined using equation (4).
Figure 19 Distributions of solder area depositions on (a) and (c) concave and (b) and (d) oval pads before and after adjustments of specification nominal
LSL
0.26 0.39 0.52 0.65 0.78 0.91 1.04 0.076 0.114 0.152 0.190 0.228 0.266 0.304 0.342 0.24 0.36 0.48 0.60 0.72 0.84 0.96 1.08 0.06 0.09 0.12 0.15 0.18 0.21 0.24 0.271.17
Area (mm)ˆ2 Area (mm)ˆ2 Area (mm)ˆ2 Area (mm)ˆ2
**(a) (b) (c) (d)**
USL LSL USLTarget Target LSL LSLUSL USLTarget Target
Figure 20 Distributions of solder volume depositions with and without shorts
With shorts
Without shorts
Solder volume (mm3)
0.030 0.035 0.040 0.045 0.050 0.055 0.060
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
While the cost of escape and the cost of false alarm and the
resulting CoPQ are functions of the USL during the SPI
stage, the desired specification can be established by
minimizing the total CoPQ. As a result, USL of 0.043mm3
is suggested for the 0.4-mm pitch TSOP, corresponding to a
minimum total cost of $0.9317 (Table IX):
Nc ¼ 1þ 3:33 £ log n ð2Þ
where Nc is the number of classes and n is the total number of
solder joints:
f ðxÞ ¼ 12 exp 2 x
u
 b  
ð3Þ
where F(x) is the function of a Weibull distribution, x indicates the amount of solder deposition, u is the scale parameter and b is the shape parameter:
CoPQ ¼ Pe £Ce þ Pf £Cf ð4Þ
where CoPQ is the total CoPQ and Pe and Pf are the probabilities of escape and false alarm, respectively. Ce and Cf
are the costs of escape and false alarm, respectively.
6. Conclusions
First, this study has provided a comprehensive review of critical parameters in the solder paste printing process. The key findings are:
Table IX Probability of escape and false alarm with varying solder deposition and the resulting CoPQ
Solder volume (mm3) Probability of escape Escape cost Probability of false alarm False alarm cost Expected total cost
0.035 0.02615 0.05230 0.91435 0.91435 0.96664
0.036 0.03283 0.06565 0.89565 0.89565 0.96130
0.037 0.04092 0.08184 0.87383 0.87383 0.95568
0.038 0.05066 0.10133 0.84861 0.84861 0.94993
0.039 0.06230 0.12461 0.81972 0.81972 0.94432
0.040 0.07611 0.15222 0.78696 0.78696 0.93919
0.041 0.09237 0.18475 0.75022 0.75022 0.93497
0.042 0.11138 0.22277 0.70947 0.70947 0.93224
0.043 0.13343 0.26686 0.66482 0.66482 0.93168
0.044 0.15879 0.31757 0.61655 0.61655 0.93412
0.045 0.18770 0.37539 0.56512 0.56512 0.94051
0.046 0.22036 0.44071 0.51116 0.51116 0.95187
0.047 0.25688 0.51377 0.45551 0.45551 0.96928
0.048 0.29730 0.59460 0.39919 0.39919 0.99379
0.049 0.34150 0.68300 0.34334 0.34334 1.02635
0.050 0.38923 0.77846 0.28920 0.28920 1.06766
0.051 0.44006 0.88012 0.23797 0.23797 1.11809
0.052 0.49337 0.98675 0.19081 0.19081 1.17756
0.053 0.54837 1.09674 0.14866 0.14866 1.24539
0.054 0.60406 1.20813 0.11218 0.11218 1.32031
0.055 0.65934 1.31869 0.08172 0.08172 1.40041
0.056 0.71300 1.42600 0.05726 0.05726 1.48326
0.057 0.76382 1.52764 0.03844 0.03844 1.56609
0.058 0.81067 1.62135 0.02462 0.02462 1.64597
0.059 0.85260 1.70520 0.01497 0.01497 1.72018
0.060 0.88891 1.77782 0.00860 0.00860 1.78642
Table VIII Number of samples in each class and the DPPM
Class Class midpoint (mm3) Lower boundary (mm3) Upper boundary (mm3) No. w/short No. w/o short Short DPPM W/o short PPM
1 0.035 0.034 0.037 1 277 3,597 996,403
2 0.038 0.037 0.039 0 386 0 1,000,000
3 0.040 0.039 0.042 2 1,464 1,364 998,636
4 0.043 0.042 0.044 0 1,612 0 1,000,000
5 0.045 0.044 0.047 1 2,537 394 999,606
6 0.048 0.047 0.049 2 1,458 1,370 998,630
7 0.050 0.049 0.052 1 1,541 649 999,351
8 0.053 0.052 0.054 1 552 1,808 998,192
9 0.055 0.054 0.057 2 318 6,250 993,750
10 0.058 0.057 0.059 2 62 31,250 968,750
11 0.060 0.059 0.062 0 18 0 1,000,000
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
. the higher the printing pressure, the more solder paste is scooped away, leading to lower solder deposition;
. there is a significant difference in solder deposition between the front squeegee and the rear squeegee due to the configurations of the fixtures;
. insufficient distance between the stencil aperture and the initial printing location results in irregular solder paste and variation in solder deposition;
. a stencil with a higher area ratio results in greater solder deposition and less variation; and
. stencil apertures parallel to the direction of printing are superior to a 458 vector print.
Second, the correlation between the results of SPI analysis and post-reflow defective scenarios has been examined. The majority of tombstones and opens observed in this case study was not due to inappropriate solder volume. Shorts were found to indeed relate to excessive solder deposition. In this study, shorts accounted for 70 per cent of all defects. This observation is consistent with the literature, where approximately 60-70 per cent of soldering defects are attributed to the solder paste printing process. Finally, SPI specifications are suggested. Considering the
thicknesses of the solder mask and the legend ink, the nominal solder thickness should be the stencil thickness þ0.038mm. Further, there is an offset in the results of SPI measurements between the SMD pads and NSMD pads. The nominal solder thickness of SPI specifications should take this offset into consideration. In addition, due to the limitation of template frames used for the SPI apparatus, the specifications for solder deposition with irregular stencil apertures need to be adjusted. Lastly, considering the cost of an escaped sample, the cost of a false alarm and the corresponding probabilities of occurrence, the USL has been established by minimizing the total cost.
References
An, B. and Wu, Y.P. (2010), “Evaluating the printability of solder paste from paste roll characteristics”, Eleventh International Conference on Electronic Packaging Technology and High Density Packaging, Shanghai, pp. 1186-9.
Arra, M., Geiger, D., Shangguan, D. and Sjoberg, J. (2004), “A study of SMT assembly processes for fine pitch CSP packages”, Soldering & Surface Mount Technology, Vol. 16 No. 3, pp. 16-21.
Barajas, L., Egerstedt, M., Kamen, E. and Goldstein, A. (2008), “Stencil printing process modeling and control using statistical neural networks”, IEEE Transaction on Electronics Packaging Manufacturing, Vol. 31 No. 1, pp. 9-18.
Durairaj, R., Mallik, S. and Ekere, N.N. (2008), “Solder paste characterisation: towards the development of quality control (QC) tool”, Soldering & Surface Mount Technology, Vol. 20 No. 3, pp. 34-40.
Durairaj, R., Nguty, T.A. and Ekere, N.N. (2001), “Critical factors affecting paste flow during the stencil printing of solder paste”, Soldering & Surface Mount Technology, Vol. 13 No. 2, pp. 30-4.
Greene, C.M. and Srihari, K. (2008), “A procedure for determining the high-speed stencil printing performance of
solder pastes in an electronic service provider’s environment”,
Soldering&SurfaceMountTechnology,Vol.20No.3,pp.26-33. Huang, C.Y. (2004), “The reliability assessment of flip chip
component”, Microelectronics International, Vol. 21 No. 2,
pp. 10-15. Huang, C.Y. (2010), “Reducing solder paste inspection in
surface mount assembly through Mahalanobis-Taguchi
analysis”, IEEE Transactions on Electronics Packaging
Manufacturing, Vol. 33 No. 4, pp. 265-74. Huang, C.Y., Li, M.S., Ku, J.L. and Hsieh, H.C. (2009),
“Chemical characterization of failures and process materials
for microelectronics assembly”, Microelectronics
International, Vol. 26 No. 3, pp. 41-8. Ladani, L., Dasgupta, A., Cardoso, I. and Monlevade, E.
(2008), “Effect of selected process parameters on durability
and defects in surface-mount assemblies for portable
electronics”, IEEE Transaction on Electronics Packaging
Manufacturing, Vol. 31 No. 1, pp. 51-60. Mannan, S., Ekere, N., Ismail, I. and Lo, E. (1994),
“Squeegee deformation study in the stencil printing of
solder pastes”, IEEE Transactions on Component, Hybrids,
and Manufacturing Technology, Vol. 17 No. 3, pp. 470-5. Pan, J. (2000), “Modeling and process optimization of solder
paste stencil printing for fine pitch surface mount assembly”,
PhD dissertation, Lehigh University, Bethlehem, PA. Pan, J., Tonkay, G.L., Storer, R.H., Sallade, R.M. and
Leandri, D.J. (2004), “Critical variables of solder paste
stencil printing for micro BGA and fine-pitch QFP”,
IEEE Transactions on Electronics Packaging Manufacturing,
Vol. 27 No. 2, pp. 125-32. Tsai, T.N. (2008), “Modeling and optimization of stencil
printing operations: a comparison study”, Computers &
Industrial Engineering, Vol. 54, pp. 374-89. Wang, Y., Olorunyomi, M., Dahlberg, M. and Djurovic, M.
(2007), “Process and pad design optimization for 01005
passive component surface mount assembly”, Soldering &
Surface Mount Technology, Vol. 19 No. 1, pp. 34-44.
About the authors
Chien-Yi Huang received the PhD degree from the State
University of New York, Binghamton. His research
focuses on process optimization and electronics reliability.
Chien-Yi Huang is the corresponding author and can be
contacted at: jayhuang@ntut.edu.tw
Yueh-Hsun Lin is currently a doctoral student at National
Taipei University of Technology, Taiwan. His research focuses
on process optimization and electronics reliability.
Kuo-Ching Ying received the PhD degree from the National
Taiwan University of Science and Technology. His research
focuses on production planning and scheduling.
Chen-Liang Ku is a Manager at Wistron Corp. responsible
for new process technology enabling.
The solder paste printing process
Chien-Yi Huang, Yueh-Hsun Lin, Kuo-Ching Ying and Chen-Liang Ku
Soldering & Surface Mount Technology
Volume 23 · Number 4 · 2011 · 211–223
To purchase reprints of this article please e-mail: reprints@emeraldinsight.com
Or visit our web site for further details: www.emeraldinsight.com/reprints