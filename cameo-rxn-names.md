**Synopsis:** List the reaction names in a model, with Cameo.

**Usage:** `python astools.py cameo-rxn-names [option]`

where `[option]` can be 

* `model`: Model acceptable by Cameo (see http://cameo.bio/02-import-models.html).

**For example:** 
```
python astools.py cameo-rxn-names --model=iJO1366
```

**Working example:**
```
D:\Dropbox\MyProjects\astoolkit>python astools.py cameo-rxn-names --model=iJO1366
C:\Users\mauri\.conda\envs\py37\lib\site-packages\cameo\visualization\plotting\__init__.py:52 UserWarning: Cannot import any plotting library. Please install one of 'plotly', 'bokeh' or 'ggplot' if you want to use any plotting function.

This operation uses Cameo (https://github.com/biosustain/cameo). If you used it in your study, please cite: Cardoso, J.G., Jensen, K., Lieven, C., Lærke Hansen, A.S., Galkina, S., Beber, M., Ozdemir, E., Herrgård, M.J., Redestig, H. and Sonnenschein, N., 2018. Cameo: a Python library for computer aided metabolic engineering and optimization of cell factories. ACS synthetic biology, 7(4), pp.1163-1166.


Load model: iJO1366

Number : Reaction ID : Upper Bound : Lower Bound : Reaction Name
1 : EX_cm_e : 1000.0 : 0.0 : Chloramphenicol exchange
2 : EX_cmp_e : 1000.0 : 0.0 : CMP exchange
3 : EX_co2_e : 1000.0 : -1000.0 : CO2 exchange
4 : EX_cobalt2_e : 1000.0 : -1000.0 : Co2+ exchange
5 : DM_4crsol_c : 1000.0 : 0.0 : Sink needed to allow p-Cresol to leave system
6 : DM_5drib_c : 1000.0 : 0.0 : Sink needed to allow 5'-deoxyribose to leave system
7 : DM_aacald_c : 1000.0 : 0.0 : Sink needed to allow aminoacetaldehyde to leave system
8 : DM_amob_c : 1000.0 : 0.0 : Sink needed to allow S-Adenosyl-4-methylthio-2-oxobutanoate to leave system
9 : DM_mththf_c : 1000.0 : 0.0 : Sink needed to allow (2R,4S)-2-methyl-2,3,3,4-tetrahydroxytetrahydrofuran to leave system
10 : EX_colipa_e : 1000.0 : 0.0 : Core oligosaccharide lipid A exchange
11 : DM_oxam_c : 1000.0 : 0.0 : Sink needed to allow oxamate to leave system
12 : EX_glc__D_e : 1000.0 : -10.0 : D-Glucose exchange
13 : EX_glcn_e : 1000.0 : 0.0 : D-Gluconate exchange
14 : BIOMASS_Ec_iJO1366_WT_53p95M : 1000.0 : 0.0 : E. coli biomass objective function (iJO1366) - WT - with 53.95 GAM estimate
15 : EX_glcr_e : 1000.0 : 0.0 : D-Glucarate exchange
16 : EX_colipap_e : 1000.0 : 0.0 : Core oligosaccharide lipid A diphosphate exchange
17 : EX_glcur_e : 1000.0 : 0.0 : D-Glucuronate exchange
18 : EX_glcur1p_e : 1000.0 : 0.0 : D-Glucuronate 1-phosphate exchange
19 : BIOMASS_Ec_iJO1366_core_53p95M : 1000.0 : 0.0 : E. coli biomass objective function (iJO1366) - core - with 53.95 GAM estimate
20 : EX_12ppd__R_e : 1000.0 : 0.0 : (R)-Propane-1,2-diol exchange
21 : EX_gln__L_e : 1000.0 : 0.0 : L-Glutamine exchange
22 : EX_cpgn_e : 1000.0 : 0.0 : Coprogen exchange
23 : EX_glu__L_e : 1000.0 : 0.0 : L-Glutamate exchange
24 : EX_gly_e : 1000.0 : 0.0 : Glycine exchange
25 : EX_glyald_e : 1000.0 : 0.0 : D-Glyceraldehyde exchange
26 : EX_glyb_e : 1000.0 : 0.0 : Glycine betaine exchange
27 : EX_glyc_e : 1000.0 : 0.0 : Glycerol exchange
28 : EX_12ppd__S_e : 1000.0 : 0.0 : (S)-Propane-1,2-diol exchange
29 : EX_14glucan_e : 1000.0 : 0.0 : 1,4-alpha-D-glucan exchange
30 : EX_cpgn_un_e : 1000.0 : 0.0 : Coprogen unloaded (no Fe(III)) exchange
31 : EX_15dap_e : 1000.0 : 0.0 : 1,5-Diaminopentane exchange
32 : EX_glyc__R_e : 1000.0 : 0.0 : (R)-Glycerate exchange
33 : EX_glyc2p_e : 1000.0 : 0.0 : Glycerol 2-phosphate exchange
34 : EX_23camp_e : 1000.0 : 0.0 : 2',3'-Cyclic AMP exchange
35 : EX_23ccmp_e : 1000.0 : 0.0 : 2',3'-Cyclic CMP exchange
36 : EX_23cgmp_e : 1000.0 : 0.0 : 2',3'-Cyclic GMP exchange
37 : EX_23cump_e : 1000.0 : 0.0 : 2',3'-Cyclic UMP exchange
38 : EX_23dappa_e : 1000.0 : 0.0 : 2,3-diaminopropionate exchange
39 : EX_26dap__M_e : 1000.0 : 0.0 : Meso-2,6-Diaminoheptanedioate exchange
40 : EX_glyc3p_e : 1000.0 : 0.0 : Glycerol 3-phosphate exchange
41 : EX_glyclt_e : 1000.0 : 0.0 : Glycolate exchange
42 : EX_gmp_e : 1000.0 : 0.0 : GMP exchange
43 : EX_gsn_e : 1000.0 : 0.0 : Guanosine exchange
44 : EX_gthox_e : 1000.0 : 0.0 : Oxidized glutathione exchange
45 : EX_gthrd_e : 1000.0 : 0.0 : Reduced glutathione exchange
46 : EX_gtp_e : 1000.0 : 0.0 : GTP exchange
47 : EX_gua_e : 1000.0 : 0.0 : Guanine exchange
48 : EX_h_e : 1000.0 : -1000.0 : H+ exchange
49 : EX_h2_e : 1000.0 : 0.0 : H2 exchange
50 : EX_h2o_e : 1000.0 : -1000.0 : H2O exchange
51 : EX_h2o2_e : 1000.0 : 0.0 : Hydrogen peroxide exchange
52 : EX_h2s_e : 1000.0 : 0.0 : Hydrogen sulfide exchange
53 : EX_hacolipa_e : 1000.0 : 0.0 : Hepta-acylated core oligosaccharide lipid A (E. coli) exchange
54 : EX_halipa_e : 1000.0 : 0.0 : Hepta-acylated KDO(2)-lipid (A) exchange
55 : EX_hdca_e : 1000.0 : 0.0 : Hexadecanoate (n-C16:0) exchange
56 : EX_hdcea_e : 1000.0 : 0.0 : Hexadecenoate (n-C16:1) exchange
57 : EX_hg2_e : 1000.0 : 0.0 : Hg2+ exchange
58 : EX_his__L_e : 1000.0 : 0.0 : L-Histidine exchange
59 : EX_2ddglcn_e : 1000.0 : 0.0 : 2-Dehydro-3-deoxy-D-gluconate exchange
60 : EX_34dhpac_e : 1000.0 : 0.0 : 3,4-Dihydroxyphenylacetaldehyde exchange
61 : EX_3amp_e : 1000.0 : 0.0 : 3'-AMP exchange
62 : EX_3cmp_e : 1000.0 : 0.0 : 3'-cmp exchange
63 : EX_3gmp_e : 1000.0 : 0.0 : 3'-GMP exchange
64 : EX_3hcinnm_e : 1000.0 : 0.0 : 3-hydroxycinnamic acid exchange
65 : EX_3hpp_e : 1000.0 : 0.0 : 3-Hydroxypropanoate exchange
66 : EX_3hpppn_e : 1000.0 : 0.0 : 3-(3-hydroxy-phenyl)propionate exchange
67 : EX_hom__L_e : 1000.0 : 0.0 : L-Homoserine exchange
68 : EX_hxa_e : 1000.0 : 0.0 : Hexanoate (n-C6:0) exchange
69 : EX_hxan_e : 1000.0 : 0.0 : Hypoxanthine exchange
70 : EX_idon__L_e : 1000.0 : 0.0 : L-Idonate exchange
71 : EX_3ump_e : 1000.0 : 0.0 : 3'-UMP exchange
72 : EX_4abut_e : 1000.0 : 0.0 : 4-Aminobutanoate exchange
73 : EX_4hoxpacd_e : 1000.0 : 0.0 : 4-Hydroxyphenylacetaldehyde exchange
74 : EX_5dglcn_e : 1000.0 : 0.0 : 5-Dehydro-D-gluconate exchange
75 : EX_5mtr_e : 1000.0 : 0.0 : 5-Methylthio-D-ribose exchange
76 : EX_LalaDglu_e : 1000.0 : 0.0 : L-alanine-D-glutamate exchange
77 : EX_ile__L_e : 1000.0 : 0.0 : L-Isoleucine exchange
78 : EX_imp_e : 1000.0 : 0.0 : IMP exchange
79 : EX_indole_e : 1000.0 : 0.0 : Indole exchange
80 : EX_inost_e : 1000.0 : 0.0 : Myo-Inositol exchange
81 : EX_ins_e : 1000.0 : 0.0 : Inosine exchange
82 : EX_isetac_e : 1000.0 : 0.0 : Isethionic acid exchange
83 : EX_k_e : 1000.0 : -1000.0 : K+ exchange
84 : EX_LalaDgluMdap_e : 1000.0 : 0.0 : L-alanine-D-glutamate-meso-2,6-diaminoheptanedioate exchange
85 : EX_LalaDgluMdapDala_e : 1000.0 : 0.0 : L-alanine-D-glutamate-meso-2,6-diaminoheptanedioate-D-alanine exchange
86 : EX_LalaLglu_e : 1000.0 : 0.0 : L-alanine-L-glutamate exchange
87 : EX_kdo2lipid4_e : 1000.0 : 0.0 : KDO(2)-lipid IV(A) exchange
88 : EX_ac_e : 1000.0 : 0.0 : Acetate exchange
89 : EX_crn_e : 1000.0 : 0.0 : L-Carnitine exchange
90 : EX_acac_e : 1000.0 : 0.0 : Acetoacetate exchange
91 : EX_acald_e : 1000.0 : 0.0 : Acetaldehyde exchange
92 : EX_lac__D_e : 1000.0 : 0.0 : D-lactate exchange
93 : EX_lac__L_e : 1000.0 : 0.0 : L-Lactate exchange
94 : EX_crn__D_e : 1000.0 : 0.0 : D-carnitine exchange
95 : EX_lcts_e : 1000.0 : 0.0 : Lactose exchange
96 : EX_acgal_e : 1000.0 : 0.0 : N-Acetyl-D-galactosamine exchange
97 : EX_acgal1p_e : 1000.0 : 0.0 : N-Acetyl-D-galactosamine 1-phosphate exchange
98 : EX_acgam_e : 1000.0 : 0.0 : N-Acetyl-D-glucosamine exchange
99 : EX_leu__L_e : 1000.0 : 0.0 : L-Leucine exchange
100 : EX_csn_e : 1000.0 : 0.0 : Cytosine exchange
101 : EX_acgam1p_e : 1000.0 : 0.0 : N-Acetyl-D-glucosamine 1-phosphate exchange
102 : EX_acmana_e : 1000.0 : 0.0 : N-Acetyl-D-mannosamine exchange
103 : EX_acmum_e : 1000.0 : 0.0 : N-Acetylmuramate exchange
104 : EX_lipa_e : 1000.0 : 0.0 : KDO(2)-lipid (A) exchange
105 : EX_cu_e : 1000.0 : 0.0 : Cu+ exchange
106 : EX_lipa_cold_e : 1000.0 : 0.0 : Cold adapted KDO(2)-lipid (A) exchange
107 : EX_acnam_e : 1000.0 : 0.0 : N-Acetylneuraminate exchange
108 : EX_acolipa_e : 1000.0 : 0.0 : 4-Amino-4-deoxy-L-arabinose modified core oligosaccharide lipid A exchange
109 : EX_cu2_e : 1000.0 : -1000.0 : Cu2+ exchange
110 : EX_acser_e : 1000.0 : 0.0 : O-Acetyl-L-serine exchange
111 : EX_ade_e : 1000.0 : 0.0 : Adenine exchange
112 : EX_adn_e : 1000.0 : 0.0 : Adenosine exchange
113 : EX_adocbl_e : 1000.0 : 0.0 : Adenosylcobalamin exchange
114 : EX_ag_e : 1000.0 : 0.0 : Silver exchange
115 : EX_lipoate_e : 1000.0 : 0.0 : Lipoate exchange
116 : EX_lys__L_e : 1000.0 : 0.0 : L-Lysine exchange
117 : EX_lyx__L_e : 1000.0 : 0.0 : L-Lyxose exchange
118 : EX_mal__D_e : 1000.0 : 0.0 : D-Malate exchange
119 : EX_agm_e : 1000.0 : 0.0 : Agmatine exchange
120 : EX_akg_e : 1000.0 : 0.0 : 2-Oxoglutarate exchange
121 : EX_cyan_e : 1000.0 : 0.0 : Hydrogen cyanide exchange
122 : EX_ala_B_e : 1000.0 : 0.0 : Beta-Alanine exchange
123 : EX_ala__D_e : 1000.0 : 0.0 : D-Alanine exchange
124 : EX_ala__L_e : 1000.0 : 0.0 : L-Alanine exchange
125 : EX_alaala_e : 1000.0 : 0.0 : D-Alanyl-D-alanine exchange
126 : EX_all__D_e : 1000.0 : 0.0 : D-Allose exchange
127 : EX_alltn_e : 1000.0 : 0.0 : Allantoin exchange
128 : EX_amp_e : 1000.0 : 0.0 : AMP exchange
129 : EX_anhgm_e : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramic acid exchange
130 : EX_arab__L_e : 1000.0 : 0.0 : L-Arabinose exchange
131 : EX_mal__L_e : 1000.0 : 0.0 : L-Malate exchange
132 : EX_malt_e : 1000.0 : 0.0 : Maltose exchange
133 : EX_malthx_e : 1000.0 : 0.0 : Maltohexaose exchange
134 : EX_maltpt_e : 1000.0 : 0.0 : Maltopentaose exchange
135 : EX_malttr_e : 1000.0 : 0.0 : Maltotriose exchange
136 : EX_maltttr_e : 1000.0 : 0.0 : Maltotetraose exchange
137 : EX_man_e : 1000.0 : 0.0 : D-Mannose exchange
138 : EX_cynt_e : 1000.0 : 0.0 : Cyanate exchange
139 : EX_man6p_e : 1000.0 : 0.0 : D-Mannose 6-phosphate exchange
140 : EX_manglyc_e : 1000.0 : 0.0 : 2(alpha-D-Mannosyl)-D-glycerate exchange
141 : EX_melib_e : 1000.0 : 0.0 : Melibiose exchange
142 : EX_cys__D_e : 1000.0 : 0.0 : D-Cysteine exchange
143 : EX_meoh_e : 1000.0 : 0.0 : Methanol exchange
144 : EX_met__D_e : 1000.0 : 0.0 : D-Methionine exchange
145 : EX_arbt_e : 1000.0 : 0.0 : Arbutin exchange
146 : EX_arbtn_e : 1000.0 : 0.0 : Aerobactin minus Fe3 exchange
147 : EX_arbtn_fe3_e : 1000.0 : 0.0 : Aerobactin exchange
148 : EX_met__L_e : 1000.0 : 0.0 : L-Methionine exchange
149 : EX_cys__L_e : 1000.0 : 0.0 : L-Cysteine exchange
150 : EX_metsox_R__L_e : 1000.0 : 0.0 : L-methionine-R-sulfoxide exchange
151 : EX_metsox_S__L_e : 1000.0 : 0.0 : L-Methionine S-oxide exchange
152 : EX_mg2_e : 1000.0 : -1000.0 : Mg exchange
153 : EX_mincyc_e : 1000.0 : 0.0 : Minocycline exchange
154 : EX_minohp_e : 1000.0 : 0.0 : Myo-Inositol hexakisphosphate exchange
155 : EX_mmet_e : 1000.0 : 0.0 : S-Methyl-L-methionine exchange
156 : EX_arg__L_e : 1000.0 : 0.0 : L-Arginine exchange
157 : EX_ascb__L_e : 1000.0 : 0.0 : L-Ascorbate exchange
158 : EX_asn__L_e : 1000.0 : 0.0 : L-Asparagine exchange
159 : EX_aso3_e : 1000.0 : 0.0 : Arsenite exchange
160 : EX_asp__L_e : 1000.0 : 0.0 : L-Aspartate exchange
161 : EX_btn_e : 1000.0 : 0.0 : Biotin exchange
162 : EX_but_e : 1000.0 : 0.0 : Butyrate (n-C4:0) exchange
163 : EX_mn2_e : 1000.0 : -1000.0 : Mn2+ exchange
164 : EX_mnl_e : 1000.0 : 0.0 : D-Mannitol exchange
165 : EX_mobd_e : 1000.0 : -1000.0 : Molybdate exchange
166 : EX_mso3_e : 1000.0 : 0.0 : Methanesulfonate exchange
167 : EX_n2o_e : 1000.0 : 0.0 : Nitrous oxide exchange
168 : EX_na1_e : 1000.0 : -1000.0 : Sodium exchange
169 : EX_nac_e : 1000.0 : 0.0 : Nicotinate exchange
170 : EX_nh4_e : 1000.0 : -1000.0 : Ammonia exchange
171 : EX_butso3_e : 1000.0 : 0.0 : Butanesulfonate exchange
172 : EX_ca2_e : 1000.0 : -1000.0 : Calcium exchange
173 : EX_cbi_e : 1000.0 : 0.0 : Cobinamide exchange
174 : EX_cytd_e : 1000.0 : 0.0 : Cytidine exchange
175 : EX_cbl1_e : 1000.0 : -0.01 : Cob(I)alamin exchange
176 : EX_cd2_e : 1000.0 : 0.0 : Cadmium exchange
177 : EX_cgly_e : 1000.0 : 0.0 : Cys-Gly exchange
178 : EX_ni2_e : 1000.0 : -1000.0 : Ni2+ exchange
179 : EX_nmn_e : 1000.0 : 0.0 : NMN exchange
180 : EX_no_e : 1000.0 : 0.0 : Nitric oxide exchange
181 : EX_no2_e : 1000.0 : 0.0 : Nitrite exchange
182 : EX_no3_e : 1000.0 : 0.0 : Nitrate exchange
183 : EX_novbcn_e : 1000.0 : 0.0 : Novobiocin exchange
184 : EX_o16a4colipa_e : 1000.0 : 0.0 : (O16 antigen)x4 core oligosaccharide lipid A exchange
185 : EX_o2_e : 1000.0 : -1000.0 : O2 exchange
186 : EX_o2s_e : 1000.0 : 0.0 : Superoxide anion exchange
187 : EX_ocdca_e : 1000.0 : 0.0 : Octadecanoate (n-C18:0) exchange
188 : EX_ocdcea_e : 1000.0 : 0.0 : Octadecenoate (n-C18:1) exchange
189 : EX_octa_e : 1000.0 : 0.0 : Octanoate (n-C8:0) exchange
190 : EX_orn_e : 1000.0 : 0.0 : Ornithine exchange
191 : EX_orot_e : 1000.0 : 0.0 : Orotate exchange
192 : EX_pacald_e : 1000.0 : 0.0 : Phenylacetaldehyde exchange
193 : EX_peamn_e : 1000.0 : 0.0 : Phenethylamine exchange
194 : EX_phe__L_e : 1000.0 : 0.0 : L-Phenylalanine exchange
195 : EX_pheme_e : 1000.0 : 0.0 : Protoheme exchange
196 : EX_chol_e : 1000.0 : 0.0 : Choline exchange
197 : EX_chtbs_e : 1000.0 : 0.0 : Chitobiose exchange
198 : EX_cit_e : 1000.0 : 0.0 : Citrate exchange
199 : EX_cl_e : 1000.0 : -1000.0 : Chloride exchange
200 : EX_pi_e : 1000.0 : -1000.0 : Phosphate exchange
201 : EX_dad_2_e : 1000.0 : 0.0 : Deoxyadenosine exchange
202 : EX_pnto__R_e : 1000.0 : 0.0 : (R)-Pantothenate exchange
203 : EX_ppa_e : 1000.0 : 0.0 : Propionate exchange
204 : EX_damp_e : 1000.0 : 0.0 : DAMP exchange
205 : EX_ppal_e : 1000.0 : 0.0 : Propanal exchange
206 : EX_dca_e : 1000.0 : 0.0 : Decanoate (n-C10:0) exchange
207 : EX_pppn_e : 1000.0 : 0.0 : Phenylpropanoate exchange
208 : EX_ppt_e : 1000.0 : 0.0 : Phosphonate exchange
209 : EX_dcmp_e : 1000.0 : 0.0 : DCMP exchange
210 : EX_pro__L_e : 1000.0 : 0.0 : L-Proline exchange
211 : EX_dcyt_e : 1000.0 : 0.0 : Deoxycytidine exchange
212 : EX_progly_e : 1000.0 : 0.0 : L-Prolinylglycine exchange
213 : EX_psclys_e : 1000.0 : 0.0 : Psicoselysine exchange
214 : EX_ddca_e : 1000.0 : 0.0 : Dodecanoate (n-C12:0) exchange
215 : EX_pser__L_e : 1000.0 : 0.0 : O-Phospho-L-serine exchange
216 : EX_ptrc_e : 1000.0 : 0.0 : Putrescine exchange
217 : EX_dgmp_e : 1000.0 : 0.0 : DGMP exchange
218 : EX_dgsn_e : 1000.0 : 0.0 : Deoxyguanosine exchange
219 : EX_val__L_e : 1000.0 : 0.0 : L-Valine exchange
220 : EX_xan_e : 1000.0 : 0.0 : Xanthine exchange
221 : EX_dha_e : 1000.0 : 0.0 : Dihydroxyacetone exchange
222 : EX_xmp_e : 1000.0 : 0.0 : Xanthosine 5'-phosphate exchange
223 : EX_dimp_e : 1000.0 : 0.0 : DIMP exchange
224 : EX_din_e : 1000.0 : 0.0 : Deoxyinosine exchange
225 : EX_xtsn_e : 1000.0 : 0.0 : Xanthosine exchange
226 : EX_pydam_e : 1000.0 : 0.0 : Pyridoxamine exchange
227 : EX_xyl__D_e : 1000.0 : 0.0 : D-Xylose exchange
228 : EX_xylu__L_e : 1000.0 : 0.0 : L-Xylulose exchange
229 : EX_zn2_e : 1000.0 : -1000.0 : Zinc exchange
230 : 12DGR120tipp : 1000.0 : 0.0 : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C12:0)
231 : 12DGR140tipp : 1000.0 : 0.0 : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C14:0)
232 : 12DGR141tipp : 1000.0 : 0.0 : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C14:1)
233 : 12DGR160tipp : 1000.0 : 0.0 : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C16:0)
234 : 12DGR161tipp : 1000.0 : 0.0 : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C16:1)
235 : 12DGR180tipp : 1000.0 : 0.0 : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C18:0)
236 : EX_pydx_e : 1000.0 : 0.0 : Pyridoxal exchange
237 : EX_pydxn_e : 1000.0 : 0.0 : Pyridoxine exchange
238 : EX_pyr_e : 1000.0 : 0.0 : Pyruvate exchange
239 : EX_quin_e : 1000.0 : 0.0 : Quinate exchange
240 : EX_r5p_e : 1000.0 : 0.0 : Alpha-D-Ribose 5-phosphate exchange
241 : EX_rfamp_e : 1000.0 : 0.0 : Rifampin exchange
242 : EX_rib__D_e : 1000.0 : 0.0 : D-Ribose exchange
243 : EX_rmn_e : 1000.0 : 0.0 : L-Rhamnose exchange
244 : EX_sbt__D_e : 1000.0 : 0.0 : D-Sorbitol exchange
245 : EX_sel_e : 1000.0 : -1000.0 : Selenate exchange
246 : EX_ser__D_e : 1000.0 : 0.0 : D-Serine exchange
247 : EX_ser__L_e : 1000.0 : 0.0 : L-Serine exchange
248 : EX_skm_e : 1000.0 : 0.0 : Shikimate exchange
249 : 12DGR181tipp : 1000.0 : 0.0 : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C18:1)
250 : 12PPDRtex : 1000.0 : -1000.0 : (R)-Propane-1,2-diol transport via diffusion (extracellular to periplasm)
251 : 12PPDRtpp : 1000.0 : -1000.0 : (R)-Propane-1,2-diol facilitated transport (periplasm)
252 : EX_dms_e : 1000.0 : 0.0 : Dimethyl sulfide exchange
253 : 12PPDStex : 1000.0 : -1000.0 : (S)-Propane-1,2-diol transport via diffusion (extracellular to periplasm)
254 : 12PPDStpp : 1000.0 : -1000.0 : (S)-Propane-1,2-diol facilitated transport (periplasm)
255 : 14GLUCANabcpp : 1000.0 : 0.0 : 1,4-alpha-D-glucan transport via ABC system (periplasm)
256 : EX_slnt_e : 1000.0 : -1000.0 : Selenite exchange
257 : EX_so2_e : 1000.0 : 0.0 : Sulfur dioxide exchange
258 : EX_so3_e : 1000.0 : 0.0 : Sulfite exchange
259 : EX_dmso_e : 1000.0 : 0.0 : Dimethyl sulfoxide exchange
260 : EX_so4_e : 1000.0 : -1000.0 : Sulfate exchange
261 : EX_spmd_e : 1000.0 : 0.0 : Spermidine exchange
262 : EX_succ_e : 1000.0 : 0.0 : Succinate exchange
263 : 14GLUCANtexi : 1000.0 : 0.0 : 1,4-alpha-D-glucan transport via diffusion (extracellular to periplasm) irreversible
264 : 23CAMPtex : 1000.0 : -1000.0 : 23cAMP transport via diffusion (extracellular to periplasm)
265 : 23CCMPtex : 1000.0 : -1000.0 : 23cCMP transport via diffusion (extracellular to periplasm)
266 : EX_sucr_e : 1000.0 : 0.0 : Sucrose exchange
267 : EX_sulfac_e : 1000.0 : 0.0 : Sulfoacetate exchange
268 : 23CGMPtex : 1000.0 : -1000.0 : 23cGMP transport via diffusion (extracellular to periplasm)
269 : EX_tartr__D_e : 1000.0 : 0.0 : D-tartrate exchange
270 : 23CUMPtex : 1000.0 : -1000.0 : 23cUMP transport via diffusion (extracellular to periplasm)
271 : EX_dopa_e : 1000.0 : 0.0 : Dopamine exchange
272 : 23DAPPAt2pp : 1000.0 : 0.0 : 2,3-diaminopropionate transport in via proton symport
273 : 23DAPPAtex : 1000.0 : -1000.0 : 2,3-diaminopropionate transport via diffusion
274 : 23PDE2pp : 1000.0 : 0.0 : 2',3'-cyclic-nucleotide phosphodiesterase (UMP) (periplasm)
275 : 23PDE4pp : 1000.0 : 0.0 : 2',3'-cyclic-nucleotide phosphodiesterase (CMP) (periplasm)
276 : EX_tartr__L_e : 1000.0 : 0.0 : L-tartrate exchange
277 : EX_taur_e : 1000.0 : 0.0 : Taurine exchange
278 : EX_tcynt_e : 1000.0 : 0.0 : Thiocyanate exchange
279 : 23PDE7pp : 1000.0 : 0.0 : 2',3'-cyclic-nucleotide phosphodiesterase (AMP) (periplasm)
280 : 23PDE9pp : 1000.0 : 0.0 : 2',3'-cyclic-nucleotide phosphodiesterase (GMP) (periplasm)
281 : EX_doxrbcn_e : 1000.0 : 0.0 : Doxorubicin exchange
282 : 26DAHtex : 1000.0 : -1000.0 : Meso-2,6-Diaminoheptanedioate transport via diffusion (extracellular to periplasm)
283 : 2AGPA120tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphatidate (n-C12:0) transporter via facilitated diffusion (periplasm)
284 : EX_thm_e : 1000.0 : 0.0 : Thiamin exchange
285 : EX_thr__L_e : 1000.0 : 0.0 : L-Threonine exchange
286 : EX_dtmp_e : 1000.0 : 0.0 : DTMP exchange
287 : EX_thrp_e : 1000.0 : 0.0 : L-Threonine O-3-phosphate exchange
288 : 2AGPA140tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphatidate (n-C14:0) transporter via facilitated diffusion (periplasm)
289 : 2AGPA141tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphatidate (n-C14:1) transporter via facilitated diffusion (periplasm)
290 : EX_thym_e : 1000.0 : 0.0 : Thymine exchange
291 : EX_dump_e : 1000.0 : 0.0 : DUMP exchange
292 : EX_thymd_e : 1000.0 : 0.0 : Thymidine exchange
293 : 2AGPA160tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphatidate (n-C16:0) transporter via facilitated diffusion (periplasm)
294 : 2AGPA161tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphatidate (n-C16:1) transporter via facilitated diffusion (periplasm)
295 : EX_tma_e : 1000.0 : 0.0 : Trimethylamine exchange
296 : EX_duri_e : 1000.0 : 0.0 : Deoxyuridine exchange
297 : EX_tmao_e : 1000.0 : 0.0 : Trimethylamine N-oxide exchange
298 : EX_tre_e : 1000.0 : 0.0 : Trehalose exchange
299 : EX_trp__L_e : 1000.0 : 0.0 : L-Tryptophan exchange
300 : 2AGPA180tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphatidate (n-C18:0) transporter via facilitated diffusion (periplasm)
301 : 2AGPA181tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphatidate (n-C18:1) transporter via facilitated diffusion (periplasm)
302 : 2AGPE120tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C12:0) transporter via facilitated diffusion (periplasm)
303 : 2AGPE140tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C14:0) transporter via facilitated diffusion (periplasm)
304 : 2AGPE141tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C14:1) transporter via facilitated diffusion (periplasm)
305 : 2AGPE160tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C16:0) transporter via facilitated diffusion (periplasm)
306 : EX_tsul_e : 1000.0 : 0.0 : Thiosulfate exchange
307 : EX_eca4colipa_e : 1000.0 : 0.0 : (enterobacterial common antigen)x4 core oligosaccharide lipid A exchange
308 : EX_ttdca_e : 1000.0 : 0.0 : Tetradecanoate (n-C14:0) exchange
309 : 2AGPE161tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C16:1) transporter via facilitated diffusion (periplasm)
310 : 2AGPE180tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C18:0) transporter via facilitated diffusion (periplasm)
311 : 2AGPE181tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C18:1) transporter via facilitated diffusion (periplasm)
312 : 2AGPEAT120 : 1000.0 : 0.0 : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C12:0)
313 : EX_ttdcea_e : 1000.0 : 0.0 : Tetradecenoate (n-C14:1) exchange
314 : EX_enlipa_e : 1000.0 : 0.0 : Phosphoethanolamine KDO(2)-lipid (A) exchange
315 : 2AGPEAT140 : 1000.0 : 0.0 : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C14:0)
316 : 2AGPEAT141 : 1000.0 : 0.0 : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C14:1)
317 : 2AGPEAT160 : 1000.0 : 0.0 : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C16:0)
318 : EX_ttrcyc_e : 1000.0 : 0.0 : Tetracycline exchange
319 : EX_enter_e : 1000.0 : 0.0 : Enterochelin exchange
320 : 2AGPEAT161 : 1000.0 : 0.0 : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C16:1)
321 : EX_etha_e : 1000.0 : 0.0 : Ethanolamine exchange
322 : 2AGPEAT180 : 1000.0 : 0.0 : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C18:0)
323 : 2AGPEAT181 : 1000.0 : 0.0 : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C18:1)
324 : EX_tungs_e : 1000.0 : -1000.0 : Tungstate exchange
325 : EX_tym_e : 1000.0 : 0.0 : Tyramine exchange
326 : 2AGPG120tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C12:0) transporter via facilitated diffusion (periplasm)
327 : EX_ethso3_e : 1000.0 : 0.0 : Ethanesulfonate exchange
328 : 2AGPG140tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C14:0) transporter via facilitated diffusion (periplasm)
329 : 2AGPG141tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C14:1) transporter via facilitated diffusion (periplasm)
330 : 2AGPG160tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C16:0) transporter via facilitated diffusion (periplasm)
331 : 2AGPG161tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C16:1) transporter via facilitated diffusion (periplasm)
332 : EX_tyr__L_e : 1000.0 : 0.0 : L-Tyrosine exchange
333 : EX_tyrp_e : 1000.0 : 0.0 : Phosphotyrosine exchange
334 : EX_uacgam_e : 1000.0 : 0.0 : UDP-N-acetyl-D-glucosamine exchange
335 : EX_udpacgal_e : 1000.0 : 0.0 : UDP-N-acetyl-D-galactosamine exchange
336 : EX_udpg_e : 1000.0 : 0.0 : UDPglucose exchange
337 : 2AGPG180tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C18:0) transporter via facilitated diffusion (periplasm)
338 : 2AGPG181tipp : 1000.0 : 0.0 : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C18:1) transporter via facilitated diffusion (periplasm)
339 : 2AGPGAT120 : 1000.0 : 0.0 : 2-acyl-glycerophospho-glycerol acyltransferase (n-C12:0)
340 : EX_udpgal_e : 1000.0 : 0.0 : UDPgalactose exchange
341 : EX_etoh_e : 1000.0 : 0.0 : Ethanol exchange
342 : EX_udpglcur_e : 1000.0 : 0.0 : UDP-D-glucuronate exchange
343 : 2AGPGAT140 : 1000.0 : 0.0 : 2-acyl-glycerophospho-glycerol acyltransferase (n-C14:0)
344 : 2AGPGAT141 : 1000.0 : 0.0 : 2-acyl-glycerophospho-glycerol acyltransferase (n-C14:1)
345 : 2AGPGAT160 : 1000.0 : 0.0 : 2-acyl-glycerophospho-glycerol acyltransferase (n-C16:0)
346 : 2AGPGAT161 : 1000.0 : 0.0 : 2-acyl-glycerophospho-glycerol acyltransferase (n-C16:1)
347 : EX_ump_e : 1000.0 : 0.0 : UMP exchange
348 : 2AGPGAT180 : 1000.0 : 0.0 : 2-acyl-glycerophospho-glycerol acyltransferase (n-C18:0)
349 : EX_f6p_e : 1000.0 : 0.0 : D-fructose 6-phosphate exchange
350 : 2AGPGAT181 : 1000.0 : 0.0 : 2-acyl-glycerophospho-glycerol acyltransferase (n-C18:1)
351 : EX_ura_e : 1000.0 : 0.0 : Uracil exchange
352 : 2DGULRGx : 1000.0 : 0.0 : 2-Dehydro-L-gulonate reductase to gluconate (NADH)
353 : EX_urea_e : 1000.0 : 0.0 : Urea exchange
354 : 2DGULRGy : 1000.0 : 0.0 : 2-Dehydro-L-gulonate reductase to gluconate (NADPH)
355 : EX_fald_e : 1000.0 : 0.0 : Formaldehyde exchange
356 : 2DGULRx : 1000.0 : 0.0 : 2-dehydro-L-gulonate reductase (NADH)
357 : 2DGULRy : 1000.0 : 0.0 : 2-dehydro-L-gulonate reductase (NADPH)
358 : EX_uri_e : 1000.0 : 0.0 : Uridine exchange
359 : 2MAHMP : 1000.0 : 0.0 : 2-Methyl-4-amino-5-hydroxymethylpyrimidine diphosphatase
360 : 34dhpactex : 1000.0 : -1000.0 : Dihydroxyphenylacetaldehyde transport via diffusion (extracellular to periplasm)
361 : EX_fe2_e : 1000.0 : -1000.0 : Fe2+ exchange
362 : 3AMACHYD : 1000.0 : 0.0 : 3-aminoacrylate hydrolase
363 : 3AMPtex : 1000.0 : -1000.0 : 3AMP transport via diffusion (extracellular to periplasm)
364 : 3CMPtex : 1000.0 : -1000.0 : 3CMP transport via diffusion (extracellular to periplasm)
365 : 3GMPtex : 1000.0 : -1000.0 : 3GMP transport via diffusion (extracellular to periplasm)
366 : EX_fe3_e : 1000.0 : -1000.0 : Fe3+ exchange
367 : 3HAD100 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C10:0)
368 : EX_fe3dcit_e : 1000.0 : 0.0 : Fe(III)dicitrate exchange
369 : 3HAD120 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C12:0)
370 : 5DOAN : 1000.0 : 0.0 : 5'-deoxyadenosine nuclosidase
371 : EX_fe3dhbzs_e : 1000.0 : 0.0 : Ferric 2,3-dihydroxybenzoylserine exchange
372 : 5MTRtex : 1000.0 : -1000.0 : 5-Methylthio-D-ribose transport via proton diffusion (extracellular to periplasm)
373 : 5MTRtpp : 1000.0 : 0.0 : 5-Methylthio-D-ribose transport via proton symport (periplasm)
374 : 3HAD121 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C12:1)
375 : 3HAD140 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C14:0)
376 : A5PISO : 1000.0 : -1000.0 : Arabinose-5-phosphate isomerase
377 : EX_fe3hox_e : 1000.0 : 0.0 : Fe(III)hydroxamate exchange
378 : AACPS1 : 1000.0 : 0.0 : Acyl-[acyl-carrier-protein] synthetase (n-C14:0)
379 : AACPS2 : 1000.0 : 0.0 : Acyl-[acyl-carrier-protein] synthetase  (n-C14:1)
380 : 3HAD141 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C14:1)
381 : EX_fe3hox_un_e : 1000.0 : 0.0 : Fe(III)hydoxamate, unloaded exchange
382 : AACPS3 : 1000.0 : 0.0 : Acyl-[acyl-carrier-protein] synthetase  (n-C16:0)
383 : AACPS4 : 1000.0 : 0.0 : Acyl-[acyl-carrier-protein] synthetase  (n-C16:1)
384 : AACPS5 : 1000.0 : 0.0 : Acyl-[acyl-carrier-protein] synthetase  (n-C18:1)
385 : 3HAD160 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C16:0)
386 : AACPS6 : 1000.0 : 0.0 : Acyl-[acyl-carrier-protein] synthetase  (n-C18:0)
387 : EX_fecrm_e : 1000.0 : 0.0 : Ferrichrome exchange
388 : AACPS7 : 1000.0 : 0.0 : Acyl-[acyl-carrier-protein] synthetase  (n-C12:0)
389 : 3HAD161 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C16:1)
390 : AACPS8 : 1000.0 : 0.0 : Acyl-[acyl-carrier-protein] synthetase  (n-C10:0)
391 : EX_fecrm_un_e : 1000.0 : 0.0 : Ferrichrome minus Fe(III) exchange
392 : AACPS9 : 1000.0 : 0.0 : Acyl-[acyl-carrier-protein] synthetase  (n-C8:0)
393 : 3HAD180 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C18:0)
394 : 3HAD181 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C18:1)
395 : AACTOOR : 1000.0 : 0.0 : Aminoacetone:oxygen oxidoreductase(deaminating)(flavin-containing)
396 : AADDGT : 1000.0 : 0.0 : DTDP-N-4-acetamido-4,6-dideoxy-D-galactose transferase
397 : AAMYL : 1000.0 : 0.0 : Alpha-amylase
398 : AAMYLpp : 1000.0 : 0.0 : Alpha-amylase (periplasm)
399 : AB6PGH : 1000.0 : 0.0 : Arbutin 6-phosphate glucohydrolase
400 : ABTA : 1000.0 : 0.0 : 4-aminobutyrate transaminase
401 : ABUTD : 1000.0 : 0.0 : Aminobutyraldehyde dehydrogenase
402 : 3HAD40 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C4:0)
403 : 3HAD60 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C6:0)
404 : 3HAD80 : 1000.0 : 0.0 : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C8:0)
405 : 3HCINNMH : 1000.0 : 0.0 : 3-hydroxycinnamate hydroxylase
406 : 3HPPPNH : 1000.0 : 0.0 : 3-(3-hydroxy-phenyl)propionate hydroxylase
407 : ABUTt2pp : 1000.0 : 0.0 : 4-aminobutyrate transport in via proton symport (periplasm)
408 : EX_feenter_e : 1000.0 : 0.0 : Fe-enterobactin exchange
409 : ABUTtex : 1000.0 : -1000.0 : 4-aminobutyrate transport via diffusion (extracellular to periplasm)
410 : 3HPPtex : 1000.0 : -1000.0 : 3-hydroxypropionate transport via diffusion (extracellular to periplasm)
411 : 3HPPtpp : 1000.0 : 0.0 : 3-hydroxypropionate transport via proton symport (periplasm)
412 : ACACCT : 1000.0 : 0.0 : Acetyl-CoA:acetoacetyl-CoA transferase
413 : ACACT1r : 1000.0 : -1000.0 : Acetyl-CoA C-acetyltransferase
414 : 3KGK : 1000.0 : 0.0 : 3-keto-L-gulonate kinase
415 : ACACT2r : 1000.0 : -1000.0 : Acetyl-CoA C-acyltransferase (butanoyl-CoA) (r)
416 : EX_feoxam_e : 1000.0 : 0.0 : Ferroxamine exchange
417 : ACACT3r : 1000.0 : -1000.0 : Acetyl-CoA C-acyltransferase (hexanoyl-CoA) (r)
418 : ACACT4r : 1000.0 : -1000.0 : Acetyl-CoA C-acyltransferase (octanoyl-CoA) (r)
419 : 3NTD2pp : 1000.0 : 0.0 : 3'-nucleotidase (UMP) (periplasm)
420 : 3NTD4pp : 1000.0 : 0.0 : 3'-nucleotidase (CMP) (periplasm)
421 : EX_feoxam_un_e : 1000.0 : 0.0 : Ferroxamine minus Fe(3) exchange
422 : ACACT5r : 1000.0 : -1000.0 : Acetyl-CoA C-acyltransferase (decanoyl-CoA) (r)
423 : EX_for_e : 1000.0 : 0.0 : Formate exchange
424 : ACACT6r : 1000.0 : -1000.0 : Acetyl-CoA C-acyltransferase (dodecanoyl-CoA) (r)
425 : 3NTD7pp : 1000.0 : 0.0 : 3'-nucleotidase (AMP) (periplasm)
426 : 3NTD9pp : 1000.0 : 0.0 : 3'-nucleotidase (GMP) (periplasm)
427 : EX_fru_e : 1000.0 : 0.0 : D-Fructose exchange
428 : 3OAR100 : 1000.0 : -1000.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C10:0)
429 : ACACT7r : 1000.0 : -1000.0 : Acetyl-CoA C-acyltransferase (tetradecanoyl-CoA) (r)
430 : EX_frulys_e : 1000.0 : 0.0 : Fructoselysine exchange
431 : ACACT8r : 1000.0 : -1000.0 : Acetyl-CoA acyltransferase (hexadecanoyl-CoA), (r)
432 : ACACt2pp : 1000.0 : -1000.0 : Acetoacetate transport via proton symport  (periplasm)
433 : ACACtex : 1000.0 : -1000.0 : Acetoacetate transport via diffusion (extracellular to periplasm)
434 : 3OAR120 : 1000.0 : -1000.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C12:0)
435 : 3OAR121 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C12:1)
436 : 3OAR140 : 1000.0 : -1000.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C14:0)
437 : ACALD : 1000.0 : -1000.0 : Acetaldehyde dehydrogenase (acetylating)
438 : 3OAR141 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C14:1)
439 : EX_fruur_e : 1000.0 : 0.0 : D-Fructuronate exchange
440 : 3OAR160 : 1000.0 : -1000.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C16:0)
441 : ACALDtex : 1000.0 : -1000.0 : Acetaldehyde transport via diffusion (extracellular to periplasm)
442 : EX_fuc__L_e : 1000.0 : 0.0 : L-Fucose exchange
443 : 3OAR161 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C16:1)
444 : EX_fum_e : 1000.0 : 0.0 : Fumarate exchange
445 : ACALDtpp : 1000.0 : -1000.0 : Acetaldehyde reversible transport (periplasm)
446 : 3OAR180 : 1000.0 : -1000.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C18:0)
447 : EX_fusa_e : 1000.0 : 0.0 : Fusidic acid exchange
448 : ACANTHAT : 1000.0 : 0.0 : Acetyl-CoA:anthranilate acetyltransferase
449 : 3OAR181 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C18:1)
450 : ACBIPGT : 1000.0 : 0.0 : Adenosyl cobinamide phosphate guanyltransferase
451 : EX_g1p_e : 1000.0 : 0.0 : D-Glucose 1-phosphate exchange
452 : ACCOAC : 1000.0 : 0.0 : Acetyl-CoA carboxylase
453 : 3OAR40 : 1000.0 : -1000.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C4:0)
454 : EX_g3pc_e : 1000.0 : 0.0 : Sn-Glycero-3-phosphocholine exchange
455 : 3OAR60 : 1000.0 : -1000.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C6:0)
456 : ACCOAL : 1000.0 : 0.0 : Acetate-CoA ligase (ADP-forming)
457 : ACGAL1PPpp : 1000.0 : 0.0 : N-acetyl-D-galactosamine 1-phosphatase (periplasm)
458 : 3OAR80 : 1000.0 : -1000.0 : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C8:0)
459 : EX_g3pe_e : 1000.0 : 0.0 : Sn-Glycero-3-phosphoethanolamine exchange
460 : ACGAL1Ptex : 1000.0 : -1000.0 : N-acetyl-D-galactosamine 1-phosphate transport via diffusion (extracellular to periplasm)
461 : ACGALtex : 1000.0 : -1000.0 : N-acetyl-D-galactosamine transport via diffusion (extracellular to periplasm)
462 : ACGAM1PPpp : 1000.0 : 0.0 : N-acetyl-D-glucosamine 1-phosphatase (periplasm)
463 : 3OAS100 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C10:0)
464 : ACGAM1Ptex : 1000.0 : -1000.0 : N-acetyl-D-glucosamine 1-phosphate transport via diffusion (extracellular to periplasm)
465 : ACGAMK : 1000.0 : 0.0 : N-acetylglucosamine kinase
466 : ACGAMT : 1000.0 : 0.0 : UDP-N-acetylglucosamine:undecaprenylphosphate N-acetylglucosamine -1-phosphate transferase
467 : 3OAS120 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C12:0)
468 : 3OAS121 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C12:1)
469 : 3OAS140 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C14:0)
470 : ACGAptspp : 1000.0 : 0.0 : N-Acetyl-D-glucosamine transport via PEP:Pyr PTS  (periplasm)
471 : EX_g3pg_e : 1000.0 : 0.0 : Glycerophosphoglycerol exchange
472 : ACGAtex : 1000.0 : -1000.0 : N-Acetyl-D-glucosamine transport via diffusion (extracellular to periplasm)
473 : ACGK : 1000.0 : 0.0 : Acetylglutamate kinase
474 : ACGS : 1000.0 : 0.0 : N-acetylglutamate synthase
475 : 3OAS141 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C14:1)
476 : 3OAS160 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C16:0)
477 : 3OAS161 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C16:1)
478 : ACHBS : 1000.0 : 0.0 : 2-aceto-2-hydroxybutanoate synthase
479 : EX_g3pi_e : 1000.0 : 0.0 : Sn-Glycero-3-phospho-1-inositol exchange
480 : 3OAS180 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C18:0)
481 : ACKr : 1000.0 : -1000.0 : Acetate kinase
482 : EX_g3ps_e : 1000.0 : 0.0 : Glycerophosphoserine exchange
483 : ACLS : 1000.0 : 0.0 : Acetolactate synthase
484 : ACM6PH : 1000.0 : 0.0 : N-acetylmuramate 6-phosphate hydrolase
485 : ACMAMUT : 1000.0 : 0.0 : UDP-N-acetyl-D-mannosaminuronic acid transferase
486 : 3OAS181 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C18:1)
487 : EX_g6p_e : 1000.0 : 0.0 : D-Glucose 6-phosphate exchange
488 : 3OAS60 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C6:0)
489 : ACMANAptspp : 1000.0 : 0.0 : N-acetyl-D-mannosamine transport via PTS  (periplasm)
490 : EX_gal_e : 1000.0 : 0.0 : D-Galactose exchange
491 : ACMANAtex : 1000.0 : -1000.0 : N-acetyl-D-mannosamine transport via diffusion (extracellular to periplasm)
492 : ACMUMptspp : 1000.0 : 0.0 : N-acetylmuramate transport via PEP:Pyr PTS (periplasm)
493 : 3OAS80 : 1000.0 : 0.0 : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C8:0)
494 : 3OXCOAT : 1000.0 : 0.0 : 3-oxoadipyl-CoA thiolase
495 : ACMUMtex : 1000.0 : 0.0 : N-acetylmuramate transport via diffusion (extracellular to periplasm)
496 : EX_gal_bD_e : 1000.0 : 0.0 : Beta D-Galactose exchange
497 : ACNAMt2pp : 1000.0 : 0.0 : N-acetylneuraminate proton symport (periplasm)
498 : 3PEPTabcpp : 1000.0 : 0.0 : Tripeptide (LalaDgluMdap) transport via ABC system (periplasm)
499 : 3PEPTtex : 1000.0 : -1000.0 : LalaDgluMdap (tripeptide) transport via diffusion (extracellular to periplasm)
500 : 3UMPtex : 1000.0 : -1000.0 : 3UMP transport via diffusion (extracellular to periplasm)
501 : EX_gal1p_e : 1000.0 : 0.0 : Alpha-D-Galactose 1-phosphate exchange
502 : 42A12BOOXpp : 1000.0 : 0.0 : 4-(2-Aminoethyl)-1,2-benzenediol:oxygen oxidoreductase(deaminating)(flavin-containing)
503 : ACNAMtex : 1000.0 : -1000.0 : N-acetylneuraminate transport via diffusion (extracellular to periplasm)
504 : ACNML : 1000.0 : 0.0 : N-Acetylneuraminate lyase
505 : ACOAD1f : 1000.0 : -1000.0 : Acyl-CoA dehydrogenase (butanoyl-CoA)
506 : 4HOXPACDtex : 1000.0 : -1000.0 : 4-hydroxyphenylacetaldehyde transport via diffusion (extracellular to periplasm)
507 : 4HTHRS : 1000.0 : 0.0 : 4-Hydroxy-L-threonine synthase
508 : ACOAD2f : 1000.0 : -1000.0 : Acyl-CoA dehydrogenase (hexanoyl-CoA)
509 : EX_galct__D_e : 1000.0 : 0.0 : D-Galactarate exchange
510 : ACOAD3f : 1000.0 : -1000.0 : Acyl-CoA dehydrogenase (octanoyl-CoA)
511 : ACOAD4f : 1000.0 : -1000.0 : Acyl-CoA dehydrogenase (decanoyl-CoA)
512 : 4PCP : 1000.0 : 0.0 : Tetrapeptide L,D-carboxypeptidase
513 : 4PCPpp : 1000.0 : 0.0 : Tetrapeptide L,D-carboxypeptidase (periplasm)
514 : ACOAD5f : 1000.0 : -1000.0 : Acyl-CoA dehydrogenase (dodecanoyl-CoA)
515 : 4PEPTabcpp : 1000.0 : 0.0 : Tetrapeptide (LalaDgluMdapDala) transport via ABC system (periplasm)
516 : EX_galctn__D_e : 1000.0 : 0.0 : D-Galactonate exchange
517 : 4PEPTtex : 1000.0 : -1000.0 : LalaDgluMdapDala (pentapeptide) transport via diffusion (extracellular to periplasm)
518 : 5DGLCNR : 1000.0 : -1000.0 : 5-dehydro-D-gluconate reductase
519 : ACOAD6f : 1000.0 : -1000.0 : Acyl-CoA dehydrogenase (tetradecanoyl-CoA)
520 : ACOAD7f : 1000.0 : -1000.0 : Acyl-CoA dehydrogenase (hexadecanoyl-CoA)
521 : ACOAD8f : 1000.0 : -1000.0 : Acyl-CoA dehydrogenase (octadecanoyl-CoA)
522 : ACOATA : 1000.0 : -1000.0 : Acetyl-CoA ACP transacylase
523 : 5DGLCNt2rpp : 1000.0 : -1000.0 : 5-Dehydro-D-gluconate transport via proton symport, reversible (periplasm)
524 : 5DGLCNtex : 1000.0 : -1000.0 : 5-Dehydro-D-gluconate transport via diffusion (extracellular to periplasm)
525 : ACODA : 1000.0 : 0.0 : Acetylornithine deacetylase
526 : EX_galctn__L_e : 1000.0 : 0.0 : L-Galactonate exchange
527 : ACOLIPAabctex : 1000.0 : 0.0 : Arabinose modified core oligosaccharide lipid A transport via ABC system (periplasm to extracellular)
528 : ACONIs : 1000.0 : -1000.0 : Aconitate isomerase (spontaneous)
529 : EX_galt_e : 1000.0 : 0.0 : Galactitol exchange
530 : ACONMT : 1000.0 : 0.0 : Trans-aconitate methyltransferase
531 : ACONTa : 1000.0 : -1000.0 : Aconitase (half-reaction A, Citrate hydro-lyase)
532 : ACONTb : 1000.0 : -1000.0 : Aconitase (half-reaction B, Isocitrate hydro-lyase)
533 : ACOTA : 1000.0 : -1000.0 : Acetylornithine transaminase
534 : ACPPAT120 : 1000.0 : 0.0 : Acyl-(acyl carrier protein):phosphate acyltransferase (C12:0)
535 : AGM4PCPpp : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide L,D-carboxypeptidase (periplasmic)
536 : AGM4PH : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide beta -1,4-N-acetylglucosaminidase
537 : AGM4Pt2pp : 1000.0 : 0.0 : GlcNAc-anhMurNAc tetrapeptide transport in via proton symport (periplasm)
538 : AGMH : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl beta -1,4-N-acetylglucosaminidase
539 : ACPPAT140 : 1000.0 : 0.0 : Acyl-(acyl carrier protein):phosphate acyltransferase (C14:0)
540 : EX_galur_e : 1000.0 : 0.0 : D-Galacturonate exchange
541 : ACPPAT141 : 1000.0 : 0.0 : Acyl-(acyl carrier protein):phosphate acyltransferase (C14:1)
542 : ACPPAT160 : 1000.0 : 0.0 : Acyl-(acyl carrier protein):phosphate acyltransferase (C16:0)
543 : AGMHE : 1000.0 : 0.0 : ADP-D-glycero-D-manno-heptose epimerase
544 : AGMT : 1000.0 : 0.0 : Agmatinase
545 : ACPPAT161 : 1000.0 : 0.0 : Acyl-(acyl carrier protein):phosphate acyltransferase (C16:1)
546 : AGMt2pp : 1000.0 : 0.0 : GlcNAc-anhMurNAc transport in via proton symport (periplasm)
547 : EX_gam_e : 1000.0 : 0.0 : D-Glucosamine exchange
548 : AGMtex : 1000.0 : -1000.0 : Agmatine transport via diffusion (extracellular to periplasm)
549 : ACPPAT180 : 1000.0 : 0.0 : Acyl-(acyl carrier protein):phosphate acyltransferase (C18:0)
550 : ACPPAT181 : 1000.0 : 0.0 : Acyl-(acyl carrier protein):phosphate acyltransferase (C18:1)
551 : ACPS1 : 1000.0 : 0.0 : Acyl-carrier protein synthase
552 : AGPAT120 : 1000.0 : 0.0 : 1-tetradecanoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C12:0)
553 : AGPAT140 : 1000.0 : 0.0 : 1-tetradecanoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C14:0)
554 : EX_gam6p_e : 1000.0 : 0.0 : D-Glucosamine 6-phosphate exchange
555 : ACS : 1000.0 : 0.0 : Acetyl-CoA synthetase
556 : ACSERtex : 1000.0 : -1000.0 : O-Acetyl-L-serine transport via diffusion (extracellular to periplasm)
557 : AGPAT141 : 1000.0 : 0.0 : 1-tetradec-7-enoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C14:1)
558 : EX_gbbtn_e : 1000.0 : 0.0 : Gamma-butyrobetaine exchange
559 : ACSERtpp : 1000.0 : 0.0 : O-Acetyl-L-serine export via facilitated transport
560 : AGPAT160 : 1000.0 : 0.0 : 1-hexadecanoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C16:0)
561 : EX_gdp_e : 1000.0 : 0.0 : GDP exchange
562 : AGPAT161 : 1000.0 : 0.0 : 1-hexadec-7-enoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C16:1)
563 : AGPAT180 : 1000.0 : 0.0 : 1-octadecanoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C18:0)
564 : AGPAT181 : 1000.0 : 0.0 : 1-octadec-7-enoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C18:1)
565 : AGPR : 1000.0 : -1000.0 : N-acetyl-g-glutamyl-phosphate reductase
566 : ACt2rpp : 1000.0 : -1000.0 : Acetate reversible transport via proton symport (periplasm)
567 : ACt4pp : 1000.0 : 0.0 : Na+/Acetate symport (periplasm)
568 : ACtex : 1000.0 : -1000.0 : Acetate transport via diffusion (extracellular to periplasm)
569 : ADA : 1000.0 : 0.0 : Adenosine deaminase
570 : ADCL : 1000.0 : 0.0 : 4-aminobenzoate synthase
571 : AGt3 : 1000.0 : 0.0 : Silver transport out via proton antiport
572 : AHCYSNS : 1000.0 : 0.0 : S-adenosylhomocysteine nucleosidase
573 : ADCS : 1000.0 : 0.0 : 4-amino-4-deoxychorismate synthase
574 : AICART : 1000.0 : -1000.0 : Phosphoribosylaminoimidazolecarboxamide formyltransferase
575 : AMALT3 : 1000.0 : 0.0 : Amylomaltase (maltopentaose)
576 : AIRC2 : 1000.0 : 0.0 : Phosphoribosylaminoimidazole carboxylase
577 : AIRC3 : 1000.0 : -1000.0 : Phosphoribosylaminoimidazole carboxylase (mutase rxn)
578 : AKGDH : 1000.0 : 0.0 : 2-Oxogluterate dehydrogenase
579 : AKGt2rpp : 1000.0 : -1000.0 : 2-oxoglutarate reversible transport via symport (periplasm)
580 : AKGtex : 1000.0 : -1000.0 : Alpha-ketoglutarate transport via diffusion (extracellular to periplasm)
581 : ALAALAD : 1000.0 : 0.0 : D-alanine-D-alanine dipeptidase
582 : ALAALAabcpp : 1000.0 : 0.0 : D-alanyl-D-alanine (DalaDala) transport via ABC system (periplasm)
583 : ADD : 1000.0 : 0.0 : Adenine deaminase
584 : ADEt2rpp : 1000.0 : -1000.0 : Adenine transport via proton symport (reversible) (periplasm)
585 : ADEtex : 1000.0 : -1000.0 : Adenine transport via diffusion (extracellular to periplasm)
586 : ADK1 : 1000.0 : -1000.0 : Adenylate kinase
587 : ADK3 : 1000.0 : -1000.0 : Adentylate kinase (GTP)
588 : ADK4 : 1000.0 : -1000.0 : Adentylate kinase (ITP)
589 : ADMDC : 1000.0 : 0.0 : Adenosylmethionine decarboxylase
590 : ADNCYC : 1000.0 : 0.0 : Adenylate cyclase
591 : ADNK1 : 1000.0 : 0.0 : Adenosine kinase
592 : ALAALAr : 1000.0 : -1000.0 : D-alanine-D-alanine ligase (reversible)
593 : ALAALAtex : 1000.0 : -1000.0 : D-alanyl-D-alanine (DalaDala) transport via diffusion (extracellular to periplasm)
594 : ALAGLUE : 1000.0 : -1000.0 : L-alanyl-gamma-glutamate epimerase
595 : ALAR : 1000.0 : -1000.0 : Alanine racemase
596 : ADNUC : 1000.0 : 0.0 : Adenosine hydrolase
597 : ADNt2pp_copy1 : 1000.0 : 0.0 : Adenosine transport in via proton symport (periplasm)
598 : ADNt2pp_copy2 : 1000.0 : -1000.0 : Adenosine transport in via proton symport (periplasm)
599 : ADNtex : 1000.0 : -1000.0 : Adenosine transport via diffusion (extracellular to periplasm)
600 : ADOCBIK : 1000.0 : 0.0 : Adenosyl cobinamide kinase
601 : ADOCBLS : 1000.0 : 0.0 : Adenosylcobalamin 5'-phosphate synthase
602 : ALATA_D2 : 1000.0 : 0.0 : D-alanine transaminase
603 : ALATA_L : 1000.0 : -1000.0 : L-alanine transaminase
604 : ALATA_L2 : 1000.0 : 0.0 : Alanine transaminase
605 : ALATRS : 1000.0 : 0.0 : Alanyl-tRNA synthetase
606 : ALAabcpp : 1000.0 : 0.0 : L-alanine transport via ABC system (periplasm)
607 : ALAt2pp_copy1 : 1000.0 : 0.0 : L-alanine transport in via proton symport (periplasm)
608 : ADOCBLabcpp : 1000.0 : 0.0 : Adenosylcobalamin transport via ABC system (periplasm)
609 : ADOCBLtonex : 1000.0 : 0.0 : Adenosylcobalimin transport via ton system (extermal)
610 : ALAt2pp_copy2 : 1000.0 : -1000.0 : L-alanine transport in via proton symport (periplasm)
611 : AMALT4 : 1000.0 : 0.0 : Amylomaltase (maltohexaose)
612 : ALAt4pp : 1000.0 : 0.0 : L-alanine transport in via sodium symport (periplasm)
613 : ALAtex : 1000.0 : -1000.0 : L-alanine transport via diffusion (extracellular to periplasm)
614 : ALCD19 : 1000.0 : -1000.0 : Alcohol dehydrogenase (glycerol)
615 : ALCD2x : 1000.0 : -1000.0 : Alcohol dehydrogenase (ethanol)
616 : ADPRDP : 1000.0 : 0.0 : ADPribose diphosphatase
617 : ADPT : 1000.0 : 0.0 : Adenine phosphoribosyltransferase
618 : ADSK : 1000.0 : 0.0 : Adenylyl-sulfate kinase
619 : ADSL1r : 1000.0 : -1000.0 : Adenylsuccinate lyase
620 : ADSL2r : 1000.0 : -1000.0 : Adenylosuccinate lyase
621 : ADSS : 1000.0 : 0.0 : Adenylosuccinate synthase
622 : AGDC : 1000.0 : 0.0 : N-acetylglucosamine-6-phosphate deacetylase
623 : ALDD19xr : 1000.0 : -1000.0 : Aldehyde dehydrogenase (phenylacetaldehyde, NAD)
624 : ALDD2x : 1000.0 : 0.0 : Aldehyde dehydrogenase (acetaldehyde, NAD)
625 : AMANAPEr : 1000.0 : -1000.0 : N-acetylmannosamine 6-phosphate epimerase
626 : ALDD2y : 1000.0 : 0.0 : Aldehyde dehydrogenase (acetaldehyde, NADP)
627 : ALDD3y : 1000.0 : 0.0 : Aldehyde dehydrogenase (propanal, NADP)
628 : ALDD4 : 1000.0 : 0.0 : Aldehyde dehydrogenase (butanal, NAD)
629 : AGM3PA : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tripeptide amidase
630 : AGM3PApp : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tripeptide amidase (periplasm)
631 : AGM3PH : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tripeptide beta -1,4-N-acetylglucosaminidase
632 : AGM3Pt2pp : 1000.0 : 0.0 : GlcNAc-anhMurNAc tripeptide transport in via proton symport (periplasm)
633 : AGM4PA : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide amidase
634 : ALLK : 1000.0 : 0.0 : Allose kinase
635 : ALLPI : 1000.0 : -1000.0 : Allose 6-phosphate isomerase
636 : ALLTAMH : 1000.0 : 0.0 : Allantoate amidohydrolase
637 : ALLTN : 1000.0 : 0.0 : Allantoinase
638 : ALLTNt2rpp : 1000.0 : -1000.0 : Allantoin transport in via proton symport (periplasm)
639 : AGM4PApp : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide amidase (periplasm)
640 : AGM4PCP : 1000.0 : 0.0 : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide L,D-carboxypeptidase
641 : ALLTNtex : 1000.0 : -1000.0 : Allantoin transport via diffusion (extracellular to periplasm)
642 : AMANK : 1000.0 : 0.0 : N-acetyl-D-mannosamine kinase
643 : ALLULPE : 1000.0 : -1000.0 : Allulose 6-phosphate epimerase
644 : AMAOTr : 1000.0 : -1000.0 : Adenosylmethionine-8-amino-7-oxononanoate transaminase
645 : ALLabcpp : 1000.0 : 0.0 : D-allose transport via ABC system (periplasm)
646 : ALLtex : 1000.0 : -1000.0 : Allose transport via diffusion (extracellular to periplasm)
647 : AMMQLT8 : 1000.0 : 0.0 : S-adenosylmethione:2-demthylmenaquinole methyltransferase (menaquinone 8)
648 : ALPATE160pp : 1000.0 : 0.0 : Apolipoprotein N-acyltransferase (phosphatidylethanolamine, periplasm)
649 : ASCBptspp : 1000.0 : 0.0 : L-ascorbate transport via PEP:Pyr PTS (periplasm)
650 : ASCBtex : 1000.0 : -1000.0 : L-ascorbate transport via diffusion (extracellular to periplasm)
651 : ALPATG160pp : 1000.0 : 0.0 : Apolipoprotein N-acyltransferase (phosphatidylglycerol, periplasm)
652 : AMPMS2 : 1000.0 : 0.0 : 4-amino-2-methyl-5-phosphomethylpyrimidine synthetase
653 : ALR2 : 1000.0 : 0.0 : Aldose reductase (methylglyoxal)
654 : ALR4x : 1000.0 : 0.0 : Aldose reductase (acetol)
655 : ASNN : 1000.0 : 0.0 : L-asparaginase
656 : ASNNpp : 1000.0 : 0.0 : L-asparaginase
657 : AMPN : 1000.0 : 0.0 : AMP nucleosidase
658 : ASNS1 : 1000.0 : 0.0 : Asparagine synthase (glutamine-hydrolysing)
659 : ALTRH : 1000.0 : 0.0 : Altronate hydrolase
660 : AM3PA : 1000.0 : 0.0 : Anhydrous-N-Acetylmuramyl-tripeptide amidase
661 : ASNS2 : 1000.0 : 0.0 : Asparagine synthetase
662 : AMPTASECG : 1000.0 : 0.0 : Alanyl aminopeptidase (cys-gly)
663 : AM4PA : 1000.0 : 0.0 : Anhydrous-N-Acetylmuramyl-tetrapeptide amidase
664 : ASNTRS : 1000.0 : 0.0 : Asparaginyl-tRNA synthetase
665 : AM4PCP : 1000.0 : 0.0 : Anhydrous-N-Acetylmuramyl-tetrapeptide L,D-carboxypeptidase
666 : AMALT1 : 1000.0 : 0.0 : Amylomaltase (maltotriose)
667 : ASNabcpp : 1000.0 : 0.0 : L-asparagine transport via ABC system (periplasm)
668 : ASNt2rpp : 1000.0 : -1000.0 : L-asparagine reversible transport via proton symport (periplasm)
669 : ASNtex : 1000.0 : -1000.0 : L-asparagine transport via diffusion (extracellular to periplasm)
670 : AMALT2 : 1000.0 : 0.0 : Amylomaltase (maltotetraose)
671 : ASO3t8pp : 1000.0 : 0.0 : Arsenite efflux via ATP hydrolysis (periplasm)
672 : AMPTASEPG : 1000.0 : 0.0 : Aminopeptidase (pro-gly)
673 : ASO3tex : 1000.0 : -1000.0 : Arsenite transport via diffusion (extracellular to periplasm)
674 : ASP1DC : 1000.0 : 0.0 : Aspartate 1-decarboxylase
675 : AMPtex : 1000.0 : -1000.0 : AMP transport via diffusion (extracellular to periplasm)
676 : ASPCT : 1000.0 : 0.0 : Aspartate carbamoyltransferase
677 : ANHGMtex : 1000.0 : -1000.0 : GlcNAc-anhMurNAc transport via diffusion (extracellular to periplasm)
678 : ASPK : 1000.0 : -1000.0 : Aspartate kinase
679 : ASPO3 : 1000.0 : 0.0 : L-aspartate oxidase
680 : ANHMK : 1000.0 : 0.0 : 1,6-anhydrous-N-Acetylmuramate kinase
681 : ASPO4 : 1000.0 : 0.0 : L-aspartate oxidase
682 : ASPO5 : 1000.0 : 0.0 : L-aspartate oxidase
683 : ANPRT : 1000.0 : 0.0 : Anthranilate phosphoribosyltransferase
684 : ASPO6 : 1000.0 : 0.0 : L-aspartate oxidase
685 : ANS : 1000.0 : 0.0 : Anthranilate synthase
686 : AOBUTDs : 1000.0 : 0.0 : L-2-amino-3-oxobutanoate decarboxylation (spontaneous)
687 : AOXSr2 : 1000.0 : 0.0 : 8-amino-7-oxononanoate synthase
688 : ASPT : 1000.0 : 0.0 : L-aspartase
689 : CAT : 0.0 : 0.0 : Catalase
690 : ASPTA : 1000.0 : -1000.0 : Aspartate transaminase
691 : AP4AH : 1000.0 : 0.0 : Ap4A hydrolase
692 : ASPTRS : 1000.0 : 0.0 : Aspartyl-tRNA synthetase
693 : CAt6pp : 1000.0 : -1000.0 : Calcium / sodium antiporter (1:1)
694 : CBIAT : 1000.0 : -1000.0 : Cobinamide adenyltransferase
695 : AP4AS : 1000.0 : 0.0 : Ap4A synthetase
696 : CBItonex : 1000.0 : 0.0 : Cobinamide transport via ton system (extermal)
697 : AP5AH : 1000.0 : 0.0 : Ap5A hydrolase
698 : CBIuabcpp : 1000.0 : 0.0 : Cobinamide transport via ABC system (uptake, periplasm)
699 : ASPabcpp : 1000.0 : 0.0 : L-aspartate transport via ABC system (periplasm)
700 : ASPt2_2pp : 1000.0 : 0.0 : Aspartate transport via proton symport (2 H) (periplasm)
701 : ASPt2_3pp : 1000.0 : 0.0 : L-asparate transport via proton symport (3 H) (periplasm)
702 : ASPt2pp_copy1 : 1000.0 : 0.0 : L-aspartate transport in via proton symport (periplasm)
703 : CBL1abcpp : 1000.0 : 0.0 : Cob(1)alamin transport via ABC system (periplasm)
704 : CBL1tonex : 1000.0 : 0.0 : Cob(1)alamin transport via ton system (extermal)
705 : APCS : 1000.0 : 0.0 : Aminopropylcadaverine synthase
706 : CBLAT : 1000.0 : -1000.0 : Cob(I)alamin adenosyltransferase
707 : CBMD : 1000.0 : 0.0 : Carbamate deaminase
708 : CBMKr : 1000.0 : -1000.0 : Carbamate kinase
709 : CBPS : 1000.0 : 0.0 : Carbamoyl-phosphate synthase (glutamine-hydrolysing)
710 : ASPt2pp_copy2 : 1000.0 : -1000.0 : L-aspartate transport in via proton symport (periplasm)
711 : ASPtex : 1000.0 : -1000.0 : L-aspartate transport via diffusion (extracellular to periplasm)
712 : ASR : 1000.0 : 0.0 : Arsenate reductase
713 : AST : 1000.0 : 0.0 : Arginine succinyltransferase
714 : ATHRDHr : 1000.0 : -1000.0 : L-allo-threonine dehydrogenase
715 : ATPHs : 1000.0 : 0.0 : ATP amine hydrolysis (spontaneous)
716 : ATPM : 1000.0 : 3.15 : ATP maintenance requirement
717 : CCGS : 1000.0 : 0.0 : 7-cyano-7-carbaguanine synthase
718 : CD2abcpp : 1000.0 : 0.0 : Cadmium (Cd+2) ABC transporter (periplasm)
719 : CD2t3pp : 1000.0 : 0.0 : Cadmium (Cd+2) transport out via proton antiport (periplasm)
720 : CD2tex : 1000.0 : -1000.0 : Cadmium (Cd+2) transport via diffusion (extracellular to periplasm)
721 : ATPPRT : 1000.0 : 0.0 : ATP phosphoribosyltransferase
722 : APG3PAT120 : 1000.0 : 0.0 : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C12:0)
723 : ATPS4rpp : 1000.0 : -1000.0 : ATP synthase (four protons for one ATP) (periplasm)
724 : BALAt2pp : 1000.0 : 0.0 : Beta-alanine transport in via proton symport (periplasm)
725 : BALAtex : 1000.0 : -1000.0 : Beta-alanine transport via diffusion (extracellular to periplasm)
726 : BETALDHx : 1000.0 : 0.0 : Betaine-aldehyde dehydrogenase
727 : CD2tpp : 1000.0 : 0.0 : Cadmium (+2) transport in via permease (no H+)
728 : CDAPPA120 : 1000.0 : 0.0 : CDP-Diacylglycerol pyrophostatase (n-C12:0)
729 : CDAPPA140 : 1000.0 : 0.0 : CDP-Diacylglycerol pyrophostatase (n-C14:0)
730 : CDAPPA141 : 1000.0 : 0.0 : CDP-Diacylglycerol pyrophostatase (n-C14:1)
731 : CDAPPA160 : 1000.0 : 0.0 : CDP-Diacylglycerol pyrophostatase (n-C16:0)
732 : CDAPPA161 : 1000.0 : 0.0 : CDP-Diacylglycerol pyrophostatase (n-C16:1)
733 : CDAPPA180 : 1000.0 : 0.0 : CDP-Diacylglycerol pyrophostatase (n-C18:0)
734 : CDAPPA181 : 1000.0 : 0.0 : CDP-Diacylglycerol pyrophostatase (n-C18:1)
735 : CDGR : 1000.0 : 0.0 : 7-cyano-7-deazaguanine reductase
736 : BETALDHy : 1000.0 : 0.0 : Betaine-aldehyde dehydrogenase
737 : BMOCOS : 1000.0 : 0.0 : Bis-molybdenum cofactor synthase
738 : BMOGDS1 : 1000.0 : 0.0 : Bis-molybdopterin guanine dinucleotide synthase (single GDP)
739 : BMOGDS2 : 1000.0 : 0.0 : Bis-molybdopterin guanine dinucleotide synthase
740 : BPNT : 1000.0 : 0.0 : 3',5'-bisphosphate nucleotidase
741 : BSORx : 1000.0 : 0.0 : Biotin sulfoxide reductase
742 : BSORy : 1000.0 : 0.0 : Biotin sulfoxide reductase
743 : CDGS : 1000.0 : 0.0 : 7-deaza-7-carboxyguanine synthase
744 : CDPMEK : 1000.0 : 0.0 : 4-(cytidine 5'-diphospho)-2-C-methyl-D-erythritol kinase
745 : BTNt2ipp : 1000.0 : 0.0 : Biotin transport via proton symport (periplasm)
746 : APG3PAT140 : 1000.0 : 0.0 : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C14:0)
747 : BTNtex : 1000.0 : -1000.0 : Biotin transport via diffusion (extracellular to periplasm)
748 : BTS5 : 1000.0 : 0.0 : Biotin synthase
749 : BUTCT : 1000.0 : 0.0 : Acetyl-CoA:butyrate-CoA transferase
750 : CFAS160E : 1000.0 : 0.0 : Cyclopropane fatty acid synthase (Phosphatidylethanolamine, n-C16:0)
751 : CFAS160G : 1000.0 : 0.0 : Cyclopropane fatty acid synthase (Phosphatidylglycerol, n-C16:0)
752 : CFAS180E : 1000.0 : 0.0 : Cyclopropane fatty acid synthase (Phosphatidylethanolamine, n-C18:0)
753 : BUTSO3abcpp : 1000.0 : 0.0 : Butanesulfonate transport via ABC system (periplasm)
754 : BUTSO3tex : 1000.0 : -1000.0 : Butanesulfonate transport via diffusion (extracellular to periplasm)
755 : CFAS180G : 1000.0 : 0.0 : Cyclopropane fatty acid synthase (Phosphatidylglycerol, n-C18:0)
756 : APG3PAT141 : 1000.0 : 0.0 : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C14:1)
757 : CGLYabcpp : 1000.0 : 0.0 : L-Cysteinylglycine (Cys-Gly) transport via ABC system (periplasm)
758 : CGLYtex : 1000.0 : -1000.0 : L-Cysteinylglycine transport via diffusion (extracellular to periplasm)
759 : CHLabcpp : 1000.0 : 0.0 : Choline transport via ABC system (periplasm)
760 : CHLt2pp : 1000.0 : 0.0 : Choline transport via proton symport (periplasm)
761 : CHLtex : 1000.0 : -1000.0 : Choline transport via diffusion (extracellular to periplasm)
762 : BUTt2rpp : 1000.0 : -1000.0 : Butyrate transport via proton symport, reversible (periplasm)
763 : BUTtex : 1000.0 : -1000.0 : Butyrate transport via diffusion (extracellular to periplasm)
764 : BWCOGDS1 : 1000.0 : 0.0 : Tungsten bispterin guanine dinucleotide synthase (single GDP)
765 : BWCOGDS2 : 1000.0 : 0.0 : Tungsten bispterin guanine dinucleotide synthase
766 : BWCOS : 1000.0 : 0.0 : Tungsten bispterin cofactor synthase
767 : CA2t3pp : 1000.0 : 0.0 : Calcium (Ca+2) transport out via proton antiport (periplasm)
768 : CA2tex : 1000.0 : -1000.0 : Calcium (Ca+2) transport via diffusion (extracellular to periplasm)
769 : CADVtpp : 1000.0 : 0.0 : Lysine/Cadaverine antiporter (periplasm)
770 : CHOLD : 1000.0 : 0.0 : Choline dehydrogenase
771 : CHORM : 1000.0 : 0.0 : Chorismate mutase
772 : CHORS : 1000.0 : 0.0 : Chorismate synthase
773 : CHRPL : 1000.0 : 0.0 : Chorismate pyruvate lyase
774 : CHTBSptspp : 1000.0 : 0.0 : Chitobiose transport via PEP:Pyr PTS (periplasm)
775 : CHTBStex : 1000.0 : -1000.0 : Chitobiose transport via diffusion (extracellular to periplasm)
776 : CINNDO : 1000.0 : 0.0 : Cinnamate dioxygenase
777 : CITL : 1000.0 : 0.0 : Citrate lyase
778 : CLt3_2pp : 1000.0 : 0.0 : Chloride transport out via proton antiport (2:1) (periplasm)
779 : CITt3pp : 1000.0 : 0.0 : Citrate transport out via proton antiport (periplasm)
780 : APG3PAT160 : 1000.0 : 0.0 : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C16:0)
781 : CITt7pp : 1000.0 : 0.0 : Citrate transport via succinate antiport (periplasm)
782 : CITtex : 1000.0 : -1000.0 : Citrate transport via diffusion (extracellular to periplasm)
783 : CLtex : 1000.0 : -1000.0 : Chloride (Cl-1) transport via diffusion (extracellular to periplasm)
784 : CMPN : 1000.0 : 0.0 : CMP nucleosidase
785 : CMPtex : 1000.0 : -1000.0 : CMP transport via diffusion (extracellular to periplasm)
786 : CLIPAabctex : 1000.0 : 0.0 : Cold lipid A transport via ABC system (periplasm to extracellular)
787 : APG3PAT161 : 1000.0 : 0.0 : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C16:1)
788 : CLPNH120pp : 1000.0 : 0.0 : Cardiolipin hydrolase (periplasm, n-C12:0)
789 : CLPNH140pp : 1000.0 : 0.0 : Cardiolipin hydrolase (periplasm, n-C14:0)
790 : CLPNH141pp : 1000.0 : 0.0 : Cardiolipin hydrolase (periplasm, n-C14:1)
791 : CMtex : 1000.0 : -1000.0 : Chloramphenicol transport via diffusion (extracellular to periplasm)
792 : CMtpp : 1000.0 : 0.0 : Chloramphenicol transport via TolC system
793 : CO2tex : 1000.0 : -1000.0 : CO2 transport via diffusion (extracellular to periplasm)
794 : CLPNH160pp : 1000.0 : 0.0 : Cardiolipin hydrolase (periplasm, n-C16:0)
795 : CO2tpp : 1000.0 : -1000.0 : CO2 transporter via diffusion (periplasm)
796 : COBALT2abcpp : 1000.0 : 0.0 : Cobalt (Co+2) ABC transporter (periplasm)
797 : COBALT2t3pp : 1000.0 : 0.0 : Cobalt (Co+2) transport out via proton antiport (periplasm)
798 : COBALT2tex : 1000.0 : -1000.0 : Cobalt (Co+2) transport via diffusion (extracellular to periplasm)
799 : CLPNH161pp : 1000.0 : 0.0 : Cardiolipin hydrolase (periplasm, n-C16:1)
800 : CLPNH180pp : 1000.0 : 0.0 : Cardiolipin hydrolase (periplasm, n-C18:0)
801 : CLPNH181pp : 1000.0 : 0.0 : Cardiolipin hydrolase (periplasm, n-C18:1)
802 : CLPNS120pp : 1000.0 : -1000.0 : Cardiolipin synthase (periplasmic, n-C12:0)
803 : CLPNS140pp : 1000.0 : -1000.0 : Cardiolipin synthase (periplasmic, n-C14:0)
804 : COBALT2tpp : 1000.0 : 0.0 : Cobalt transport in via permease (no H+)
805 : APG3PAT180 : 1000.0 : 0.0 : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C18:0)
806 : COLIPAKpp : 1000.0 : 0.0 : Lipid A core kinase (periplasm)
807 : CLPNS141pp : 1000.0 : -1000.0 : Cardiolipin synthase (periplasmic, n-C14:1)
808 : CLPNS160pp : 1000.0 : -1000.0 : Cardiolipin synthase (periplasmic, n-C16:0)
809 : APG3PAT181 : 1000.0 : 0.0 : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C18:1)
810 : CLPNS161pp : 1000.0 : -1000.0 : Cardiolipin synthase (periplasmic, n-C16:1)
811 : COLIPAPabctex : 1000.0 : 0.0 : Core oligosaccharide lipid A diphosphate transport via ABC system (periplasm to extracellular)
812 : COLIPAabcpp : 1000.0 : 0.0 : Core oligosaccharide lipid A transport via ABC system (periplasm)
813 : APH120 : 1000.0 : 0.0 : Acylphosphatase (C12:0)
814 : COLIPAabctex : 1000.0 : 0.0 : Core oligosaccharide lipid A transport via ABC system (periplasm to extracellular)
815 : CLPNS180pp : 1000.0 : -1000.0 : Cardiolipin synthase (periplasmic, n-C18:0)
816 : APH140 : 1000.0 : 0.0 : Acylphosphatase (C14:0)
817 : CLPNS181pp : 1000.0 : -1000.0 : Cardiolipin synthase (periplasmic, n-C18:1)
818 : CPGNR1 : 1000.0 : 0.0 : Coprogen(Fe(III)) reductase
819 : APH141 : 1000.0 : 0.0 : Acylphosphatase (C14:1)
820 : APH160 : 1000.0 : 0.0 : Acylphosphatase (C16:0)
821 : CPGNR2 : 1000.0 : 0.0 : Coprogen(Fe(III)) reductase
822 : CPGNR3 : 1000.0 : 0.0 : Coprogen(Fe(III)) reductase
823 : APH161 : 1000.0 : 0.0 : Acylphosphatase (C16:1)
824 : CYANSTpp : 1000.0 : 0.0 : Cyanide sulfurtransferase (periplasmic)
825 : CPGNUtex : 1000.0 : 0.0 : Coprogen unloaded secretion (extracellular)
826 : APH180 : 1000.0 : 0.0 : Acylphosphatase (C18:0)
827 : APH181 : 1000.0 : 0.0 : Acylphosphatase (C18:1)
828 : CPGNUtpp : 1000.0 : 0.0 : Coprogen unloaded secretion
829 : APPLDHr : 1000.0 : -1000.0 : Aminopropanol dehydrogenase reversible
830 : CPGNabcpp : 1000.0 : 0.0 : Coprogen transport via ABC system (periplasm)
831 : CPGNexs : 1000.0 : 0.0 : Coprogen Fe-loading reaction (spontaneaous)
832 : CPGNtonex : 1000.0 : 0.0 : Coprogen transport via ton system (extracellular)
833 : CPH4S : 1000.0 : 0.0 : 6-carboxy-5,6,7,8-tetrahydropterin synthase
834 : CPMPS : 1000.0 : 0.0 : Cyclic pyranopterin monophosphate synthase
835 : CYANtex : 1000.0 : -1000.0 : Cyanide transport via diffusion (extracellular to periplasm)
836 : CYNTAH : 1000.0 : 0.0 : Cyanate aminohydrolase
837 : CYNTt2pp : 1000.0 : 0.0 : Cyanate transport via proton symport (periplasm)
838 : CYNTtex : 1000.0 : -1000.0 : Cyanate transport via diffusion (extracellular to periplasm)
839 : CYSDDS : 1000.0 : 0.0 : D-cysteine desulfhydrase
840 : CYSDS : 1000.0 : 0.0 : Cysteine Desulfhydrase
841 : CYSDabcpp : 1000.0 : 0.0 : D-cysteine uptake via ABC system (periplasm)
842 : CYSDtex : 1000.0 : -1000.0 : D-cysteine transport via diffusion (extracellular to periplasm)
843 : CYSS : 1000.0 : 0.0 : Cysteine synthase
844 : CYSSADS : 1000.0 : 0.0 : L-cysteine sulfinic acid desulfurase
845 : CPPPGO : 1000.0 : 0.0 : Coproporphyrinogen oxidase (O2 required)
846 : CPPPGO2 : 1000.0 : 0.0 : Oxygen Independent coproporphyrinogen-III oxidase
847 : CRNBTCT : 1000.0 : -1000.0 : Gamma-butyrobetainyl-CoA: carnitine CoA transferase
848 : CRNCAL2 : 1000.0 : 0.0 : Carnitine-CoA Ligase
849 : CRNCAR : 1000.0 : -1000.0 : Carnitine-CoA racemase
850 : CRNCBCT : 1000.0 : -1000.0 : Crotonobetainyl-CoA: carnitine CoA transferase
851 : CYSTL : 1000.0 : 0.0 : Cystathionine b-lyase
852 : APRAUR : 1000.0 : 0.0 : 5-amino-6-(5-phosphoribosylamino)uracil reductase
853 : CYSTRS : 1000.0 : 0.0 : Cysteinyl-tRNA synthetase
854 : CYSabc2pp : 1000.0 : 0.0 : L-cysteine export via ABC system (cytoplasm to periplasm)
855 : CRNCDH : 1000.0 : -1000.0 : Carnityl-CoA dehydratse
856 : CRNDCAL2 : 1000.0 : 0.0 : D-Carnitine-CoA Ligase
857 : ARAI : 1000.0 : -1000.0 : L-arabinose isomerase
858 : CRNDabcpp : 1000.0 : 0.0 : D-carnitine transport via ABC system (periplasm)
859 : CYSabcpp : 1000.0 : 0.0 : L-cysteine uptake via ABC system (periplasm)
860 : CYStex : 1000.0 : -1000.0 : L-cysteine transport via diffusion (extracellular to periplasm)
861 : ARBTNR1 : 1000.0 : 0.0 : Aerobactin reductase
862 : CYStpp : 1000.0 : 0.0 : L-cysteine export via facilitated transport
863 : CYTBD2pp : 1000.0 : 0.0 : Cytochrome oxidase bd (menaquinol-8: 2 protons) (periplasm)
864 : CYTBDpp : 1000.0 : 0.0 : Cytochrome oxidase bd (ubiquinol-8: 2 protons) (periplasm)
865 : CYTBO3_4pp : 1000.0 : 0.0 : Cytochrome oxidase bo3 (ubiquinol-8: 4 protons) (periplasm)
866 : CYTD : 1000.0 : 0.0 : Cytidine deaminase
867 : CRNDt2rpp : 1000.0 : -1000.0 : D-carnitine outward transport (H+ antiport)
868 : CRNDtex : 1000.0 : -1000.0 : D-carnitine transport via diffusion (extracellular to periplasm)
869 : CRNabcpp : 1000.0 : 0.0 : L-carnitine transport via ABC system (periplasm)
870 : CRNt2rpp : 1000.0 : -1000.0 : L-carnitine outward transport (H+ antiport)
871 : CRNt7pp : 1000.0 : 0.0 : Carnitine/butyrobetaine antiporter (periplasm)
872 : CYTDH : 1000.0 : 0.0 : Cytidine hydrolase
873 : CRNt8pp : 1000.0 : 0.0 : L-carnitine/D-carnitine antiporter (periplasm)
874 : CYTDK2 : 1000.0 : 0.0 : Cytidine kinase (GTP)
875 : ARBTNR2 : 1000.0 : 0.0 : Aerobactin reductase
876 : CYTDt2pp_copy1 : 1000.0 : 0.0 : Cytidine transport in via proton symport (periplasm)
877 : CRNtex : 1000.0 : -1000.0 : L-carnitine transport via diffusion (extracellular to periplasm)
878 : CS : 1000.0 : 0.0 : Citrate synthase
879 : CSND : 1000.0 : 0.0 : Cytosine deaminase
880 : CYTDt2pp_copy2 : 1000.0 : -1000.0 : Cytidine transport in via proton symport (periplasm)
881 : CYTDtex : 1000.0 : -1000.0 : Cytidine transport via diffusion (extracellular to periplasm)
882 : CSNt2pp : 1000.0 : 0.0 : Cytosine transport in via proton symport (periplasm)
883 : ARBTNR3 : 1000.0 : 0.0 : Aerobactin reductase
884 : CSNtex : 1000.0 : -1000.0 : Cytosine transport via diffusion (extracellular to periplasm)
885 : CTBTCAL2 : 1000.0 : 0.0 : Crotonobetaine-CoA Ligase
886 : CTBTabcpp : 1000.0 : 0.0 : Crotonobetaine transport via ABC system (periplasm)
887 : CYTK1 : 1000.0 : -1000.0 : Cytidylate kinase (CMP)
888 : CYTK2 : 1000.0 : -1000.0 : Cytidylate kinase (dCMP)
889 : D_LACt2pp : 1000.0 : -1000.0 : D-lactate transport via proton symport (periplasm)
890 : D_LACtex : 1000.0 : -1000.0 : D-lactate transport via diffusion (extracellular to periplasm)
891 : CTBTt2rpp : 1000.0 : -1000.0 : Cronobetaine outward transport (H+ antiport)
892 : CTECOAI6 : 1000.0 : -1000.0 : 3-cis-2-trans-enoyl-CoA isomerase
893 : ARBTNabcpp : 1000.0 : 0.0 : Aerobactin transport via ABC system (periplasm)
894 : CTECOAI7 : 1000.0 : -1000.0 : 3-cis-2-trans-enoyl-CoA isomerase
895 : CTECOAI8 : 1000.0 : -1000.0 : 3-cis-2-trans-enoyl-CoA isomerase
896 : DAAD : 1000.0 : 0.0 : D-Amino acid dehydrogenase
897 : DADA : 1000.0 : 0.0 : Deoxyadenosine deaminase
898 : DADK : 1000.0 : -1000.0 : Deoxyadenylate kinase
899 : DADNt2pp : 1000.0 : 0.0 : Deoxyadenosine transport in via proton symport (periplasm)
900 : DADNtex : 1000.0 : -1000.0 : Deoxyadenosine transport via diffusion (extracellular to periplasm)
901 : DAGK120 : 1000.0 : 0.0 : Diacylglycerol kinase (n-C12:0)
902 : CTPS2 : 1000.0 : 0.0 : CTP synthase (glutamine)
903 : CU1Opp : 1000.0 : 0.0 : Cuprous Oxidase (Cu+1)
904 : CU1abcpp : 1000.0 : 0.0 : Copper (Cu +1) ABC transporter (periplasm)
905 : CU2abcpp : 1000.0 : 0.0 : Copper (Cu+2) ABC transporter (periplasm)
906 : CU2tex : 1000.0 : -1000.0 : Copper (Cu+2) transport via diffusion (extracellular to periplasm)
907 : DAGK140 : 1000.0 : 0.0 : Diacylglycerol kinase (n-C14:0)
908 : ARBTNexs : 1000.0 : 0.0 : Aerobactin Fe-loading reaction (spontaneous)
909 : DAGK141 : 1000.0 : 0.0 : Diacylglycerol kinase (n-C14:1)
910 : DAGK160 : 1000.0 : 0.0 : Diacylglycerol kinase (n-C16:0)
911 : CU2tpp : 1000.0 : 0.0 : Copper transport in via permease (no H+)
912 : CUt3 : 1000.0 : 0.0 : Copper transport out via proton antiport
913 : CUtex : 1000.0 : -1000.0 : Copper (Cu+1) transport via diffusion (extracellular to periplasm)
914 : DAGK161 : 1000.0 : 0.0 : Diacylglycerol kinase (n-C16:1)
915 : ARBTNtex : 1000.0 : 0.0 : Aerobactin secretion (to extracellular)
916 : DAGK180 : 1000.0 : 0.0 : Diacylglycerol kinase (n-C18:0)
917 : DAGK181 : 1000.0 : 0.0 : Diacylglycerol kinase (n-C18:1)
918 : CYANST : 1000.0 : 0.0 : Cyanide sulfurtransferase
919 : DALAt2pp : 1000.0 : 0.0 : D-alanine transport in via proton symport (periplasm)
920 : ARBTNtonex : 1000.0 : 0.0 : Aerobactin transport via ton system (extracellular)
921 : DALAtex : 1000.0 : -1000.0 : D-Alanine transport via diffusion (extracellular to periplasm)
922 : DAMPtex : 1000.0 : -1000.0 : DAMP transport via diffusion (extracellular to periplasm)
923 : DCYTt2pp : 1000.0 : 0.0 : Deoxycytidine transport in via proton symport (periplasm)
924 : ARBTNtpp : 1000.0 : 0.0 : Aerobactin secretion (to periplasm)
925 : DCYTtex : 1000.0 : -1000.0 : Deoxycytidine transport via diffusion (extracellular to periplasm)
926 : DDCAtexi : 1000.0 : 0.0 : Fatty acid (dodecanoate) transport via facilitated irreversible diffusion (extracellular to periplasm)
927 : DAPAL : 1000.0 : 0.0 : 2,3-diaminopropionate amonnia lyase
928 : DAPDC : 1000.0 : 0.0 : Diaminopimelate decarboxylase
929 : DAPE : 1000.0 : -1000.0 : Diaminopimelate epimerase
930 : DAPabcpp : 1000.0 : 0.0 : M-diaminopimelic acid ABC transport (periplasm)
931 : DDGALK : 1000.0 : 0.0 : 2-dehydro-3-deoxygalactonokinase
932 : DDGLCNt2rpp : 1000.0 : -1000.0 : 2-dehydro-3-deoxy-D-gluconate transport via proton symport, reversible (periplasm)
933 : DDGLCNtex : 1000.0 : -1000.0 : 2-dehydro-3-deoxy-D-gluconate transport via diffusion (extracellular to periplasm)
934 : DDGLK : 1000.0 : 0.0 : 2-dehydro-3-deoxygluconokinase
935 : DDPA : 1000.0 : 0.0 : 3-deoxy-D-arabino-heptulosonate 7-phosphate synthetase
936 : DAPtex : 1000.0 : -1000.0 : 1,5-Diaminopentane transport via diffusion (extracellular to periplasm)
937 : DASYN120 : 1000.0 : 0.0 : CDP-diacylglycerol synthetase (n-C12:0)
938 : DASYN140 : 1000.0 : 0.0 : CDP-diacylglycerol synthetase (n-C14:0)
939 : DASYN141 : 1000.0 : 0.0 : CDP-diacylglycerol synthetase (n-C14:1)
940 : DASYN160 : 1000.0 : 0.0 : CDP-diacylglycerol synthetase (n-C16:0)
941 : DDPGALA : 1000.0 : -1000.0 : 2-dehydro-3-deoxy-6-phosphogalactonate aldolase
942 : DGK1 : 1000.0 : -1000.0 : Deoxyguanylate kinase (dGMP:ATP)
943 : DGMPtex : 1000.0 : -1000.0 : DGMP transport via diffusion (extracellular to periplasm)
944 : DASYN161 : 1000.0 : 0.0 : CDP-diacylglycerol synthetase (n-C16:1)
945 : ARBTptspp : 1000.0 : 0.0 : Arbutin transport via PEP:Pyr PTS (periplasm)
946 : DASYN180 : 1000.0 : 0.0 : CDP-diacylglycerol synthetase (n-C18:0)
947 : DASYN181 : 1000.0 : 0.0 : CDP-diacylglycerol synthetase (n-C18:1)
948 : DGSNt2pp : 1000.0 : 0.0 : Deoxyguanosine transport in via proton symport (periplasm)
949 : DGSNtex : 1000.0 : -1000.0 : Deoxyguanosine transport via diffusion (extracellular to periplasm)
950 : DHACOAH : 1000.0 : -1000.0 : 2,3-dehydroadipyl-CoA hydratase
951 : DATPHs : 1000.0 : 0.0 : DATP amine hydrolysis (spontaneous)
952 : DB4PS : 1000.0 : 0.0 : 3,4-Dihydroxy-2-butanone-4-phosphate synthase
953 : DHAD1 : 1000.0 : 0.0 : Dihydroxy-acid dehydratase (2,3-dihydroxy-3-methylbutanoate)
954 : ARBTtex : 1000.0 : 0.0 : Arbutin transport via diffusion (extracellular to periplasm)
955 : DHAD2 : 1000.0 : 0.0 : Dihydroxy-acid dehydratase (2,3-dihydroxy-3-methylpentanoate)
956 : DHAPT : 1000.0 : 0.0 : Dihydroxyacetone phosphotransferase
957 : DBTS : 1000.0 : 0.0 : Dethiobiotin synthase
958 : DC6PH : 1000.0 : 0.0 : Diacetylchitobiose-6-phosphate hydrolase
959 : DCAtex : 1000.0 : -1000.0 : Decanoate transport via diffusion (extracellular to periplasm)
960 : DHAtex : 1000.0 : -1000.0 : Dihydroxyacetone transport via diffusion (extracellular to periplasm)
961 : ARBabcpp : 1000.0 : 0.0 : L-arabinose transport via ABC system (periplasm)
962 : DHAtpp : 1000.0 : -1000.0 : Dihydroxyacetone transport via facilitated diffusion (periplasm)
963 : DHBD : 1000.0 : -1000.0 : 2,3-dihydro-2,3-dihydroxybenzoate dehydrogenase
964 : DHBS : 1000.0 : 0.0 : 2,3-dihydroxybenzoate adenylate synthase
965 : DHBSH : 1000.0 : 0.0 : 2,3-dihydroxybenzoylserine hydrolase
966 : DHCIND : 1000.0 : 0.0 : 2,3-dihydroxycinnamate dehydrogenase
967 : DCMPtex : 1000.0 : -1000.0 : DCMP transport via diffusion (extracellular to periplasm)
968 : DCTPD : 1000.0 : 0.0 : DCTP deaminase
969 : DCYTD : 1000.0 : 0.0 : Deoxycytidine deaminase
970 : DHCINDO : 1000.0 : 0.0 : 2,3-dihydroxycinnamate 1,2-dioxygenase
971 : ARBt2rpp : 1000.0 : -1000.0 : L-arabinose transport via proton symport (periplasm)
972 : DHDPRy : 1000.0 : 0.0 : Dihydrodipicolinate reductase (NADPH)
973 : DHDPS : 1000.0 : 0.0 : Dihydrodipicolinate synthase
974 : ARBt3ipp : 1000.0 : 0.0 : L-arabinose transport via proton antiport (periplasm)
975 : DHFR : 1000.0 : -1000.0 : Dihydrofolate reductase
976 : DHFS : 1000.0 : 0.0 : Dihydrofolate synthase
977 : FFSD : 1000.0 : 0.0 : Beta-fructofuranosidase
978 : ARBtex : 1000.0 : -1000.0 : L-arabinose transport via diffusion (extracellular to periplasm)
979 : DNMPPA : 1000.0 : 0.0 : Dihydroneopterin monophosphate dephosphorylase
980 : DHMPTR : 1000.0 : 0.0 : Dihydromonapterin reductase
981 : DHNAOT4 : 1000.0 : 0.0 : 1,4-dihydroxy-2-naphthoate octaprenyltransferase
982 : DHNCOAS : 1000.0 : 0.0 : 1,4-dihydroxy-2-napthoyl-CoA synthase
983 : DNTPPA : 1000.0 : 0.0 : Dihydroneopterin triphosphate pyrophosphatase
984 : ARGAGMt7pp : 1000.0 : -1000.0 : Arginine/agmatine antiport (periplasm)
985 : DOGULNR : 1000.0 : 0.0 : 2,3 dioxo-L-gulonate reductase
986 : DHNCOAT : 1000.0 : 0.0 : 1,4-dihydroxy-2-napthoyl-CoA thioesterase
987 : DHNPA2r : 1000.0 : -1000.0 : Dihydroneopterin aldolase reversible
988 : DOPAtex : 1000.0 : -1000.0 : Dopamine transport via diffusion (extracellular to periplasm)
989 : ARGDC : 1000.0 : 0.0 : Arginine decarboxylase
990 : DHNPTE : 1000.0 : -1000.0 : Dihydroneopterin epimerase
991 : DOXRBCNtex : 1000.0 : -1000.0 : Doxorubicin transport via diffusion (extracellular to periplasm)
992 : ARGDCpp : 1000.0 : 0.0 : Arginine decarboxylase
993 : DOXRBCNtpp : 1000.0 : 0.0 : Doxorubicin transport via TolC system
994 : DHORD2 : 1000.0 : 0.0 : Dihydoorotic acid dehydrogenase (quinone8)
995 : ARGORNt7pp : 1000.0 : -1000.0 : Arginine/ornithine antiporter (periplasm)
996 : DHORD5 : 1000.0 : 0.0 : Dihydroorotic acid (menaquinone-8)
997 : DHORDfum : 1000.0 : 0.0 : Fumarate dependent DHORD
998 : DHORTS : 1000.0 : -1000.0 : Dihydroorotase
999 : DHPPD : 1000.0 : 0.0 : 2,3-dihydroxyphenylpropionate dehydrogenase
1000 : DPCOAK : 1000.0 : 0.0 : Dephospho-CoA kinase
1001 : DPR : 1000.0 : 0.0 : 2-dehydropantoate 2-reductase
1002 : DRPA : 1000.0 : 0.0 : Deoxyribose-phosphate aldolase
1003 : DSBAO1 : 1000.0 : 0.0 : DsbA protein reoxidation reaction (aerobic)
1004 : DHPPDA2 : 1000.0 : 0.0 : Diaminohydroxyphosphoribosylaminopryrimidine deaminase (25drapp)
1005 : ARGSL : 1000.0 : -1000.0 : Argininosuccinate lyase
1006 : DHPS2 : 1000.0 : 0.0 : Dihydropteroate synthase
1007 : DHPTDCs2 : 1000.0 : 0.0 : 4,5-dihydroxy-2,3-pentanedione cyclization (spontaneous)
1008 : DSBAO2 : 1000.0 : 0.0 : DsbA protein reoxidation reaction (anaerobic)
1009 : DSBCGT : 1000.0 : 0.0 : DsbC:glutathione thiotransferase
1010 : DSBDR : 1000.0 : 0.0 : DsbD reductase
1011 : DHPTDNR : 0.0 : 0.0 : Dihydropteridine reductase
1012 : DHPTDNRN : 0.0 : 0.0 : Dihydropteridine reductase (NADH)
1013 : ARGSS : 1000.0 : 0.0 : Argininosuccinate synthase
1014 : DHPTPE : 1000.0 : -1000.0 : Dihydroneopterin triphosphate 2'-epimerase
1015 : DHQS : 1000.0 : 0.0 : 3-dehydroquinate synthase
1016 : DSBGGT : 1000.0 : 0.0 : DsbG:glutathione thiotransferase
1017 : DSERDHr : 1000.0 : -1000.0 : D-serine dehydrogenase
1018 : DSERt2pp : 1000.0 : 0.0 : D-serine transport in via proton symport (periplasm)
1019 : DSERtex : 1000.0 : -1000.0 : D-serine transport via diffusion (extracellular to periplasm)
1020 : DHQTi : 1000.0 : 0.0 : 3-dehydroquinate dehydratase, irreversible
1021 : ARGTRS : 1000.0 : 0.0 : Arginyl-tRNA synthetase
1022 : DIMPtex : 1000.0 : -1000.0 : DIMP transport via diffusion (extracellular to periplasm)
1023 : DINSt2pp : 1000.0 : 0.0 : Deoxyinosine transport in via proton symport (periplasm)
1024 : DTARTD : 1000.0 : 0.0 : D(-)-tartrate dehydratase
1025 : ARGabcpp : 1000.0 : 0.0 : L-arginine transport via ABC system (periplasm)
1026 : DTMPK : 1000.0 : -1000.0 : DTMP kinase
1027 : DINStex : 1000.0 : -1000.0 : Deoxyinosine transport via diffusion (extracellular to periplasm)
1028 : DKGLCNR1 : 1000.0 : 0.0 : 2,5-diketo-D-gluconate reductase
1029 : DTMPtex : 1000.0 : -1000.0 : DTMP transport via diffusion (extracellular to periplasm)
1030 : ARGt3pp : 1000.0 : 0.0 : L-arginine transport out via proton antiport (cytoplasm to periplasm)
1031 : DUMPtex : 1000.0 : -1000.0 : DUMP transport via diffusion (extracellular to periplasm)
1032 : DURADx : 1000.0 : -1000.0 : Dihydrouracil dehydrogenase (NAD)
1033 : DURIK1 : 1000.0 : 0.0 : Deoxyuridine kinase (ATP:Deoxyuridine)
1034 : DURIPP : 1000.0 : -1000.0 : Deoxyuridine phosphorylase
1035 : DURIt2pp : 1000.0 : 0.0 : Deoxyuridine transport in via proton symport (periplasm)
1036 : DURItex : 1000.0 : -1000.0 : Deoxyuridine transport via diffusion (extracellular to periplasm)
1037 : DKGLCNR2x : 1000.0 : 0.0 : 2,5-diketo-D-gluconate reductase (NADH)
1038 : DUTPDP : 1000.0 : 0.0 : DUTP diphosphatase
1039 : ARGtex : 1000.0 : -1000.0 : L-arginine transport via diffusion (extracellular to periplasm)
1040 : DXPRIi : 1000.0 : 0.0 : 1-deoxy-D-xylulose reductoisomerase
1041 : DXPS : 1000.0 : 0.0 : 1-deoxy-D-xylulose 5-phosphate synthase
1042 : DKGLCNR2y : 1000.0 : 0.0 : 2,5-diketo-D-gluconate reductase (NADPH)
1043 : DMATT : 1000.0 : 0.0 : Dimethylallyltranstransferase
1044 : DMPPS : 1000.0 : 0.0 : 1-hydroxy-2-methyl-2-(E)-butenyl 4-diphosphate reductase (dmpp)
1045 : DMQMT : 1000.0 : 0.0 : 3-Dimethylubiquinonol 3-methyltransferase
1046 : DXYLK : 1000.0 : 0.0 : 1-Deoxy-D-xylulose kinase
1047 : E4PD : 1000.0 : -1000.0 : Erythrose 4-phosphate dehydrogenase
1048 : DMSOR1 : 1000.0 : 0.0 : Dimethyl sulfoxide reductase (Menaquinol 8)
1049 : ASAD : 1000.0 : -1000.0 : Aspartate-semialdehyde dehydrogenase
1050 : DMSOR1pp : 1000.0 : 0.0 : Dimethyl sulfoxide reductase (Menaquinol 8) (periplasm)
1051 : DMSOR2 : 1000.0 : 0.0 : Dimethyl sulfoxide reductase (Demethylmenaquinol 8)
1052 : EAR100x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C10:0)
1053 : EAR100y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C10:0)
1054 : EAR120x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C12:0)
1055 : DMSOR2pp : 1000.0 : 0.0 : Dimethyl sulfoxide reductase (Demethylmenaquinol 8) (periplasm)
1056 : EAR120y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C12:0)
1057 : DMSOtex : 1000.0 : -1000.0 : Dimethyl sulfoxide transport via diffusion (extracellular to periplasm)
1058 : ASCBPL : 1000.0 : 0.0 : L-ascorbate 6-phosphate lactonase
1059 : DMSOtpp : 1000.0 : -1000.0 : Dimethyl sulfoxide transport via diffusion (periplasm)
1060 : DMStex : 1000.0 : -1000.0 : Dimethyl sulfide transport via diffusion (extracellular to periplasm)
1061 : EAR121x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C12:1)
1062 : EAR121y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C12:1)
1063 : EAR140x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C14:0)
1064 : FCLK : 1000.0 : 0.0 : L-fuculokinase
1065 : EAR140y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C14:0)
1066 : EAR141x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C14:1)
1067 : EAR141y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C14:1)
1068 : EAR160x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C16:0)
1069 : EAR160y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C16:0)
1070 : EAR161x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C16:1)
1071 : EAR161y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C16:1)
1072 : EAR180x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C18:0)
1073 : EAR180y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C18:0)
1074 : EAR181x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C18:1)
1075 : EAR181y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C18:1)
1076 : ECOAH5 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydratase (3-hydroxydodecanoyl-CoA)
1077 : ECOAH6 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydratase (3-hydroxytetradecanoyl-CoA)
1078 : ECOAH7 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydratase (3-hydroxyhexadecanoyl-CoA)
1079 : ECOAH8 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydratase (3-hydroxyoctadecanoyl-CoA)
1080 : EDA : 1000.0 : 0.0 : 2-dehydro-3-deoxy-phosphogluconate aldolase
1081 : EDD : 1000.0 : 0.0 : 6-phosphogluconate dehydratase
1082 : EDTXS1 : 1000.0 : 0.0 : Endotoxin Synthesis (lauroyl transferase)
1083 : EDTXS2 : 1000.0 : 0.0 : Endotoxin Synthesis (myristoyl transferase)
1084 : EDTXS3 : 1000.0 : 0.0 : Endotoxin Synthesis (palmitoleoyl ACP)
1085 : EDTXS4 : 1000.0 : 0.0 : Endotoxin Synthesis (myristoyl transferase)
1086 : EAR40x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C4:0)
1087 : EAR40y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C4:0)
1088 : EAR60x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C6:0)
1089 : EAR60y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C6:0)
1090 : EGMEACPR : 1000.0 : 0.0 : Enoylglutaryl-[ACP] methyl ester reductase
1091 : FCLPA : 1000.0 : -1000.0 : L-fuculose 1-phosphate aldolase
1092 : ENLIPAabctex : 1000.0 : 0.0 : Phosphoethanolamine lipid A transport via ABC system (periplasm to extracellular)
1093 : ENO : 1000.0 : -1000.0 : Enolase
1094 : EAR80x : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C8:0)
1095 : EAR80y : 1000.0 : 0.0 : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C8:0)
1096 : ECA4COLIPAabctex : 1000.0 : 0.0 : Enterobacterial common antigen (x4) core oligosaccharide lipid A transport via ABC system (periplasm to extracellular)
1097 : ENTCS : 1000.0 : 0.0 : Enterochelin synthase
1098 : ENTERES : 1000.0 : 0.0 : Enterochelin Esterase
1099 : ENTERES2 : 1000.0 : 0.0 : Enterochelin Esterase (Fe containing)
1100 : EPMEACPR : 1000.0 : 0.0 : Enoylpimeloyl-[ACP] methyl ester reductase
1101 : ECA4OALpp : 1000.0 : 0.0 : Enterobacterial common antigen (x4) O-antigen ligase (periplasm)
1102 : ECAP1pp : 1000.0 : 0.0 : Enterobacterial common antigen polymerase (periplasm)
1103 : ECAP2pp : 1000.0 : 0.0 : Enterobacterial common antigen polymerase (periplasm)
1104 : ECAP3pp : 1000.0 : 0.0 : Enterobacterial common antigen polymerase (periplasm)
1105 : ECAtpp : 1000.0 : 0.0 : Enterobacterial common antigen transferase (flippase, cytoplasm to periplasm)
1106 : ETHAAL : 1000.0 : 0.0 : Ethanolamine ammonia-lyase
1107 : ETHAt2pp : 1000.0 : 0.0 : Ethanolamine transport in via proton symport
1108 : ECOAH1 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydratase (3-hydroxybutanoyl-CoA)
1109 : FCLT : 1000.0 : 0.0 : Ferrochelatase
1110 : ECOAH2 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydratase (3-hydroxyhexanoyl-CoA)
1111 : ECOAH3 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydratase (3-hydroxyoctanoyl-CoA)
1112 : ETHAtex : 1000.0 : -1000.0 : Ethanolamine transport via diffusion (extracellular)
1113 : ETHSO3abcpp : 1000.0 : 0.0 : Ethanesulfonate transport via ABC system (periplasm)
1114 : ETHSO3tex : 1000.0 : -1000.0 : Ethanesulfonate transport via diffusion (extracellular to periplasm)
1115 : ECOAH4 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydratase (3-hydroxydecanoyl-CoA)
1116 : ETOHtex : 1000.0 : -1000.0 : Ethanol transport via diffusion (extracellular to periplasm)
1117 : FDH4pp : 1000.0 : 0.0 : Formate dehydrogenase (quinone-8) (periplasm)
1118 : ETOHtrpp : 1000.0 : -1000.0 : Ethanol reversible transport via diffusion (periplasm)
1119 : F6PA : 1000.0 : -1000.0 : Fructose 6-phosphate aldolase
1120 : F6PP : 1000.0 : 0.0 : D-fructose 6-phosphate phosphatase
1121 : FHL : 0.0 : 0.0 : Formate-hydrogen lyase
1122 : FLDR2 : 1000.0 : 0.0 : Flavodoxin reductase (NADPH)
1123 : F6Pt6_2pp : 1000.0 : 0.0 : Fructose-6-phosphate transport via phosphate antiport (periplasm)
1124 : FLVR : 1000.0 : 0.0 : Flavin reductase
1125 : FDH5pp : 1000.0 : 0.0 : Formate Dehydrogenase (menaquinone-8) (periplasm)
1126 : FLVRx : 1000.0 : 0.0 : Flavin reductase (NAD)
1127 : FMETTRS : 1000.0 : 0.0 : Methionyl-tRNA formyltransferase
1128 : FMNAT : 1000.0 : 0.0 : FMN adenylyltransferase
1129 : FMNRx : 1000.0 : 0.0 : FMN reductase
1130 : F6Ptex : 1000.0 : -1000.0 : Fructose 6-phosphate transport via diffusion (extracellular to periplasm)
1131 : FA100ACPHi : 1000.0 : 0.0 : Fatty-acyl-ACP hydrolase
1132 : FA120ACPHi : 1000.0 : 0.0 : Fatty-acyl-ACP hydrolase
1133 : FA140ACPHi : 1000.0 : 0.0 : Fatty-acyl-ACP hydrolase
1134 : FA141ACPHi : 1000.0 : 0.0 : Fatty-acyl-ACP hydrolase
1135 : FA160ACPHi : 1000.0 : 0.0 : Fatty-acyl-ACP hydrolase
1136 : FA161ACPHi : 1000.0 : 0.0 : Fatty-acyl-ACP hydrolase
1137 : FMNRx2 : 1000.0 : 0.0 : FMN reductase
1138 : FOMETRi : 1000.0 : 0.0 : Aminomethyltransferase
1139 : FORCT : 1000.0 : -1000.0 : Formyl-CoA Transferase
1140 : FDMO : 1000.0 : 0.0 : FMNH2-dependent monooxygenase
1141 : FORt2pp : 1000.0 : 0.0 : Formate transport via proton symport (uptake only, periplasm)
1142 : FORtex : 1000.0 : -1000.0 : Formate transport via diffusion (extracellular to periplasm)
1143 : FORtppi : 1000.0 : 0.0 : Formate transport via diffusion (cytoplasm to periplasm)
1144 : FRD2 : 1000.0 : 0.0 : Fumarate reductase
1145 : FRD3 : 1000.0 : 0.0 : Fumarate reductase
1146 : FRUK : 1000.0 : 0.0 : Fructose-1-phosphate kinase
1147 : FRULYSDG : 1000.0 : -1000.0 : Fructoselysine phosphate deglycase
1148 : FRULYSE : 1000.0 : -1000.0 : Fructoselysine 3-epimerase
1149 : FA80ACPHi : 1000.0 : 0.0 : Fatty-acyl-ACP hydrolase
1150 : FDMO2 : 1000.0 : 0.0 : FMNH2-dependent monooxygenase (methanesulfonate)
1151 : FRULYSK : 1000.0 : 0.0 : Fructoselysine Kinase
1152 : FRULYSt2pp : 1000.0 : 0.0 : Fructoselysine transport via proton symport (periplasm)
1153 : FRULYStex : 1000.0 : -1000.0 : Fructoselysine transporter via diffusion (extracellular)
1154 : FRUURt2rpp : 1000.0 : -1000.0 : D-fructuronate transport via proton symport, reversible (periplasm)
1155 : FRUURtex : 1000.0 : -1000.0 : D-fructuronate transport via diffusion (extracellular)
1156 : FACOAE100 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (decanoate)
1157 : FACOAE120 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (dodecanoate)
1158 : FACOAE140 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (tetradecanoate)
1159 : FRUpts2pp : 1000.0 : 0.0 : Fructose transport via PEP:Pyr PTS (f6p generating) (periplasm)
1160 : FRUptspp : 1000.0 : 0.0 : D-fructose transport via PEP:Pyr PTS (periplasm)
1161 : FRUtex : 1000.0 : -1000.0 : D-fructose transport via diffusion (extracellular to periplasm)
1162 : FTHFD : 1000.0 : 0.0 : Formyltetrahydrofolate deformylase
1163 : FTHFLi : 1000.0 : 0.0 : Formate-tetrahydrofolate ligase
1164 : FUCtex : 1000.0 : -1000.0 : L-fucose transport via diffusion (extracellular to periplasm)
1165 : FUCtpp : 1000.0 : -1000.0 : L-fucose transport via proton symport (periplasm)
1166 : FUM : 1000.0 : -1000.0 : Fumarase
1167 : FUMt2_2pp : 1000.0 : 0.0 : Fumarate transport via proton symport (2 H) (periplasm)
1168 : FUMt2_3pp : 1000.0 : 0.0 : Fumarate transport via proton symport (3 H) (periplasm)
1169 : FACOAE141 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (tetradecenoate)
1170 : FACOAE160 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (hexadecanoate)
1171 : FACOAE161 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (hexadecenoate)
1172 : FACOAE180 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (octadecanoate)
1173 : FACOAE181 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (octadecenoate)
1174 : FUMtex : 1000.0 : -1000.0 : Fumarate transport via diffusion (extracellular to periplasm)
1175 : FUSAtex : 1000.0 : -1000.0 : Fusidic acid transport via diffusion (extracellular to periplasm)
1176 : FDMO3 : 1000.0 : 0.0 : FMNH2-dependent monooxygenase (ethanesulfonate)
1177 : FUSAtpp : 1000.0 : 0.0 : Fusidic acid transport via TolC system
1178 : G1PACT : 1000.0 : 0.0 : Glucosamine-1-phosphate N-acetyltransferase
1179 : G1PPpp : 1000.0 : 0.0 : Glucose-1-phosphatase
1180 : FACOAE60 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (hexanoate)
1181 : FACOAE80 : 1000.0 : 0.0 : Fatty-acid-CoA thioesterase (octanoate)
1182 : FACOAL100t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (decanoate transport via vectoral Co-A coupling)
1183 : FACOAL120t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (dodecanoate transport via vectoral Co-A coupling)
1184 : FACOAL140t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (tetradecanoate transport via vectoral Co-A coupling)
1185 : G1PTT : 1000.0 : 0.0 : Glucose-1-phosphate thymidylyltransferase
1186 : G1Ptex : 1000.0 : -1000.0 : D-glucose 1-phosphate transport via diffusion
1187 : G1SAT : 1000.0 : -1000.0 : Glutamate-1-semialdehyde aminotransferase
1188 : FACOAL141t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (tetradecenoate transport via vectoral Co-A coupling)
1189 : FDMO4 : 1000.0 : 0.0 : FMNH2-dependent monooxygenase (butanesulfonate)
1190 : FACOAL160t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (hexadecanoate transport via vectoral Co-A coupling)
1191 : FACOAL161t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (hexadecenoate transport via vectoral Co-A coupling)
1192 : FACOAL180t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (octadecanoate transport via vectoral Co-A coupling)
1193 : FACOAL181t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (octadecenoate transport via vectoral Co-A coupling)
1194 : FACOAL60t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (hexanoate transport via vectoral Co-A coupling)
1195 : FACOAL80t2pp : 1000.0 : 0.0 : Fatty-acid-CoA ligase (octanoate transport via vectoral Co-A coupling)
1196 : G2PP : 1000.0 : 0.0 : Glycerol-2-phosphate phosphatase
1197 : G2PPpp : 1000.0 : 0.0 : Glycerol 2-phosphate phosphatase (periplasmic)
1198 : G3PAT120 : 1000.0 : 0.0 : Glycerol-3-phosphate acyltransferase (C12:0)
1199 : G3PAT140 : 1000.0 : 0.0 : Glycerol-3-phosphate acyltransferase (C14:0)
1200 : G3PAT141 : 1000.0 : 0.0 : Glycerol-3-phosphate acyltransferase (C14:1)
1201 : G3PAT160 : 1000.0 : 0.0 : Glycerol-3-phosphate acyltransferase (C16:0)
1202 : G3PAT161 : 1000.0 : 0.0 : Glycerol-3-phosphate acyltransferase (C16:1)
1203 : G3PAT180 : 1000.0 : 0.0 : Glycerol-3-phosphate acyltransferase (C18:0)
1204 : FADRx : 1000.0 : 0.0 : FAD reductase
1205 : FDMO6 : 1000.0 : 0.0 : FMNH2-dependent monooxygenase (sulfoacetate)
1206 : FADRx2 : 1000.0 : 0.0 : FAD reductase
1207 : FALDH2 : 1000.0 : -1000.0 : Formaldehyde dehydrogenase
1208 : FALDtex : 1000.0 : -1000.0 : Formaldehyde transport via diffusion (extracellular to periplasm)
1209 : FALDtpp : 1000.0 : -1000.0 : Formaldehyde transport via diffusion (periplasm)
1210 : FALGTHLs : 1000.0 : -1000.0 : Formaldehyde glutathione ligase (spontaneous)
1211 : G3PAT181 : 1000.0 : 0.0 : Glycerol-3-phosphate acyltransferase (C18:1)
1212 : G3PCabcpp : 1000.0 : 0.0 : Sn-glycerol-3-phosphocholine transport via ABC system (periplasm)
1213 : G3PCtex : 1000.0 : -1000.0 : Glycero-3-phosphocholine transport via diffusion (extracellular to periplasm)
1214 : G3PD2 : 1000.0 : -1000.0 : Glycerol-3-phosphate dehydrogenase (NADP)
1215 : G3PD5 : 1000.0 : 0.0 : Glycerol-3-phosphate dehydrogenase (ubiquinone-8)
1216 : G3PD6 : 1000.0 : 0.0 : Glycerol-3-phosphate dehydrogenase (menaquinone-8)
1217 : FBA : 1000.0 : -1000.0 : Fructose-bisphosphate aldolase
1218 : FBA3 : 1000.0 : -1000.0 : Sedoheptulose 1,7-bisphosphate D-glyceraldehyde-3-phosphate-lyase
1219 : G3PD7 : 1000.0 : 0.0 : Glycerol-3-phosphate dehydrogenase (demethylmenaquinone-8)
1220 : FE2abcpp : 1000.0 : 0.0 : Iron (II) transport via ABC system (periplasm)
1221 : FBP : 1000.0 : 0.0 : Fructose-bisphosphatase
1222 : G3PEabcpp : 1000.0 : 0.0 : Sn-glycerol-3-phosphoethanolamine transport via ABC system (periplasm)
1223 : FE2t2pp : 1000.0 : 0.0 : Iron (II) transport in via proton symport (periplasm)
1224 : G3PEtex : 1000.0 : -1000.0 : Glycero-3-phosphoethanolamine transport via diffusion (extracellular to periplasm)
1225 : G3PGabcpp : 1000.0 : 0.0 : Sn-glycerol-3-phosphoglycerol transport via ABC system (periplasm)
1226 : G3PGtex : 1000.0 : -1000.0 : Glycerophoglycerol transport via diffusion (extracellular to periplasm)
1227 : G3PIabcpp : 1000.0 : 0.0 : Sn-glycerol-3-phosphoethanolamine transport via ABC system (periplasm)
1228 : G3PItex : 1000.0 : -1000.0 : Glycero-3-phospho-1-inositol transport via diffusion (extracellular to periplasm)
1229 : FCI : 1000.0 : -1000.0 : L-fucose isomerase
1230 : G3PSabcpp : 1000.0 : 0.0 : Sn-glycerol-3-phosphoserine transport via ABC system (periplasm)
1231 : FE2t3pp : 1000.0 : 0.0 : Iron (Fe+2) transport out via proton antiport (periplasm)
1232 : G3PStex : 1000.0 : -1000.0 : Glycerophosphserine transport via diffusion (extracellular to periplasm)
1233 : G3PT : 1000.0 : 0.0 : Glycerol-3-phosphatase
1234 : GGPTRCS : 1000.0 : 0.0 : Gamma glutamyl putrescine synthase
1235 : GHBDHx : 1000.0 : -1000.0 : Gamma-hydroxybutyrate dehydrogenase (NADH)
1236 : GHMT2r : 1000.0 : -1000.0 : Glycine hydroxymethyltransferase, reversible
1237 : G5SADs : 1000.0 : 0.0 : L-glutamate 5-semialdehyde dehydratase (spontaneous)
1238 : FE2tex : 1000.0 : -1000.0 : Iron (II) transport via diffusion (extracellular to periplasm)
1239 : G5SD : 1000.0 : 0.0 : Glutamate-5-semialdehyde dehydrogenase
1240 : G6PDA : 1000.0 : 0.0 : Glucosamine-6-phosphate deaminase
1241 : GK1 : 1000.0 : -1000.0 : Guanylate kinase (GMP:ATP)
1242 : GLBRAN2 : 1000.0 : 0.0 : 1,4-alpha-glucan branching enzyme (glycogen -> bglycogen)
1243 : GLCATr : 1000.0 : -1000.0 : D-glucose O-acetyltransferase
1244 : G6PDH2r : 1000.0 : -1000.0 : Glucose 6-phosphate dehydrogenase
1245 : FE2tpp : 1000.0 : 0.0 : Iron (+2) transport in via permease (no H+)
1246 : G6PP : 1000.0 : 0.0 : Glucose-6-phosphate phosphatase
1247 : G6Pt6_2pp : 1000.0 : 0.0 : Glucose-6-phosphate transport via phosphate antiport (periplasm)
1248 : G6Ptex : 1000.0 : -1000.0 : Glucose 6-phosphate transport via diffusion (extracellular to periplasm)
1249 : GAL1PPpp : 1000.0 : 0.0 : D-galactose 1-phosphatase
1250 : GLCDpp : 1000.0 : 0.0 : Glucose dehydrogenase (ubiquinone-8 as acceptor) (periplasm)
1251 : FE3DCITabcpp : 1000.0 : 0.0 : Iron transport from ferric-dicitrate via ABC system (periplasm)
1252 : GLCNt2rpp : 1000.0 : -1000.0 : D-gluconate transport via proton symport, reversible (periplasm)
1253 : GAL1Ptex : 1000.0 : -1000.0 : D-galactose 1-phosphate transport via diffusion (extracellular to periplasm)
1254 : GALBDtex : 1000.0 : -1000.0 : Beta D-galactose transport via diffusion (extracellular to periplasm)
1255 : GALCTD : 1000.0 : 0.0 : Galactarate dehydratase
1256 : GALCTLO : 1000.0 : 0.0 : L-galactonate oxidoreductase
1257 : GALCTND : 1000.0 : 0.0 : Galactonate dehydratase
1258 : GLCNtex : 1000.0 : -1000.0 : D-gluconate transport via diffusion (extracellular to periplasm)
1259 : GLCP : 1000.0 : 0.0 : Glycogen phosphorylase
1260 : GLCP2 : 1000.0 : 0.0 : Glycogen phosphorylase
1261 : GALCTNLt2pp : 1000.0 : 0.0 : L-galactonate transport via proton symport (periplasm)
1262 : FE3DCITtonex : 1000.0 : 0.0 : Ferric-dicitrate transport via ton system (extracellular)
1263 : GALCTNLtex : 1000.0 : -1000.0 : L-galactonate transport via diffusion (extracellular to periplasm)
1264 : GALCTNt2pp : 1000.0 : 0.0 : D-galactonate transport via proton symport (periplasm)
1265 : GALCTNtex : 1000.0 : -1000.0 : D-galactonate transport via diffusion (extracellular to periplasm)
1266 : GALCTt2rpp : 1000.0 : -1000.0 : D-galactarte transport via proton symport, reversible (periplasm)
1267 : GLCRAL : 1000.0 : 0.0 : 5-dehydro-4-deoxyglucarate aldolase
1268 : GLCRD : 1000.0 : 0.0 : Glucarate dehydratase
1269 : GLCRt2rpp : 1000.0 : -1000.0 : D-glucarate transport via proton symport, reversible (periplasm)
1270 : GALCTtex : 1000.0 : -1000.0 : D-galactarte transport via diffusion (extracellular to periplasm)
1271 : FE3DHBZR : 1000.0 : 0.0 : Release of Fe(III) from ferric 2,3-dihydroxybenzoylserine
1272 : GALKr : 1000.0 : -1000.0 : Galactokinase
1273 : GALM2pp : 1000.0 : 0.0 : Aldose-1-epimerase
1274 : GALS3 : 1000.0 : 0.0 : A-galactosidase (melibiose)
1275 : GLCRtex : 1000.0 : -1000.0 : D-glucarate transport via diffusion (extracellular to periplasm)
1276 : GLCS1 : 1000.0 : 0.0 : Glycogen synthase (ADPGlc)
1277 : GLCTR1 : 1000.0 : 0.0 : Glucosyltransferase I (LPS core synthesis)
1278 : GLCTR2 : 1000.0 : 0.0 : Glucosyltransferase II (LPS core synthesis)
1279 : GALT1 : 1000.0 : 0.0 : Galactosyltransferase I (LPS core synthesis)
1280 : FE3DHBZSabcpp : 1000.0 : 0.0 : Ferric 2,3-dihydroxybenzoylserine transport via ABC system (periplasm)
1281 : GALTptspp : 1000.0 : 0.0 : Galactitol transport via PEP:Pyr PTS (periplasm)
1282 : GLCTR3 : 1000.0 : 0.0 : Glucosyltransferase III (LPS core synthesis)
1283 : FE3DHBZStonex : 1000.0 : 0.0 : Ferric 2,3-dihydroxybenzoylserine transport via ton system (extracellular)
1284 : GLCUR1Ptex : 1000.0 : -1000.0 : D-glucuronate 1-phosphate transport via diffusion (extracellular to periplasm)
1285 : GALTtex : 1000.0 : -1000.0 : Galactitol transport via diffusion (extracellular to periplasm)
1286 : GLCURt2rpp : 1000.0 : -1000.0 : D-glucuronate transport via proton symport, reversible (periplasm)
1287 : GLCURtex : 1000.0 : -1000.0 : D-glucuronat transport via diffusion (extracellular to periplasm)
1288 : GLCabcpp : 1000.0 : 0.0 : D-glucose transport via ABC system (periplasm)
1289 : GALURt2rpp : 1000.0 : -1000.0 : D-galacturonate transport via proton symport, reversible (periplasm)
1290 : GALURtex : 1000.0 : -1000.0 : D-galacturonate transport via diffusion (extracellular to periplasm)
1291 : GALUi : 1000.0 : 0.0 : UTP-glucose-1-phosphate uridylyltransferase (irreversible)
1292 : GLCptspp : 1000.0 : 0.0 : D-glucose transport via PEP:Pyr PTS (periplasm)
1293 : FE3HOXR1 : 1000.0 : 0.0 : Fe(III)hydroxamate reductase
1294 : GLCt2pp : 1000.0 : 0.0 : D-glucose transport in via proton symport (periplasm)
1295 : GALabcpp : 1000.0 : 0.0 : D-galactose transport via ABC system (periplasm)
1296 : FE3HOXR2 : 1000.0 : 0.0 : Fe(III)hydroxamate reductase
1297 : GLCtex_copy1 : 1000.0 : -1000.0 : Glucose transport via diffusion (extracellular to periplasm)
1298 : FE3HOXR3 : 1000.0 : 0.0 : Fe(III)hydroxamate reductase
1299 : GLCtex_copy2 : 1000.0 : 0.0 : Glucose transport via diffusion (extracellular to periplasm)
1300 : GLDBRAN2 : 1000.0 : 0.0 : Glycogen debranching enzyme (bglycogen -> glycogen)
1301 : FE3HOXUtex : 1000.0 : 0.0 : Fe(III)hydroxamate unloaded secretion
1302 : GLGC : 1000.0 : 0.0 : Glucose-1-phosphate adenylyltransferase
1303 : FE3HOXUtpp : 1000.0 : 0.0 : Fe(III)hydroxamate unloaded secretion (extracellular)
1304 : GLNS : 1000.0 : 0.0 : Glutamine synthetase
1305 : FE3HOXabcpp : 1000.0 : 0.0 : Ferric-dicitrate transport via ABC system (periplasm)
1306 : GLNTRS : 1000.0 : 0.0 : Glutaminyl-tRNA synthetase
1307 : FE3HOXexs : 1000.0 : 0.0 : Fe(III) hydroxamate Fe-loading reaction (spontaneaous)
1308 : GLNabcpp : 1000.0 : 0.0 : L-glutamine transport via ABC system (periplasm)
1309 : GLNtex : 1000.0 : -1000.0 : L-glutamine transport via diffusion (extracellular to periplasm)
1310 : GLTPD : 1000.0 : -1000.0 : Galactitol-1-phosphate dehydrogenase
1311 : GLU5K : 1000.0 : 0.0 : Glutamate 5-kinase
1312 : GLUABUTt7pp : 1000.0 : -1000.0 : 4-aminobutyrate/glutamate antiport (periplasm)
1313 : GALt2pp : 1000.0 : 0.0 : D-galactose transport in via proton symport (periplasm)
1314 : GALtex : 1000.0 : -1000.0 : D-galactose transport via diffusion (extracellular to periplasm)
1315 : GAM6Pt6_2pp : 1000.0 : 0.0 : D-Glucosamine 6-phosphate transport via phosphate antiport (periplasm)
1316 : GAMAN6Ptex : 1000.0 : -1000.0 : D-glucosamine 6-phosphate transport via diffusion (extracellular to periplasm)
1317 : GAMptspp : 1000.0 : 0.0 : D-glucosamine transport via PEP:Pyr PTS (periplasm)
1318 : GAMtex : 1000.0 : -1000.0 : D-glucosamine transport via diffusion (extracellular to periplasm)
1319 : GAPD : 1000.0 : -1000.0 : Glyceraldehyde-3-phosphate dehydrogenase
1320 : GLUCYS : 1000.0 : 0.0 : Gamma-glutamylcysteine synthetase
1321 : GLUDC : 1000.0 : 0.0 : Glutamate Decarboxylase
1322 : GLUDy : 1000.0 : -1000.0 : Glutamate dehydrogenase (NADP)
1323 : GLUN : 1000.0 : 0.0 : Glutaminase
1324 : GLUNpp : 1000.0 : 0.0 : Glutaminase
1325 : GLUPRT : 1000.0 : 0.0 : Glutamine phosphoribosyldiphosphate amidotransferase
1326 : GLUR : 1000.0 : -1000.0 : Glutamate racemase
1327 : GARFT : 1000.0 : -1000.0 : Phosphoribosylglycinamide formyltransferase
1328 : FE3HOXtonex : 1000.0 : 0.0 : Fe(III)hydroxamine transport via ton system (extracellular)
1329 : GART : 1000.0 : 0.0 : GAR transformylase-T
1330 : GLUSy : 1000.0 : 0.0 : Glutamate synthase (NADPH)
1331 : GLUTRR : 1000.0 : 0.0 : Glutamyl-tRNA reductase
1332 : GLUTRS : 1000.0 : 0.0 : Glutamyl-tRNA synthetase
1333 : GLUabcpp : 1000.0 : 0.0 : L-glutamate transport via ABC system (periplasm)
1334 : GBBTNtex : 1000.0 : -1000.0 : Gamma-butyrobetaine transport via diffusion (extracellular to periplasm)
1335 : GCALDD : 1000.0 : 0.0 : Glycolaldehyde dehydrogenase
1336 : GDMANE : 1000.0 : 0.0 : GDP-4-dehydro-6-deoxy-D-mannose epimerase
1337 : GLUt2rpp : 1000.0 : -1000.0 : L-glutamate transport via proton symport, reversible (periplasm)
1338 : FE3Ri : 1000.0 : 0.0 : Fe(III) reduction
1339 : GLUt4pp : 1000.0 : 0.0 : Na+/glutamate symport (periplasm)
1340 : GLUtex : 1000.0 : -1000.0 : L-glutamate transport via diffusion (extracellular to periplasm)
1341 : GDPDPK : 1000.0 : 0.0 : GDP diphosphokinase
1342 : GDPMNH : 1000.0 : 0.0 : GDP-mannose mannosyl hydrolase
1343 : GLXCL : 1000.0 : 0.0 : Glyoxalate carboligase
1344 : FE3abcpp : 1000.0 : 0.0 : Iron (III) transport via ABC system (periplasm to cytoplasm)
1345 : GLYALDtex : 1000.0 : -1000.0 : Glyceraldehyde transport via diffusion (extracellular to periplasm)
1346 : GDPMNP : 1000.0 : 0.0 : GDP-mannose phyrophosphatase
1347 : GDPTPDP : 1000.0 : 0.0 : Guanosine 3'-diphosphate 5'-triphosphate 3'-diphosphatase
1348 : GLYALDtpp : 1000.0 : -1000.0 : Glyceraldehyde facilitated diffusion (periplasm)
1349 : GDPtex : 1000.0 : -1000.0 : GDP transport via diffusion (extracellular to periplasm)
1350 : FE3tex : 1000.0 : -1000.0 : Iron (III) transport via diffusion (extracellular to periplasm)
1351 : GF6PTA : 1000.0 : 0.0 : Glutamine-fructose-6-phosphate transaminase
1352 : GGGABADr : 1000.0 : -1000.0 : Gamma-glutamyl-gamma aminobutyric acid dehydrogenase
1353 : GGGABAH : 1000.0 : 0.0 : Gamma-glutamyl-gamma-aminobutyric acid hydrolase
1354 : GGPTRCO : 1000.0 : 0.0 : Gamma glutamyl putrescine oxidase
1355 : GLYAT : 1000.0 : -1000.0 : Glycine C-acetyltransferase
1356 : GLYBabcpp : 1000.0 : 0.0 : Glycine betaine transport via ABC system (periplasm)
1357 : GLYBt2pp : 1000.0 : 0.0 : Glycine betaine transport via proton symport (periplasm)
1358 : GLYBtex : 1000.0 : -1000.0 : Glycine betaine transport via diffusion (extracellular to periplasm)
1359 : GLYC2Pabcpp : 1000.0 : 0.0 : Sn-Glycerol 2-phosphate transport via ABC system (periplasm)
1360 : GLYC2Ptex : 1000.0 : -1000.0 : Glycerol-2-phosphate transport via diffusion (extracellular to periplasm)
1361 : GLYC3Pabcpp : 1000.0 : 0.0 : Sn-Glycerol 3-phosphate transport via ABC system (periplasm)
1362 : FECRMR1 : 1000.0 : 0.0 : Ferrichrome reductase
1363 : GLYC3Pt6pp : 1000.0 : 0.0 : Glycerol-3-phosphate : phosphate antiporter (periplasm)
1364 : GLYC3Ptex : 1000.0 : -1000.0 : Glycerol-3-phosphate transport via diffusion (extracellular to periplasm)
1365 : GTPDPDP : 1000.0 : 0.0 : Guanosine-5'-triphosphate,3'-diphosphate diphosphatase
1366 : GLYCAt2rpp : 1000.0 : -1000.0 : D-glycerate transport via proton symport, reversible (periplasm)
1367 : GTPDPK : 1000.0 : 0.0 : GTP diphosphokinase
1368 : FECRMR2 : 1000.0 : 0.0 : Ferrichrome reductase
1369 : GTPHs : 1000.0 : 0.0 : GTP amine hydrolysis (spontaneous)
1370 : GLYCAtex : 1000.0 : -1000.0 : D-glycerate transport via diffusion (extracellular to periplasm)
1371 : GLYCDx : 1000.0 : 0.0 : Glycerol dehydrogenase
1372 : GLYCK : 1000.0 : 0.0 : Glycerate kinase
1373 : GTPtex : 1000.0 : -1000.0 : GTP transport via diffusion (extracellular to periplasm)
1374 : GUACYC : 1000.0 : 0.0 : Guanylate cyclase
1375 : GLYCK2 : 1000.0 : 0.0 : Glycerate kinase
1376 : FECRMR3 : 1000.0 : 0.0 : Ferrichrome reductase
1377 : GLYCL : 1000.0 : 0.0 : Glycine Cleavage System
1378 : GLYCLTDx : 1000.0 : 0.0 : Glycolate dehydrogenase (NAD)
1379 : GLYCLTDy : 1000.0 : 0.0 : Glycolate dehydrogenase (NADP)
1380 : GUAD : 1000.0 : 0.0 : Guanine deaminase
1381 : GUAPRT : 1000.0 : 0.0 : Guanine phosphoribosyltransferase
1382 : GUAt2pp : 1000.0 : 0.0 : Guanine transport in via proton symport (periplasm)
1383 : GUAtex : 1000.0 : -1000.0 : Guanine transport via diffusion (extracellular to periplasm)
1384 : GUAtpp : 1000.0 : -1000.0 : Guanine transport via diffusion (periplasm)
1385 : GUI1 : 1000.0 : -1000.0 : Glucuronate isomerase (D-glucuronate)
1386 : GUI2 : 1000.0 : -1000.0 : Glucuronate isomerase (D-galacturonate)
1387 : GUR1PPpp : 1000.0 : 0.0 : Glucuronate 1-phosphate phosphatase (periplasm)
1388 : H2O2tex : 1000.0 : -1000.0 : Hydrogen peroxide transport via diffusion (external)
1389 : H2Otex : 1000.0 : -1000.0 : H2O transport via diffusion (extracellular to periplasm)
1390 : H2Otpp : 1000.0 : -1000.0 : H2O transport via diffusion (periplasm)
1391 : H2SO : 1000.0 : 0.0 : Hydrogen sulfide oxidation
1392 : GLYCLTt2rpp : 1000.0 : -1000.0 : Glycolate transport via proton symport, reversible (periplasm)
1393 : GLYCLTt4pp : 1000.0 : 0.0 : Glycolate transport via sodium symport (periplasm)
1394 : GLYCLTtex : 1000.0 : -1000.0 : Glycolate transport via diffusion (extracellular to periplasm)
1395 : GLYCTO2 : 1000.0 : 0.0 : Glycolate oxidase
1396 : GLYCTO3 : 1000.0 : 0.0 : Glycolate oxidase
1397 : GLYCTO4 : 1000.0 : 0.0 : Glycolate oxidase
1398 : GLYCtex : 1000.0 : -1000.0 : Glycerol transport via diffusion (extracellular to periplasm)
1399 : GLYCtpp : 1000.0 : -1000.0 : Glycerol transport via channel (periplasm)
1400 : GLYK : 1000.0 : 0.0 : Glycerol kinase
1401 : H2St1pp : 1000.0 : 0.0 : H2s transport (periplasm)
1402 : H2Stex : 1000.0 : -1000.0 : H2s transport via diffusion (extracellular to periplasm)
1403 : H2tex : 1000.0 : -1000.0 : Hydrogen transport via diffusion (extracellular to periplasm)
1404 : FECRMUtex : 1000.0 : 0.0 : Ferrichrome (minus Fe) secretion (to extracellular)
1405 : H2tpp : 1000.0 : -1000.0 : Hydrogen transport diffusion (periplasm)
1406 : FECRMUtpp : 1000.0 : 0.0 : Ferrichrome (minus Fe) secretion (to periplasm)
1407 : HACD1 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydrogenase (acetoacetyl-CoA)
1408 : HACD2 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydrogenase (3-oxohexanoyl-CoA)
1409 : HACD3 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydrogenase (3-oxooctanoyl-CoA)
1410 : HACD4 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydrogenase (3-oxodecanoyl-CoA)
1411 : HACD5 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydrogenase (3-oxododecanoyl-CoA)
1412 : HACD6 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydrogenase (3-oxotetradecanoyl-CoA)
1413 : GLYOX : 1000.0 : 0.0 : Hydroxyacylglutathione hydrolase
1414 : GLYOX3 : 1000.0 : 0.0 : Glyoxalase III
1415 : GLYTRS : 1000.0 : 0.0 : Glycyl-tRNA synthetase
1416 : GLYt2pp_copy1 : 1000.0 : 0.0 : Glycine transport in via proton symport (periplasm)
1417 : GLYt2pp_copy2 : 1000.0 : -1000.0 : Glycine transport in via proton symport (periplasm)
1418 : HACD7 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydrogenase (3-oxohexadecanoyl-CoA)
1419 : HACD8 : 1000.0 : -1000.0 : 3-hydroxyacyl-CoA dehydrogenase (3-oxooctadecanoyl-CoA), peroxisomal
1420 : HADPCOADH3 : 1000.0 : -1000.0 : 3-hydroxyadipyl-CoA dehydrogenase (NAD+)
1421 : HBZOPT : 1000.0 : 0.0 : Hydroxybenzoate octaprenyltransferase
1422 : HCINNMt2rpp : 1000.0 : -1000.0 : 3-hydroxycinnamic acid transport via proton symport, reversible (periplasm)
1423 : FECRMabcpp : 1000.0 : 0.0 : Ferrichrome transport via ABC system (periplasm)
1424 : HCINNMtex : 1000.0 : -1000.0 : 3-hydroxycinnamic acid transport via diffusion (extracellular to periplasm)
1425 : HCO3E : 1000.0 : -1000.0 : HCO3 equilibration reaction
1426 : HCYSMT : 1000.0 : 0.0 : Homocysteine S-methyltransferase
1427 : GLYt4pp : 1000.0 : 0.0 : Glycine transport in via sodium symport (periplasm)
1428 : GLYtex : 1000.0 : -1000.0 : Glycine transport via diffusion (extracellular to periplasm)
1429 : GMAND : 1000.0 : 0.0 : GDP-D-mannose dehydratase
1430 : HCYSMT2 : 1000.0 : 0.0 : Homocysteine Methyltransferase
1431 : GMHEPAT : 1000.0 : 0.0 : D-glycero-D-manno-hepose 1-phosphate adenyltransferase
1432 : FECRMexs : 1000.0 : 0.0 : Ferrichrome Fe(III)-loading reaction (spontaneous)
1433 : GMHEPK : 1000.0 : 0.0 : D-glycero-D-manno-heptose 7-phosphate kinase
1434 : HDCAtexi : 1000.0 : 0.0 : Hexadecanoate transport via facilitated irreversible diffusion (extracellular to periplasm)
1435 : HDCEAtexi : 1000.0 : 0.0 : Hexadecenoate transport via facilitated irreversible diffusion (extracellular to periplasm)
1436 : HEMEOS : 1000.0 : 0.0 : Heme O synthase
1437 : HEPK1 : 1000.0 : 0.0 : LPS heptose kinase I (LPS core synthesis)
1438 : GMHEPPA : 1000.0 : 0.0 : D-glycero-D-manno-heptose 1,7-bisphosphate phosphatase
1439 : GMPR : 1000.0 : 0.0 : GMP reductase
1440 : HEPK2 : 1000.0 : 0.0 : LPS heptose kinase II (LPS core synthesis)
1441 : HEPT1 : 1000.0 : 0.0 : Heptosyltransferase I (LPS core synthesis)
1442 : FECRMtonex : 1000.0 : 0.0 : Ferrichrome transport via ton system (extracellular)
1443 : GMPS2 : 1000.0 : 0.0 : GMP synthase
1444 : FEENTERR1 : 1000.0 : 0.0 : Fe-enterobactin reduction (Fe(III)-unloading)
1445 : GMPtex : 1000.0 : -1000.0 : GMP transport via diffusion (extracellular to periplasm)
1446 : GND : 1000.0 : 0.0 : Phosphogluconate dehydrogenase
1447 : GNK : 1000.0 : 0.0 : Gluconokinase
1448 : HEPT2 : 1000.0 : 0.0 : Heptosyltransferase II (LPS core synthesis)
1449 : HEPT3 : 1000.0 : 0.0 : Heptosyltransferase III (LPS core synthesis)
1450 : HEPT4 : 1000.0 : 0.0 : Heptosyltransferase IV (LPS core synthesis)
1451 : HETZK : 1000.0 : 0.0 : Hydroxyethylthiazole kinase
1452 : HEX1 : 1000.0 : 0.0 : Hexokinase (D-glucose:ATP)
1453 : HEX4 : 1000.0 : 0.0 : Hexokinase (D-mannose:ATP)
1454 : HEX7 : 1000.0 : 0.0 : Hexokinase (D-fructose:ATP)
1455 : GOFUCR : 1000.0 : 0.0 : GDP-4-oxo-L-fucose reductase
1456 : GP4GH : 1000.0 : 0.0 : Gp4G hydrolase
1457 : GPDDA1 : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphocholine)
1458 : HEXt2rpp : 1000.0 : -1000.0 : Hexanoate transport via proton symport, reversible (periplasm)
1459 : FEENTERR2 : 1000.0 : 0.0 : Fe-enterobactin reduction (Fe(III)-unloading)
1460 : GPDDA1pp : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphocholine)
1461 : GPDDA2 : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphoethanolamine)
1462 : FEENTERR3 : 1000.0 : 0.0 : Fe-enterobactin reduction (Fe(III)-unloading)
1463 : GPDDA2pp : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphoethanolamine)
1464 : HG2abcpp : 1000.0 : 0.0 : Mercury (Hg+2) ABC transporter (periplasm)
1465 : HG2t3pp : 1000.0 : 0.0 : Mercury (Hg+2) transport out via proton antiport (periplasm)
1466 : FEENTERabcpp : 1000.0 : 0.0 : Fe-enterobactin transport via ABC system (periplasm)
1467 : HG2tex : 1000.0 : -1000.0 : Mercury (Hg+2) transport via diffusion (extracellular to periplasm)
1468 : GPDDA3 : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphoserine)
1469 : GPDDA3pp : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphoserine)
1470 : HISTD : 1000.0 : 0.0 : Histidinol dehydrogenase
1471 : FEENTERexs : 1000.0 : 0.0 : Enterobactin Fe(III) binding (spontaneous)
1472 : HISTP : 1000.0 : 0.0 : Histidinol-phosphatase
1473 : HISTRS : 1000.0 : 0.0 : Histidyl-tRNA synthetase
1474 : GPDDA4 : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphoglycerol)
1475 : HISabcpp : 1000.0 : 0.0 : L-histidine transport via ABC system (periplasm)
1476 : FEENTERtex : 1000.0 : 0.0 : Enterochelin transport (secretion periplasm)
1477 : GPDDA4pp : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphoglycerol)
1478 : FEENTERtonex : 1000.0 : 0.0 : Fe-enterobactin transport via ton system (extracellular)
1479 : GPDDA5 : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphoinositol)
1480 : GPDDA5pp : 1000.0 : 0.0 : Glycerophosphodiester phosphodiesterase (Glycerophosphoinositol)
1481 : HISt2rpp : 1000.0 : -1000.0 : L-histidine reversible transport via proton symport (periplasm)
1482 : HIStex : 1000.0 : -1000.0 : L-histidine transport via diffusion (extracellular to periplasm)
1483 : HKNDDH : 1000.0 : 0.0 : 2-hydroxy-6-ketonona-2,4-dienedioic acid hydrolase
1484 : HKNTDH : 1000.0 : 0.0 : 2-hydroxy-6-ketononotrienedioate hydrolase
1485 : HMBS : 1000.0 : 0.0 : Hydroxymethylbilane synthase
1486 : HMPK1 : 1000.0 : 0.0 : Hydroxymethylpyrimidine kinase (ATP)
1487 : HOMt2pp : 1000.0 : 0.0 : L-homoserineserine efflux via proton symport
1488 : GRTT : 1000.0 : 0.0 : Geranyltranstransferase
1489 : GRXR : 1000.0 : 0.0 : Glutaredoxin reductase
1490 : FEENTERtpp : 1000.0 : 0.0 : Enterochelin transport (secretion)
1491 : GSNK : 1000.0 : 0.0 : Guanosine kinase
1492 : HOMtex : 1000.0 : -1000.0 : L-homoserine transport via diffusion (extracellular to periplasm)
1493 : GSNt2pp : 1000.0 : 0.0 : Guanosine transport in via proton symport (periplasm)
1494 : FEOXAMR1 : 1000.0 : 0.0 : Ferroxamine reductase
1495 : GSNtex : 1000.0 : -1000.0 : Guanosine transport via diffusion (extracellular to periplasm)
1496 : FEOXAMR2 : 1000.0 : 0.0 : Ferroxamine reductase
1497 : FEOXAMR3 : 1000.0 : 0.0 : Ferroxamine reductase
1498 : GSPMDA : 1000.0 : 0.0 : Glutathionylspermidine amidase
1499 : FEOXAMUtex : 1000.0 : 0.0 : Ferroxamine (minus Fe3) secretion (to extracellular)
1500 : GSPMDS : 1000.0 : 0.0 : Glutathionylspermidine synthetase
1501 : FEOXAMUtpp : 1000.0 : 0.0 : Ferroxamine (minus Fe3) secretion (to periplasm)
1502 : GTHOXtex : 1000.0 : -1000.0 : Glutathione (ox) transport via diffusion (extracellular to periplasm)
1503 : HOPNTAL : 1000.0 : 0.0 : 4-hydroxy-2-oxopentanoate aldolase
1504 : GTHOr : 1000.0 : -1000.0 : Glutathione oxidoreductase
1505 : FEOXAMabcpp : 1000.0 : 0.0 : Ferroxamine transport via ABC system (periplasm)
1506 : GTHPi : 1000.0 : 0.0 : Glutathione peridoxase
1507 : HPPK2 : 1000.0 : 0.0 : 6-hydroxymethyl-dihydropterin pyrophosphokinase
1508 : GTHRDHpp : 1000.0 : 0.0 : Glutathione hydralase (periplasmic)
1509 : FEOXAMexs : 1000.0 : 0.0 : Ferroxamine Fe3-loading reaction (spontaneous)
1510 : GTHRDabc2pp : 1000.0 : 0.0 : Glutathione export via ABC system (cytoplasm to periplasm)
1511 : HPPPNDO : 1000.0 : 0.0 : 2,3-dihydroxypheylpropionate 1,2-dioxygenase
1512 : HPPPNt2rpp : 1000.0 : -1000.0 : 3-(3-hydroxyphenyl)propionate transport via proton symport, reversible (periplasm)
1513 : FEOXAMtonex : 1000.0 : 0.0 : Ferroxamine transport via ton system (extracellular)
1514 : HPPPNtex : 1000.0 : -1000.0 : 3-(3-hydroxyphenyl)propionate transport via diffusion (extracellular to periplasm)
1515 : HPYRI : 1000.0 : -1000.0 : Hydroxypyruvate isomerase
1516 : HPYRRx : 1000.0 : 0.0 : Hydroxypyruvate reductase (NADH)
1517 : HPYRRy : 1000.0 : 0.0 : Hydroxypyruvate reductase (NADPH)
1518 : HSDy : 1000.0 : -1000.0 : Homoserine dehydrogenase (NADPH)
1519 : GTHRDabcpp : 1000.0 : 0.0 : Reduced glutathione via ABC system (periplasm)
1520 : GTHRDtex : 1000.0 : -1000.0 : Glutathione transport via diffusion (extracellular to periplasm)
1521 : GTHS : 1000.0 : 0.0 : Glutathione synthetase
1522 : GTPCI : 1000.0 : 0.0 : GTP cyclohydrolase I
1523 : GTPCII2 : 1000.0 : 0.0 : GTP cyclohydrolase II (25drapp)
1524 : FEROpp : 1000.0 : 0.0 : Ferroxidase
1525 : HSK : 1000.0 : 0.0 : Homoserine kinase
1526 : HSST : 1000.0 : 0.0 : Homoserine O-succinyltransferase
1527 : INStex : 1000.0 : -1000.0 : Inosine transport via diffusion (extracellular to periplasm)
1528 : FESD1s : 1000.0 : 0.0 : Iron-sulfur cluster damage (peroxide, spontaneous)
1529 : IPDDI : 1000.0 : -1000.0 : Isopentenyl-diphosphate D-isomerase
1530 : IPDPS : 1000.0 : 0.0 : 1-hydroxy-2-methyl-2-(E)-butenyl 4-diphosphate reductase (ipdp)
1531 : HSTPT : 1000.0 : 0.0 : Histidinol-phosphate transaminase
1532 : HXAND : 1000.0 : 0.0 : Hypoxanthine dehydrogenase
1533 : HXAtex : 1000.0 : -1000.0 : Hexanoate transport via diffusion (extracellular to periplasm)
1534 : IPMD : 1000.0 : 0.0 : 3-isopropylmalate dehydrogenase
1535 : FESD2s : 1000.0 : 0.0 : Iron-sulfur cluster damage (nitrous oxide, spontaneous)
1536 : IPPMIa : 1000.0 : -1000.0 : 3-isopropylmalate dehydratase
1537 : FESR : 1000.0 : 0.0 : Iron-sulfur cluster repair
1538 : IPPMIb : 1000.0 : -1000.0 : 2-isopropylmalate hydratase
1539 : HXCT : 1000.0 : 0.0 : Acetyl-CoA:hexanoate-CoA transferase
1540 : LIPAabctex : 1000.0 : 0.0 : Lipid A transport via ABC system (periplasm to extracellular)
1541 : HXPRT : 1000.0 : 0.0 : Hypoxanthine phosphoribosyltransferase (Hypoxanthine)
1542 : HYD1pp : 1000.0 : 0.0 : Hydrogenase (ubiquinone-8: 2 protons) (periplasm)
1543 : IPPS : 1000.0 : 0.0 : 2-isopropylmalate synthase
1544 : ISETACabcpp : 1000.0 : 0.0 : Isethionate transport via ABC system (periplasm)
1545 : ISETACtex : 1000.0 : -1000.0 : Isethionate transport via diffusion (extracellular to periplasm)
1546 : K2L4Aabcpp : 1000.0 : 0.0 : KDO(2)-lipid IV A transport via ABC system (periplasm)
1547 : K2L4Aabctex : 1000.0 : 0.0 : KDO(2)-lipid IV A transport via ABC system (periplasm to extracellular)
1548 : KARA1 : 1000.0 : -1000.0 : Ketol-acid reductoisomerase (2,3-dihydroxy-3-methylbutanoate)
1549 : HYD2pp : 1000.0 : 0.0 : Hydrogenase (menaquinone8: 2 protons) (periplasm)
1550 : HYD3pp : 1000.0 : 0.0 : Hydrogenase (Demethylmenaquinone-8: 2 protons) (periplasm)
1551 : LIPOCT : 1000.0 : 0.0 : Lipoyl(octanoyl) transferase
1552 : HYPOE : 1000.0 : 0.0 : Hypothetical enyme
1553 : KARA2 : 1000.0 : -1000.0 : Ketol-acid reductoisomerase (2-Acetolactate)
1554 : KAS14 : 1000.0 : 0.0 : Beta-ketoacyl-ACP synthase
1555 : KAS15 : 1000.0 : 0.0 : Beta-ketoacyl-ACP synthase (2)
1556 : LIPOS : 1000.0 : 0.0 : Lipoate synthase
1557 : KDOCT2 : 1000.0 : 0.0 : 3-deoxy-manno-octulosonate cytidylyltransferase
1558 : KDOPP : 1000.0 : 0.0 : 3-deoxy-manno-octulosonate-8-phosphatase
1559 : HYXNtex : 1000.0 : -1000.0 : Hypoxanthine transport via diffusion (extracellular to periplasm)
1560 : HYXNtpp : 1000.0 : -1000.0 : Hypoxanthine transport (periplasm)
1561 : Htex : 1000.0 : -1000.0 : Proton transport via diffusion (extracellular to periplasm)
1562 : KDOPS : 1000.0 : 0.0 : 3-deoxy -D-manno-octulosonic -acid 8-phosphate synthase
1563 : LIPOt2pp : 1000.0 : 0.0 : Lipoate transport via proton symport (periplasm)
1564 : KG6PDC : 1000.0 : 0.0 : 3-keto-L-gulonate 6-phosphate decarboxylase
1565 : Kabcpp : 1000.0 : 0.0 : Potassium ABC transporter (periplasm)
1566 : Kt2pp : 1000.0 : 0.0 : Potassium transport in via proton symport (periplasm)
1567 : Kt3pp : 1000.0 : 0.0 : Potassium transport out via proton antiport (periplasm)
1568 : Ktex : 1000.0 : -1000.0 : Potassium transport via diffusion (extracellular to periplasm)
1569 : L_LACD2 : 1000.0 : 0.0 : L-Lactate dehydrogenase (ubiquinone)
1570 : I2FE2SR : 1000.0 : 0.0 : ISC [2Fe-2S] regeneration
1571 : I2FE2SS : 1000.0 : 0.0 : ISC [2Fe-2S] Synthesis
1572 : I2FE2SS2 : 1000.0 : 0.0 : ISC [2Fe-2S] Synthesis II
1573 : I2FE2ST : 1000.0 : 0.0 : ISC [2Fe-2S] Transfer
1574 : I4FE4SR : 1000.0 : 0.0 : ISC [4Fe-4S] Reduction
1575 : I4FE4ST : 1000.0 : 0.0 : ISC [4Fe-4S] Transfer
1576 : ICDHyr : 1000.0 : -1000.0 : Isocitrate dehydrogenase (NADP)
1577 : ICHORS_copy1 : 1000.0 : -1000.0 : Isochorismate synthase
1578 : ICHORS_copy2 : 1000.0 : 0.0 : Isochorismate synthase
1579 : ICHORT : 1000.0 : 0.0 : Isochorismatase
1580 : ICL : 1000.0 : 0.0 : Isocitrate lyase
1581 : ICYSDS : 1000.0 : 0.0 : ISC Cysteine desulfuration
1582 : IDOND : 1000.0 : -1000.0 : L-idonate 5-dehydrogenase
1583 : IDOND2 : 1000.0 : 0.0 : L-indonate 5-dehydrogenase (NADP)
1584 : IDONt2rpp : 1000.0 : -1000.0 : L-idonate transport via proton symport, reversible (periplasm)
1585 : L_LACD3 : 1000.0 : 0.0 : L-Lactate dehydrogenase (menaquinone)
1586 : L_LACt2rpp : 1000.0 : -1000.0 : L-lactate reversible transport via proton symport (periplasm)
1587 : L_LACtex : 1000.0 : -1000.0 : L-lactate transport via diffusion (extracellular to periplasm)
1588 : LA4NTpp : 1000.0 : 0.0 : 4-amino-4-deoxy-L-arabinotransferase (LPS lipid A modification, periplasmic face of membrane))
1589 : LACZ : 1000.0 : 0.0 : B-galactosidase
1590 : LACZpp : 1000.0 : 0.0 : B-galactosidase
1591 : LADGMDH : 1000.0 : 0.0 : L-alanyl-gamma-D-glutamyl-meso-diaminopimelate hydrolase
1592 : LALADGLUtex : 1000.0 : -1000.0 : L-alanyl-D-glutamate transport via diffusion (extracellular to periplasm)
1593 : IDONtex : 1000.0 : -1000.0 : L-idonate transport via diffusion (extracellular to periplasm)
1594 : IG3PS : 1000.0 : 0.0 : Imidazole-glycerol-3-phosphate synthase
1595 : LALADGLUtpp : 1000.0 : 0.0 : L-alanyl-D-glutamate transport in via proton symport (periplasm)
1596 : LIPOtex : 1000.0 : -1000.0 : Lipoate transport via diffusion (extracellular to periplasm)
1597 : LALALGLUtex : 1000.0 : -1000.0 : L-alanyl-L-glutamate transport via diffusion (extracellular to periplasm)
1598 : LALALGLUtpp : 1000.0 : 0.0 : L-alanyl-L-glutamate transport in via proton symport (periplasm)
1599 : IGPDH : 1000.0 : 0.0 : Imidazoleglycerol-phosphate dehydratase
1600 : IGPS : 1000.0 : 0.0 : Indole-3-glycerol-phosphate synthase
1601 : LPADSS : 1000.0 : 0.0 : Lipid A disaccaride synthase
1602 : ILETA : 1000.0 : -1000.0 : Isoleucine transaminase
1603 : ILETRS : 1000.0 : 0.0 : Isoleucyl-tRNA synthetase
1604 : ILEabcpp : 1000.0 : 0.0 : L-isoleucine transport via ABC system (periplasm)
1605 : ILEt2rpp : 1000.0 : -1000.0 : L-isoleucine reversible transport via proton symport (periplasm)
1606 : ILEtex : 1000.0 : -1000.0 : L-isoleucine transport via diffusion (extracellular to periplasm)
1607 : IMPC : 1000.0 : -1000.0 : IMP cyclohydrolase
1608 : LALDO2x : 1000.0 : 0.0 : D-Lactaldehyde:NAD+ 1-oxidoreductase
1609 : LALDO3 : 1000.0 : 0.0 : L-Lactaldehyde:NADP+ 1-oxidoreductase
1610 : LALGP : 1000.0 : 0.0 : L-alanyl-gamma-L-glutamate peptidase
1611 : LCADi : 1000.0 : 0.0 : Lactaldehyde dehydrogenase
1612 : LCARR : 1000.0 : -1000.0 : Lacaldehyde reductase (R-propane-1,2-diol forming)
1613 : LCARS : 1000.0 : -1000.0 : Lacaldehyde reductase (S-propane-1,2-diol forming)
1614 : IMPD : 1000.0 : 0.0 : IMP dehydrogenase
1615 : IMPtex : 1000.0 : -1000.0 : IMP transport via diffusion (extracellular to periplasm)
1616 : INDOLEt2pp : 1000.0 : 0.0 : Indole transport via proton symport, irreversible (periplasm)
1617 : INDOLEt2rpp : 1000.0 : -1000.0 : Indole transport via proton symport, reversible (periplasm)
1618 : INDOLEtex : 1000.0 : -1000.0 : Indole transport via diffusion (extracellular to periplasm)
1619 : INOSTt4pp : 1000.0 : 0.0 : Na+/myo-inositol symporter (periplasm)
1620 : INSH : 1000.0 : 0.0 : Inosine hydrolase
1621 : INSK : 1000.0 : 0.0 : Insosine kinase
1622 : INSTtex : 1000.0 : -1000.0 : Inositol transport via diffusion (extracellular to periplasm)
1623 : LCTSt3ipp : 1000.0 : 0.0 : Lactose transport via proton aniport (periplasm)
1624 : LCTStex : 1000.0 : -1000.0 : Lactose transport via diffusion (extracellular to periplasm)
1625 : LCTStpp : 1000.0 : -1000.0 : Lactose transport via proton symport (periplasm)
1626 : INSt2pp_copy1 : 1000.0 : 0.0 : Inosine transport in via proton symport (periplasm)
1627 : LDH_D : 1000.0 : -1000.0 : D-lactate dehydrogenase
1628 : LPLIPAL1A120pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C12:0) (periplasm)
1629 : LDH_D2 : 1000.0 : 0.0 : D-lactate dehydrogenase
1630 : LEUTAi : 1000.0 : 0.0 : Leucine transaminase (irreversible)
1631 : LEUTRS : 1000.0 : 0.0 : Leucyl-tRNA synthetase
1632 : INSt2pp_copy2 : 1000.0 : -1000.0 : Inosine transport in via proton symport (periplasm)
1633 : LEUabcpp : 1000.0 : 0.0 : L-leucine transport via ABC system (periplasm)
1634 : LPLIPAL1A140pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C14:0) (periplasm)
1635 : LEUt2rpp : 1000.0 : -1000.0 : L-leucine reversible transport via proton symport (periplasm)
1636 : LEUtex : 1000.0 : -1000.0 : L-leucine transport via diffusion (extracellular to periplasm)
1637 : LYStex : 1000.0 : -1000.0 : L-lysine transport via diffusion (extracellular to periplasm)
1638 : LYXI : 1000.0 : 0.0 : Lyxose isomerase
1639 : LGTHL : 1000.0 : 0.0 : Lactoylglutathione lyase
1640 : LPLIPAL1A141pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C14:1) (periplasm)
1641 : LIPACabcpp : 1000.0 : 0.0 : Lipid (cold) A transport via ABC system (periplasm)
1642 : LIPAHT2ex : 1000.0 : 0.0 : Core oligosaccharide lipid A:hexadecanoate transferase (n-C16:0) (extracellular membrane)
1643 : LIPAHTex : 1000.0 : 0.0 : Lipid A:hexadecanoate transferase (n-C16:0) (extracellular membrane)
1644 : LIPAMPL : 1000.0 : 0.0 : Lipoyl-adenylate protein ligase
1645 : LIPATPT : 1000.0 : 0.0 : Lipoate-ATP adenylate transferase
1646 : LIPAabcpp : 1000.0 : 0.0 : Lipid A transport via ABC system (periplasm)
1647 : LYXt2pp : 1000.0 : 0.0 : L-Lyxose transport via proton symport (periplasm)
1648 : LYXtex : 1000.0 : -1000.0 : L-Lyxose transport via diffusion (extracellular to periplasm)
1649 : M1PD : 1000.0 : -1000.0 : Mannitol-1-phosphate 5-dehydrogenase
1650 : MACPD : 1000.0 : 0.0 : Malonyl-ACP decarboxylase
1651 : MALCOAMT : 1000.0 : 0.0 : Malonyl-CoA methyltransferase
1652 : MALDDH : 1000.0 : 0.0 : Malate decarboxylating oxidoreductase (decarboxylating)
1653 : MALDt2_2pp : 1000.0 : 0.0 : D-Malate transport via proton symport (2 H) (periplasm)
1654 : LPLIPAL1A160pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C16:0) (periplasm)
1655 : MALDtex : 1000.0 : -1000.0 : D-Malate transport via diffusion (extracellular to periplasm)
1656 : MALS : 1000.0 : 0.0 : Malate synthase
1657 : MALTATr : 1000.0 : -1000.0 : Maltose O-acetyltransferase
1658 : MELIBt2pp : 1000.0 : 0.0 : Melibiose transport in via symport (periplasm)
1659 : LPLIPAL1A161pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C16:1) (periplasm)
1660 : MELIBt3ipp : 1000.0 : 0.0 : Melibiose transport in via antiport (periplasm)
1661 : MELIBtex : 1000.0 : -1000.0 : Melibiose transport via diffusion (extracellular to periplasm)
1662 : MALTHXabcpp : 1000.0 : 0.0 : Maltohexaose transport via ABC system (periplasm)
1663 : MALTHXtexi : 1000.0 : 0.0 : Maltohexaose transport via diffusion (extracellular to periplasm) irreversible
1664 : MALTPTabcpp : 1000.0 : 0.0 : Maltopentaose transport via ABC system (periplasm)
1665 : LPLIPAL1A180pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C18:0) (periplasm)
1666 : MALTPTtexi : 1000.0 : 0.0 : MaltopentaoseMaltotriose transport via diffusion (extracellular to periplasm) irreversible
1667 : MEOHtex : 1000.0 : -1000.0 : Methanol transport via diffusion (extracellular to periplasm)
1668 : MEOHtrpp : 1000.0 : -1000.0 : Methanol reversible transport via diffusion (periplasm)
1669 : MEPCT : 1000.0 : 0.0 : 2-C-methyl-D-erythritol 4-phosphate cytidylyltransferase
1670 : MALTTRabcpp : 1000.0 : 0.0 : Maltotriose transport via ABC system (periplasm)
1671 : MALTTRtexi : 1000.0 : 0.0 : Maltotriose transport via diffusion (extracellular to periplasm) irreversible
1672 : LPLIPAL1A181pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C18:1) (periplasm)
1673 : MALTTTRabcpp : 1000.0 : 0.0 : Maltotetraose transport via ABC system (periplasm)
1674 : MALTTTRtexi : 1000.0 : 0.0 : MaltotetraoseMaltotriose transport via diffusion (extracellular to periplasm) irreversible
1675 : MALTabcpp : 1000.0 : 0.0 : Maltose transport via ABC system (periplasm)
1676 : METAT : 1000.0 : 0.0 : Methionine adenosyltransferase
1677 : METDabcpp : 1000.0 : 0.0 : D-methionine transport via ABC system (periplasm)
1678 : METDtex : 1000.0 : -1000.0 : D-methionine transport via diffusion (extracellular to periplasm)
1679 : METOX1s : 1000.0 : 0.0 : Methionine oxidation (spontaneous)
1680 : METOX2s : 1000.0 : 0.0 : Methionine oxidation 2 (spontaneous)
1681 : MALTptspp : 1000.0 : 0.0 : Maltose transport via PEP:Pyr PTS (periplasm)
1682 : MALTtexi : 1000.0 : 0.0 : MaltoseMaltotriose transport via diffusion (extracellular to periplasm) irreversible
1683 : LPLIPAL1E120pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C12:0) (periplasm)
1684 : MALt2_2pp : 1000.0 : 0.0 : Malate transport via proton symport (2 H) (periplasm)
1685 : MALt2_3pp : 1000.0 : 0.0 : Malate transport via proton symport (3 H) (periplasm)
1686 : METS : 1000.0 : 0.0 : Methionine synthase
1687 : METSOX1abcpp : 1000.0 : 0.0 : L-methionine S-oxide transport via ABC system (periplasm)
1688 : METSOX1tex : 1000.0 : -1000.0 : L-methionine S-oxide diffusion (extracellular)
1689 : MALt3pp : 1000.0 : 0.0 : L-malate transport out via proton antiport (periplasm)
1690 : METSOX2abcpp : 1000.0 : 0.0 : L-methionine R-oxide transport via ABC system (periplasm)
1691 : MALtex : 1000.0 : -1000.0 : Malate transport via diffusion (extracellular to periplasm)
1692 : LPLIPAL1E140pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C14:0) (periplasm)
1693 : MAN1PT2 : 1000.0 : 0.0 : Mannose-1-phosphate guanylyltransferase (GDP)
1694 : MAN6PI : 1000.0 : -1000.0 : Mannose-6-phosphate isomerase
1695 : LPLIPAL1E141pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C14:1) (periplasm)
1696 : MAN6Pt6_2pp : 1000.0 : 0.0 : Mannose-6-phosphate transport via phosphate antiport (periplasm)
1697 : METSOX2tex : 1000.0 : -1000.0 : L-methionine R-oxide diffusion (extracellular)
1698 : LPLIPAL1E160pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C16:0) (periplasm)
1699 : MAN6Ptex : 1000.0 : -1000.0 : Mannose 6-phosphate transport via diffusion (extracellular to periplasm)
1700 : METSOXR1 : 1000.0 : 0.0 : L-methionine-S-oxide reductase
1701 : MANAO : 1000.0 : -1000.0 : Mannonate oxidoreductase
1702 : LPLIPAL1E161pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C16:1) (periplasm)
1703 : MANGLYCptspp : 1000.0 : 0.0 : 2-O-alpha-mannosyl-D-glycerate transport via PEP:Pyr PTS (periplasm)
1704 : MANGLYCtex : 1000.0 : -1000.0 : 2-O-alpha-mannosyl-D-glycerate transport via diffusion (extracellular to periplasm)
1705 : METSOXR2 : 1000.0 : 0.0 : L-methionine-R-sulfoxide reductase
1706 : METTRS : 1000.0 : 0.0 : Methionyl-tRNA synthetase
1707 : LPLIPAL1E180pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C18:0) (periplasm)
1708 : METabcpp : 1000.0 : 0.0 : L-methionine transport via ABC system (periplasm)
1709 : METtex : 1000.0 : -1000.0 : L-methionine transport via diffusion (extracellular to periplasm)
1710 : MANPGH : 1000.0 : 0.0 : 2-O-alpha-mannosyl-6-phosphate-D-glycerate hydrolase
1711 : MANptspp : 1000.0 : 0.0 : D-mannose transport via PEP:Pyr PTS (periplasm)
1712 : MANtex : 1000.0 : -1000.0 : D-mannose transport via diffusion (extracellular to periplasm)
1713 : MCITD : 1000.0 : 0.0 : 2-methylcitrate dehydratase
1714 : MG2t3_2pp : 1000.0 : -1000.0 : Magnesium (Mg+2) transport in/out via proton antiport (periplasm)
1715 : LPLIPAL1E181pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C18:1) (periplasm)
1716 : MG2tex : 1000.0 : -1000.0 : Magnesium (Mg+2) transport via diffusion (extracellular to periplasm)
1717 : MG2tpp : 1000.0 : 0.0 : Magnesium (+2) transport in via diffusion
1718 : MCITL2 : 1000.0 : -1000.0 : Methylisocitrate lyase
1719 : MCITS : 1000.0 : 0.0 : 2-methylcitrate synthase
1720 : MG2uabcpp : 1000.0 : 0.0 : Magnesium (Mg+2) ABC transporter (ubtake, periplasm)
1721 : LPLIPAL1G120pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C12:0) (periplasm)
1722 : MGSA : 1000.0 : 0.0 : Methylglyoxal synthase
1723 : MI1PP : 1000.0 : 0.0 : Myo-inositol 1-phosphatase
1724 : MICITDr : 1000.0 : -1000.0 : 2-methylisocitrate dehydratase
1725 : MCOATA : 1000.0 : -1000.0 : Malonyl-CoA-ACP transacylase
1726 : MCPST : 1000.0 : 0.0 : 3-mercaptopyruvate sulfurtransferase
1727 : MINCYCtex : 1000.0 : -1000.0 : Minocycline transport via diffusion (extracellular to periplasm)
1728 : LPLIPAL1G140pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C14:0) (periplasm)
1729 : MINCYCtpp : 1000.0 : 0.0 : Minocycline transport via TolC system
1730 : MCTP1App : 1000.0 : 0.0 : Murein crosslinking transpeptidase 1A:(A2pm->D-ala) (periplasm)
1731 : MINOHPtexi : 1000.0 : 0.0 : Myo-inositol phosphate transport via diffusion (extracellular to periplasm)
1732 : MCTP1Bpp : 1000.0 : 0.0 : Murein crosslinking transpeptidase 1B:(A2pm->A2pm) (periplasm)
1733 : LPLIPAL1G141pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C14:1) (periplasm)
1734 : MCTP2App : 1000.0 : 0.0 : Murein crosslinking transpeptidase 1A:(A2pm->D-ala) (periplasm)
1735 : MDDCP1pp : 1000.0 : 0.0 : Murein D,D-carboxypeptidase (murein5px4p) (periplasm)
1736 : MDDCP2pp : 1000.0 : 0.0 : Murein D,D-carboxypeptidase (murein5px4px4p) (periplasm)
1737 : MDDCP3pp : 1000.0 : 0.0 : Murein D,D-carboxypeptidase (murein5p5p) (periplasm)
1738 : MLDCP1App : 1000.0 : 0.0 : Murein L,D-carboxypeptidase (murein5px4p) (periplasm)
1739 : MLDCP1Bpp : 1000.0 : 0.0 : Murein L,D-carboxypeptidase (murein4p4p) (periplasm)
1740 : MLDCP2App : 1000.0 : 0.0 : Murein L,D-carboxypeptidase (murein5p5p) (periplasm)
1741 : MLDCP2Bpp : 1000.0 : 0.0 : Murein L,D-carboxypeptidase (murein4p3p) (periplasm)
1742 : MLDCP3App : 1000.0 : 0.0 : Murein L,D-carboxypeptidase (murein5px3p) (periplasm)
1743 : MLDEP1pp : 1000.0 : 0.0 : Murein L,D-endopeptidase (murein3px3p) (periplasm)
1744 : MDDCP4pp : 1000.0 : 0.0 : Murein D,D-carboxypeptidase (murein5p4p) (periplasm)
1745 : MDDCP5pp : 1000.0 : 0.0 : Murein D,D-carboxypeptidase (murein5p3p) (periplasm)
1746 : LPLIPAL1G160pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C16:0) (periplasm)
1747 : MDDEP1pp : 1000.0 : 0.0 : Murein D,D-endopeptidase (murein4px4p) (periplasm)
1748 : MDDEP2pp : 1000.0 : 0.0 : Murein D,D-endopeptidase (murein3px4p) (periplasm)
1749 : MLDEP2pp : 1000.0 : 0.0 : Murein L,D-endopeptidase (murein5px3p) (periplasm)
1750 : MLTG1 : 1000.0 : 0.0 : Maltodextrin glucosidase (maltotriose)
1751 : MLTG2 : 1000.0 : 0.0 : Maltodextrin glucosidase (maltotetraose)
1752 : MDDEP3pp : 1000.0 : 0.0 : Murein D,D-endopeptidase (murein5px4p) (periplasm)
1753 : MDDEP4pp : 1000.0 : 0.0 : Murein D,D-endopeptidase (murein4px4px4p) (periplasm)
1754 : LPLIPAL1G161pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C16:1) (periplasm)
1755 : MDH : 1000.0 : -1000.0 : Malate dehydrogenase
1756 : MLTG3 : 1000.0 : 0.0 : Maltodextrin glucosidase (maltopentaose)
1757 : MLTG4 : 1000.0 : 0.0 : Maltodextrin glucosidase (maltohexaose)
1758 : MDH2 : 1000.0 : 0.0 : Malate dehydrogenase (ubiquinone 8 as acceptor)
1759 : LPLIPAL1G180pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C18:0) (periplasm)
1760 : MDH3 : 1000.0 : 0.0 : Malate dehydrogenase (menaquinone 8 as acceptor)
1761 : MLTG5 : 1000.0 : 0.0 : Maltodextrin glucosidase (maltoheptaose)
1762 : MLTGY1pp : 1000.0 : 0.0 : Murein lytic transglycosylase (murein4p4p) (periplasm)
1763 : MLTGY2pp : 1000.0 : 0.0 : Murein lytic transglycosylase (murein4p3p) (periplasm)
1764 : MLTGY3pp : 1000.0 : 0.0 : Murein lytic transglycosylase (murein3p3p) (periplasm)
1765 : MLTGY4pp : 1000.0 : 0.0 : Murein lytic transglycosylase (murein4px4p4p) (periplasm)
1766 : ME1 : 1000.0 : 0.0 : Malic enzyme (NAD)
1767 : ME2 : 1000.0 : 0.0 : Malic enzyme (NADP)
1768 : MECDPDH5 : 1000.0 : 0.0 : 2C-methyl-D-erythritol 2,4 cyclodiphosphate dehydratase
1769 : MECDPS : 1000.0 : 0.0 : 2-C-methyl-D-erythritol 2,4-cyclodiphosphate synthase
1770 : MLTP1 : 1000.0 : -1000.0 : Maltodextrin phosphorylase (maltopentaose)
1771 : MLTP2 : 1000.0 : -1000.0 : Maltodextrin phosphorylase (maltohexaose)
1772 : MLTP3 : 1000.0 : -1000.0 : Maltodextrin phosphorylase (maltoheptaose)
1773 : MMCD : 1000.0 : 0.0 : Methylmalonyl-CoA decarboxylase
1774 : MMETt2pp : 1000.0 : 0.0 : S-methylmethionine permease (periplasm)
1775 : LPLIPAL1G181pp : 1000.0 : 0.0 : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C18:1) (periplasm)
1776 : MMETtex : 1000.0 : -1000.0 : S-methyl-L-methionine transport via diffusion (extracellular to periplasm)
1777 : MMM : 1000.0 : 0.0 : Methylmalonyl-CoA mutase
1778 : MOADSUx : 1000.0 : 0.0 : MoaD sulfuration (nadh, assumed)
1779 : MOAT : 1000.0 : 0.0 : 3-deoxy-D-manno-octulosonic acid transferase
1780 : MN2t3pp : 1000.0 : 0.0 : Manganese (Mn+2) transport out via proton antiport (periplasm)
1781 : LPLIPAL2A120 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C12:0)
1782 : MN2tpp : 1000.0 : 0.0 : Manganese transport in via permease (no H+)
1783 : MOAT2 : 1000.0 : 0.0 : 3-deoxy-D-manno-octulosonic acid transferase
1784 : LPLIPAL2A140 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C14:0)
1785 : MOAT3C : 1000.0 : 0.0 : 3-deoxy-D-manno-octulosonic acid transferase III (LPS core biosynthesis)
1786 : MN6PP : 1000.0 : 0.0 : Mannose 6-phosphate phosphatase
1787 : LPLIPAL2A141 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C14:1)
1788 : MNLptspp : 1000.0 : 0.0 : Mannitol transport via PEP:Pyr PTS (periplasm)
1789 : MOBDabcpp : 1000.0 : 0.0 : Molybdate transport via ABC system (periplasm)
1790 : MOBDtex : 1000.0 : -1000.0 : Molybdate transport via diffusion (extracellular to periplasm)
1791 : LPLIPAL2A160 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C16:0)
1792 : MOCDS : 1000.0 : 0.0 : Molybdopterin cytidine dinucleotide synthase
1793 : MOCOS : 1000.0 : 0.0 : Molybdenum cofactor synthase
1794 : MOGDS : 1000.0 : 0.0 : Molybdopterin guanine dinucleotide synthase
1795 : MOHMT : 1000.0 : 0.0 : 3-methyl-2-oxobutanoate hydroxymethyltransferase
1796 : MOX : 1000.0 : -1000.0 : Malate oxidase
1797 : MPTAT : 1000.0 : 0.0 : Molybdopterin adenylyltransferase
1798 : MPTG : 1000.0 : 0.0 : Murein polymerizing transglycosylase
1799 : MNLtex : 1000.0 : -1000.0 : Mannitol transport via diffusion (extracellular to periplasm)
1800 : MNNH : 1000.0 : 0.0 : D-mannonate hydrolyase
1801 : MNt2pp : 1000.0 : 0.0 : Manganese (Mn+2) transport in via proton symport (periplasm)
1802 : MNtex : 1000.0 : -1000.0 : Manganese (Mn+2) transport via diffusion (extracellular to periplasm)
1803 : NDPK6 : 1000.0 : -1000.0 : Nucleoside-diphosphate kinase (ATP:dUDP)
1804 : MPTG2 : 1000.0 : 0.0 : Murein polymerizing transglycosylase 2 (three linked units)
1805 : MPTS : 1000.0 : 0.0 : Molybdopterin synthase
1806 : MPTSS : 1000.0 : 0.0 : Molybdopterin synthase sulfurylase
1807 : MSAR : 1000.0 : 0.0 : Malonic semialdehyde reductase
1808 : NDPK7 : 1000.0 : -1000.0 : Nucleoside-diphosphate kinase (ATP:dCDP)
1809 : NDPK8 : 1000.0 : -1000.0 : Nucleoside-diphosphate kinase (ATP:dADP)
1810 : LPLIPAL2A161 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C16:1)
1811 : NH4tex : 1000.0 : -1000.0 : Ammonia transport via diffusion (extracellular to periplasm)
1812 : NH4tpp : 1000.0 : -1000.0 : Ammonia reversible transport (periplasm)
1813 : NHFRBO : 1000.0 : 0.0 : NADH:flavorubredoxin oxidoreductase
1814 : MSO3abcpp : 1000.0 : 0.0 : Methanesulfonate transport via ABC system (periplasm)
1815 : MSO3tex : 1000.0 : -1000.0 : Methanesulfonate transport via diffusion (extracellular to periplasm)
1816 : MTAN : 1000.0 : 0.0 : Methylthioadenosine nucleosidase
1817 : MTHFC : 1000.0 : -1000.0 : Methenyltetrahydrofolate cyclohydrolase
1818 : MTHFD : 1000.0 : -1000.0 : Methylenetetrahydrofolate dehydrogenase (NADP)
1819 : MTHFR2 : 1000.0 : 0.0 : 5,10-methylenetetrahydrofolate reductase (NADH)
1820 : NI2abcpp : 1000.0 : 0.0 : Nickle (Ni+2) ABC transporter (periplasm)
1821 : NI2t3pp : 1000.0 : 0.0 : Nickle (Ni+2) transport out via proton antiport (periplasm)
1822 : MTHTHFSs : 1000.0 : 0.0 : (2R,4S)-2-methyl-2,3,3,4-tetrahydroxytetrahydrofuran synthesis (spontaneous)
1823 : MTRPOX : 1000.0 : 0.0 : N-methyltryptophan oxidase
1824 : N2Otex : 1000.0 : -1000.0 : Nitrious oxide transport via diffusion (extracellular to periplasm)
1825 : NI2tex : 1000.0 : -1000.0 : Nickel transport via diffusion (extracellular to periplasm)
1826 : LPLIPAL2A180 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C18:0)
1827 : NI2tpp : 1000.0 : 0.0 : Nickel (+2) transport in via permease (no H+)
1828 : NI2uabcpp : 1000.0 : 0.0 : Nickel transport via ABC system (uptake, periplasm)
1829 : N2Otpp : 1000.0 : -1000.0 : Nitrious oxide transport (diffusion)
1830 : NACODA : 1000.0 : 0.0 : N-acetylornithine deacetylase
1831 : NACtex : 1000.0 : -1000.0 : Nicotinic acid transport via diffusion (extracellular to periplasm)
1832 : NACtpp : 1000.0 : 0.0 : Nicotinic acid uptake (periplasm)
1833 : NADDP : 1000.0 : 0.0 : NAD diphosphatase
1834 : NADH10 : 1000.0 : 0.0 : NADH dehydrogenase (menaquinone-8 & 0 protons)
1835 : NADH16pp : 1000.0 : 0.0 : NADH dehydrogenase (ubiquinone-8 & 3 protons) (periplasm)
1836 : NMNAT : 1000.0 : 0.0 : Nicotinamide-nucleotide adenylyltransferase
1837 : NMNDA : 1000.0 : 0.0 : Nicotinamide-nucleotide amidase
1838 : NMNN : 1000.0 : 0.0 : NMN nucleosidase
1839 : NMNPtpp : 1000.0 : 0.0 : NMN permease (periplasm)
1840 : NADH17pp : 1000.0 : 0.0 : NADH dehydrogenase (menaquinone-8 & 3 protons) (periplasm)
1841 : NADH18pp : 1000.0 : 0.0 : NADH dehydrogenase (demethylmenaquinone-8 & 3 protons) (periplasm)
1842 : NMNt7pp : 1000.0 : 0.0 : NMN transport via NMN glycohydrolase (periplasm)
1843 : LPLIPAL2A181 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C18:1)
1844 : NMNtex : 1000.0 : -1000.0 : NMN transport via diffusion (extracellular to periplasm)
1845 : NNAM : 1000.0 : 0.0 : Nicotinamidase
1846 : NADH5 : 1000.0 : 0.0 : NADH dehydrogenase (ubiquinone-8 )
1847 : NADH9 : 1000.0 : 0.0 : NADH dehydrogenase (demethylmenaquinone-8 & 0 protons)
1848 : NADK : 1000.0 : 0.0 : NAD kinase
1849 : NNATr : 1000.0 : -1000.0 : Nicotinate-nucleotide adenylyltransferase
1850 : NNDMBRT : 1000.0 : 0.0 : Nicotinate-nucleotide dimethylbenzimidazole phosphoribosyltransferase
1851 : NADN : 1000.0 : 0.0 : NAD nucleosidase
1852 : LPLIPAL2ATE120 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C12:0)
1853 : NADPHQR2 : 1000.0 : 0.0 : NADPH Quinone Reductase (Ubiquinone-8)
1854 : NADPHQR3 : 1000.0 : 0.0 : NADPH Quinone Reductase (Menaquinone-8)
1855 : NNDPR : 1000.0 : 0.0 : Nicotinate-nucleotide diphosphorylase (carboxylating)
1856 : NO2t2rpp : 1000.0 : -1000.0 : Nitrite transport in via proton symport, reversible (periplasm)
1857 : NO2tex : 1000.0 : -1000.0 : Nitrite transport via diffusion (extracellular to periplasm)
1858 : NADPHQR4 : 1000.0 : 0.0 : NADPH Quinone Reductase (2-Demethylmenaquinone-8)
1859 : NO3R1bpp : 1000.0 : 0.0 : Nitrate reductase (Ubiquinol-8)
1860 : NADPPPS : 1000.0 : 0.0 : NADP phosphatase
1861 : LPLIPAL2ATE140 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C14:0)
1862 : NADS1 : 1000.0 : 0.0 : NAD synthase (nh3)
1863 : NADTRHD : 1000.0 : 0.0 : NAD transhydrogenase
1864 : NAMNPP : 1000.0 : 0.0 : Nicotinic acid mononucleotide pyrophosphorylase
1865 : NAt3_1p5pp : 1000.0 : 0.0 : Sodium proton antiporter (H:NA is 1.5) (periplasm)
1866 : NO3R1pp : 1000.0 : 0.0 : Nitrate reductase (Ubiquinol-8) (periplasm)
1867 : NO3R2bpp : 1000.0 : 0.0 : Nitrate reductase (Menaquinol-8) (periplasm)
1868 : NO3R2pp : 1000.0 : 0.0 : Nitrate reductase (Menaquinol-8) (periplasm)
1869 : NO3t7pp : 1000.0 : 0.0 : Nitrate transport in via nitrite antiport (periplasm)
1870 : NO3tex : 1000.0 : -1000.0 : Nitrate transport via diffusion (extracellular to periplasm)
1871 : NODOx : 1000.0 : 0.0 : Nitric oxide dioxygenase
1872 : NAt3_2pp : 1000.0 : 0.0 : Sodium proton antiporter (H:NA is 2) (periplasm)
1873 : NAt3pp : 1000.0 : 0.0 : Sodium transport out via proton antiport (cytoplasm to periplasm)
1874 : NODOy : 1000.0 : 0.0 : Nitric oxide dioxygenase
1875 : NAtex : 1000.0 : -1000.0 : Sodium transport via diffusion (extracellular to periplasm)
1876 : LPLIPAL2ATE141 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C14:1)
1877 : NDPK1 : 1000.0 : -1000.0 : Nucleoside-diphosphate kinase (ATP:GDP)
1878 : NDPK2 : 1000.0 : -1000.0 : Nucleoside-diphosphate kinase (ATP:UDP)
1879 : NOVBCNtex : 1000.0 : -1000.0 : Novobiocin transport via diffusion (extracellular to periplasm)
1880 : NOVBCNtpp : 1000.0 : 0.0 : Novobiocin transport via TolC system
1881 : NOtex : 1000.0 : -1000.0 : Nitric oxide transport via diffusion (extracellular to periplasm)
1882 : NDPK3 : 1000.0 : -1000.0 : Nucleoside-diphosphate kinase (ATP:CDP)
1883 : NOtpp : 1000.0 : -1000.0 : NO transport (diffusion)
1884 : NDPK4 : 1000.0 : -1000.0 : Nucleoside-diphosphate kinase (ATP:dTDP)
1885 : LPLIPAL2ATE160 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C16:0)
1886 : NDPK5 : 1000.0 : -1000.0 : Nucleoside-diphosphate kinase (ATP:dGDP)
1887 : NTD1 : 1000.0 : 0.0 : 5'-nucleotidase (dUMP)
1888 : NTD10 : 1000.0 : 0.0 : 5'-nucleotidase (XMP)
1889 : NTD10pp : 1000.0 : 0.0 : 5'-nucleotidase (XMP)
1890 : LPLIPAL2ATE161 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C16:1)
1891 : NTD11 : 1000.0 : 0.0 : 5'-nucleotidase (IMP)
1892 : NTD11pp : 1000.0 : 0.0 : 5'-nucleotidase (IMP)
1893 : NTD12 : 1000.0 : 0.0 : 5'-nucleotidase (dIMP)
1894 : NTD12pp : 1000.0 : 0.0 : 5'-nucleotidase (dIMP) (periplasm)
1895 : NTD1pp : 1000.0 : 0.0 : 5'-nucleotidase (dUMP)
1896 : NTD2 : 1000.0 : 0.0 : 5'-nucleotidase (UMP)
1897 : URIC : 1000.0 : 0.0 : Uricase
1898 : NTD2pp : 1000.0 : 0.0 : 5'-nucleotidase (UMP)
1899 : LPLIPAL2ATE180 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C18:0)
1900 : NTD3 : 1000.0 : 0.0 : 5'-nucleotidase (dCMP)
1901 : NTD3pp : 1000.0 : 0.0 : 5'-nucleotidase (dCMP)
1902 : LPLIPAL2ATE181 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C18:1)
1903 : NTD4 : 1000.0 : 0.0 : 5'-nucleotidase (CMP)
1904 : NTD4pp : 1000.0 : 0.0 : 5'-nucleotidase (CMP)
1905 : NTD9pp : 1000.0 : 0.0 : 5'-nucleotidase (GMP)
1906 : NTP1 : 1000.0 : 0.0 : Nucleoside-triphosphatase (ATP)
1907 : NTP10 : 1000.0 : 0.0 : Nucleoside-triphosphatase (ITP)
1908 : NTD5 : 1000.0 : 0.0 : 5'-nucleotidase (dTMP)
1909 : LPLIPAL2ATG120 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C12:0)
1910 : NTD5pp : 1000.0 : 0.0 : 5'-nucleotidase (dTMP)
1911 : NTP11 : 1000.0 : 0.0 : Nucleoside-triphosphatase (dITP)
1912 : NTP12 : 1000.0 : 0.0 : Nucleoside-triphosphatase (XTP)
1913 : NTD6 : 1000.0 : 0.0 : 5'-nucleotidase (dAMP)
1914 : LPLIPAL2ATG140 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C14:0)
1915 : NTD6pp : 1000.0 : 0.0 : 5'-nucleotidase (dAMP)
1916 : NTD7 : 1000.0 : 0.0 : 5'-nucleotidase (AMP)
1917 : NTP3 : 1000.0 : 0.0 : Nucleoside-triphosphatase (GTP)
1918 : NTP3pp : 1000.0 : 0.0 : Nucleoside-triphosphatase (GTP) (periplasm)
1919 : NTD7pp : 1000.0 : 0.0 : 5'-nucleotidase (AMP)
1920 : NTP5 : 1000.0 : 0.0 : Nucleoside-triphosphatase (CTP)
1921 : LPLIPAL2ATG141 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C14:1)
1922 : NTPP1 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (dgtp)
1923 : NTPP10 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (ditp)
1924 : NTD8 : 1000.0 : 0.0 : 5'-nucleotidase (dGMP)
1925 : NTD8pp : 1000.0 : 0.0 : 5'-nucleotidase (dGMP)
1926 : NTD9 : 1000.0 : 0.0 : 5'-nucleotidase (GMP)
1927 : NTPP11 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (xtp)
1928 : NTPP2 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (gtp)
1929 : NTPP3 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (dctp)
1930 : NTPP4 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (ctp)
1931 : NTPP5 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (datp)
1932 : OPMEACPS : 1000.0 : 0.0 : 3-Oxo-pimeloyl-[ACP] methyl ester synthase
1933 : LPLIPAL2ATG160 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C16:0)
1934 : ORNDC : 1000.0 : 0.0 : Ornithine Decarboxylase
1935 : ORNabcpp : 1000.0 : 0.0 : Ornithine transport via ABC system (periplasm)
1936 : NTPP6 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (atp)
1937 : NTPP7 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (dttp)
1938 : NTPP8 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (utp)
1939 : ORNtex : 1000.0 : -1000.0 : Ornithine transport via diffusion (extracellular to periplasm)
1940 : LPLIPAL2ATG161 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C16:1)
1941 : OROTt2_2pp : 1000.0 : 0.0 : Orotate transport via proton symport (2 H) (periplasm)
1942 : OROTtex : 1000.0 : -1000.0 : Orotate transport via diffusion (extracellular to periplasm)
1943 : ORPT : 1000.0 : -1000.0 : Orotate phosphoribosyltransferase
1944 : NTPP9 : 1000.0 : 0.0 : Nucleoside triphosphate pyrophosphorylase (itp)
1945 : NTPTP1 : 1000.0 : 0.0 : Nucleoside triphosphate tripolyhydrolase
1946 : NTPTP2 : 1000.0 : 0.0 : Nucleoside triphosphate tripolyhydrolase
1947 : OXAMTC : 1000.0 : 0.0 : Oxamate transcarbamoylase
1948 : LPLIPAL2ATG180 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C18:0)
1949 : OXCDC : 1000.0 : 0.0 : Oxalyl-CoA decarboxylase
1950 : OXCOAHDH : 1000.0 : 0.0 : Oxepin-CoA hydrolase/ 3-oxo-5,6-dehydrosuberyl-CoA semialdehyde dehydrogenase (NADP+)
1951 : NTRIR2x : 1000.0 : 0.0 : Nitrite Reductase (NADH)
1952 : NTRIR3pp : 1000.0 : 0.0 : Nitrite Reductase (Ubiquinole-8, periplasm)
1953 : NTRIR4pp : 1000.0 : 0.0 : Nitrite Reductase (Menaquinole-8, periplasm)
1954 : OXDHCOAT : 1000.0 : 0.0 : 3-oxo-5,6-dehydrosuberyl-CoA thiolase
1955 : P5CD : 1000.0 : 0.0 : 1-pyrroline-5-carboxylate dehydrogenase
1956 : O16A4COLIPAabctex : 1000.0 : 0.0 : O16 antigen (x4) core oligosaccharide lipid A transport via ABC system (periplasm to extracellular)
1957 : LPLIPAL2ATG181 : 1000.0 : 0.0 : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C18:1)
1958 : O16A4Lpp : 1000.0 : 0.0 : O16 anitgen (x4) ligase (periplasm)
1959 : P5CR : 1000.0 : 0.0 : Pyrroline-5-carboxylate reductase
1960 : PA120abcpp : 1000.0 : 0.0 : Phosphatidate transport via ABC system (n-C12:0, periplasm)
1961 : PA140abcpp : 1000.0 : 0.0 : Phosphatidate transport via ABC system (n-C14:0, periplasm)
1962 : PA141abcpp : 1000.0 : 0.0 : Phosphatidate transport via ABC system (n-C14:1, periplasm)
1963 : O16AP1pp : 1000.0 : 0.0 : O16 antigen polymerase (periplasm)
1964 : O16AP2pp : 1000.0 : 0.0 : O16 antigen polymerase (periplasm)
1965 : O16AP3pp : 1000.0 : 0.0 : O16 antigen polymerase (periplasm)
1966 : O16AT : 1000.0 : 0.0 : Rhamanosyl-N-acetylglucosamyl-undecaprenyl diphosphate O-acetyltransferase (LPS O16 antigen biosynthesis)
1967 : O16AUNDtpp : 1000.0 : 0.0 : O16 antigen (flippase, cytoplasm to periplasm)
1968 : PA160abcpp : 1000.0 : 0.0 : Phosphatidate transport via ABC system (n-C16:0, periplasm)
1969 : LPLIPAL2E120 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C12:0)
1970 : PA161abcpp : 1000.0 : 0.0 : Phosphatidate transport via ABC system (n-C16:1, periplasm)
1971 : PA180abcpp : 1000.0 : 0.0 : Phosphatidate transport via ABC system (n-C18:0, periplasm)
1972 : O16GALFT : 1000.0 : 0.0 : Galactofuranosyltransferase (LPS O16 antigen biosynthesis)
1973 : O16GLCT1 : 1000.0 : 0.0 : Glucosyltransferase I (LPS O16 antigen biosynthesis)
1974 : O16GLCT2 : 1000.0 : 0.0 : Glucosyltransferase II (LPS O16 antigen biosynthesis)
1975 : PA181abcpp : 1000.0 : 0.0 : Phosphatidate transport via ABC system (n-C18:1, periplasm)
1976 : LPLIPAL2E140 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C14:0)
1977 : PACALDt2rpp : 1000.0 : -1000.0 : Phenylacetaldehyde reversible transport via proton symport (periplasm)
1978 : PACALDtex : 1000.0 : -1000.0 : Phenethylacetaldehyde transport via diffusion (extracellular to periplasm)
1979 : PACCOAE : 1000.0 : 0.0 : Ring 1,2-phenylacetyl-CoA epoxidase (NADPH)
1980 : O2Stex : 1000.0 : -1000.0 : Superoxide anion transport via diffusion (extracellular to periplasm)
1981 : O2tex : 1000.0 : -1000.0 : Oxygen transport via diffusion (extracellular to periplasm)
1982 : O2tpp : 1000.0 : -1000.0 : O2 transport via diffusion (periplasm)
1983 : OAADC : 1000.0 : 0.0 : Oxaloacetate decarboxylase
1984 : PACCOAL : 1000.0 : 0.0 : Phenylacetate-CoA ligase
1985 : OBTFL : 1000.0 : 0.0 : 2-Oxobutanoate formate lyase
1986 : LPLIPAL2E141 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C14:1)
1987 : OCBT : 1000.0 : -1000.0 : Ornithine carbamoyltransferase
1988 : OCDCAtexi : 1000.0 : 0.0 : Octadecanoate transport via facilitated irreversible diffusion (extracellular to periplasm)
1989 : PANTS : 1000.0 : 0.0 : Pantothenate synthase
1990 : PAPA120 : 1000.0 : 0.0 : Phosphatidate phosphatase (n-C12:0)
1991 : PAPA120pp : 1000.0 : 0.0 : Phosphatidate phosphatase (periplasmic, n-C12:0)
1992 : PAPA140 : 1000.0 : 0.0 : Phosphatidate phosphatase (n-C14:0)
1993 : OCDCEAtexi : 1000.0 : 0.0 : Octadecenoate (n-C18:1) transport via facilitated irreversible diffusion (extracellular to periplasm)
1994 : OCTAtex : 1000.0 : -1000.0 : Octanoate transport via diffusion (extracellular to periplasm)
1995 : OCTDPS : 1000.0 : 0.0 : Octaprenyl pyrophosphate synthase
1996 : OCTNLL : 1000.0 : 0.0 : Octanoate non-lipoylated apo domain ligase
1997 : PAPA140pp : 1000.0 : 0.0 : Phosphatidate phosphatase (periplasmic, n-C14:0)
1998 : LPLIPAL2E160 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C16:0)
1999 : PAPA141 : 1000.0 : 0.0 : Phosphatidate phosphatase (n-C14:1)
2000 : PAPA141pp : 1000.0 : 0.0 : Phosphatidate phosphatase (periplasmic, n-C14:1)
2001 : OGMEACPD : 1000.0 : 0.0 : 3-Oxo-glutaryl-[ACP] methyl ester dehydratase
2002 : OGMEACPR : 1000.0 : 0.0 : 3-Oxo-glutaryl-[ACP] methyl ester reductase
2003 : LPLIPAL2E161 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C16:1)
2004 : OGMEACPS : 1000.0 : 0.0 : 3-Oxo-glutaryl-[ACP] methyl ester synthase
2005 : OHPBAT : 1000.0 : -1000.0 : O-Phospho-4-hydroxy-L-threonine:2-oxoglutarate aminotransferase
2006 : PAPA160 : 1000.0 : 0.0 : Phosphatidate phosphatase (n-C16:0)
2007 : PAPA160pp : 1000.0 : 0.0 : Phosphatidate phosphatase (periplasmic, n-C16:0)
2008 : PAPA161 : 1000.0 : 0.0 : Phosphatidate phosphatase (n-C16:1)
2009 : LPLIPAL2E180 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C18:0)
2010 : PAPA161pp : 1000.0 : 0.0 : Phosphatidate phosphatase (periplasmic, n-C16:1)
2011 : PAPA180 : 1000.0 : 0.0 : Phosphatidate phosphatase (n-C18:0)
2012 : PAPA180pp : 1000.0 : 0.0 : Phosphatidate phosphatase (periplasmic, n-C18:0)
2013 : OHPHM : 1000.0 : 0.0 : 2-octaprenyl-6-hydroxyphenol methylase
2014 : OMBZLM : 1000.0 : 0.0 : 2-Octaprenyl-6-methoxy-benzoquinol methylase
2015 : OMCDC : 1000.0 : 0.0 : 2-Oxo-4-methyl-3-carboxypentanoate decarboxylation
2016 : PAPA181 : 1000.0 : 0.0 : Phosphatidate phosphatase (n-C18:1)
2017 : PAPA181pp : 1000.0 : 0.0 : Phosphatidate phosphatase (periplasmic, n-C18:1)
2018 : OMMBLHX : 1000.0 : 0.0 : 2-Octaprenyl-3-methyl-6-methoxy-1,4-benzoquinol hydroxylase
2019 : LPLIPAL2E181 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C18:1)
2020 : OMMBLHX3 : 1000.0 : 0.0 : 2-Octaprenyl-3-methyl-6-methoxy-1,4-benzoquinol hydroxylase (anaerobic)
2021 : PAPPT3 : 1000.0 : 0.0 : Phospho-N-acetylmuramoyl-pentapeptide-transferase (meso-2,6-diaminopimelate)
2022 : PAPSR : 1000.0 : 0.0 : Phosphoadenylyl-sulfate reductase (thioredoxin)
2023 : OMPDC : 1000.0 : 0.0 : Orotidine-5'-phosphate decarboxylase
2024 : PAPSR2 : 1000.0 : 0.0 : Phosphoadenylyl-sulfate reductase (glutaredoxin)
2025 : PDE1 : 1000.0 : 0.0 : 3',5'-cyclic-nucleotide phosphodiesterase
2026 : PDE4 : 1000.0 : 0.0 : 3',5'-cyclic-nucleotide phosphodiesterase
2027 : OMPHHX : 1000.0 : 0.0 : 2-octaprenyl-6-methoxyphenol hydroxylase
2028 : OMPHHX3 : 1000.0 : 0.0 : 2-octaprenyl-6-methoxyphenol hydroxylase (anaerobic)
2029 : LPLIPAL2G120 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C12:0)
2030 : OP4ENH : 1000.0 : 0.0 : 2-oxopent-4-enoate hydratase
2031 : OPHBDC : 1000.0 : 0.0 : Octaprenyl-hydroxybenzoate decarboxylase
2032 : PDH : 1000.0 : 0.0 : Pyruvate dehydrogenase
2033 : PDX5PO2 : 1000.0 : 0.0 : Pyridoxine 5'-phosphate oxidase (anaerboic
2034 : PDX5POi : 1000.0 : 0.0 : Pyridoxine 5'-phosphate oxidase
2035 : PDX5PS : 1000.0 : 0.0 : Pyridoxine 5'-phosphate synthase
2036 : OPHHX : 1000.0 : 0.0 : 2-Octaprenylphenol hydroxylase
2037 : OPHHX3 : 1000.0 : 0.0 : 2-Octaprenylphenol hydroxylase (anaerobic)
2038 : OPMEACPD : 1000.0 : 0.0 : 3-Oxo-pimeloyl-[ACP] methyl ester dehydratase
2039 : OPMEACPR : 1000.0 : 0.0 : 3-Oxo-pimeloyl-[ACP] methyl ester reductase
2040 : PDXPP : 1000.0 : 0.0 : Pyridoxine 5-phosphate phosphatase
2041 : LPLIPAL2G140 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C14:0)
2042 : PE120abcpp : 1000.0 : 0.0 : Phosphatidylethanolamine transport via ABC system (n-C12:0, periplasm)
2043 : PE140abcpp : 1000.0 : 0.0 : Phosphatidylethanolamine transport via ABC system (n-C14:0, periplasm)
2044 : LPLIPAL2G141 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C14:1)
2045 : PE141abcpp : 1000.0 : 0.0 : Phosphatidylethanolamine transport via ABC system (n-C14:1, periplasm)
2046 : PG120abcpp : 1000.0 : 0.0 : Phosphatidylglycerol transport via ABC system (n-C12:0, periplasm)
2047 : PG140abcpp : 1000.0 : 0.0 : Phosphatidylglycerol transport via ABC system (n-C14:0, periplasm)
2048 : LPLIPAL2G160 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C16:0)
2049 : PG141abcpp : 1000.0 : 0.0 : Phosphatidylglycerol transport via ABC system (n-C14:1, periplasm)
2050 : PG160abcpp : 1000.0 : 0.0 : Phosphatidylglycerol transport via ABC system (n-C16:0, periplasm)
2051 : PG161abcpp : 1000.0 : 0.0 : Phosphatidylglycerol transport via ABC system (n-C16:1, periplasm)
2052 : PE160abcpp : 1000.0 : 0.0 : Phosphatidylethanolamine transport via ABC system (n-C16:0, periplasm)
2053 : PE161abcpp : 1000.0 : 0.0 : Phosphatidylethanolamine transport via ABC system (n-C16:1, periplasm)
2054 : PG180abcpp : 1000.0 : 0.0 : Phosphatidylglycerol transport via ABC system (n-C18:0, periplasm)
2055 : LPLIPAL2G161 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C16:1)
2056 : PG181abcpp : 1000.0 : 0.0 : Phosphatidylglycerol transport via ABC system (n-C18:1, periplasm)
2057 : PE180abcpp : 1000.0 : 0.0 : Phosphatidylethanolamine transport via ABC system (n-C18:0, periplasm)
2058 : PE181abcpp : 1000.0 : 0.0 : Phosphatidylethanolamine transport via ABC system (n-C18:1, periplasm)
2059 : PEAMNOpp : 1000.0 : 0.0 : Phenethylamine oxidase
2060 : PEAMNtex : 1000.0 : -1000.0 : Phenethylamine transport via diffusion (extracellular to periplasm)
2061 : PGAMT : 1000.0 : -1000.0 : Phosphoglucosamine mutase
2062 : PGCD : 1000.0 : 0.0 : Phosphoglycerate dehydrogenase
2063 : PGI : 1000.0 : -1000.0 : Glucose-6-phosphate isomerase
2064 : LPLIPAL2G180 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C18:0)
2065 : PGK : 1000.0 : -1000.0 : Phosphoglycerate kinase
2066 : PGL : 1000.0 : 0.0 : 6-phosphogluconolactonase
2067 : PGLYCP : 1000.0 : 0.0 : Phosphoglycolate phosphatase
2068 : PGM : 1000.0 : -1000.0 : Phosphoglycerate mutase
2069 : PGMT : 1000.0 : -1000.0 : Phosphoglucomutase
2070 : PGP120abcpp : 1000.0 : 0.0 : Phosphatidylglycerophosphate transport via ABC system (n-C12:0, periplasm)
2071 : PGP140abcpp : 1000.0 : 0.0 : Phosphatidylglycerophosphate transport via ABC system (n-C14:0, periplasm)
2072 : PERD : 1000.0 : -1000.0 : Erythronate 4-phosphate (4per) dehydrogenase
2073 : PETNT161pp : 1000.0 : 0.0 : Phosphoethanolamine transferase (c-C16:1)
2074 : PETNT181pp : 1000.0 : 0.0 : Phosphoethanolamine transferase (c-C16:1)
2075 : PFK : 1000.0 : 0.0 : Phosphofructokinase
2076 : PFK_2 : 1000.0 : 0.0 : Phosphofructokinase
2077 : PFK_3 : 1000.0 : 0.0 : Phosphofructokinase (s7p)
2078 : PFL : 1000.0 : 0.0 : Pyruvate formate lyase
2079 : PGP141abcpp : 1000.0 : 0.0 : Phosphatidylglycerophosphate transport via ABC system (n-C14:1, periplasm)
2080 : PGP160abcpp : 1000.0 : 0.0 : Phosphatidylglycerophosphate transport via ABC system (n-C16:0, periplasm)
2081 : PGP161abcpp : 1000.0 : 0.0 : Phosphatidylglycerophosphate transport via ABC system (n-C16:1, periplasm)
2082 : LPLIPAL2G181 : 1000.0 : 0.0 : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C18:1)
2083 : PGP180abcpp : 1000.0 : 0.0 : Phosphatidylglycerophosphate transport via ABC system (n-C18:0, periplasm)
2084 : PGP181abcpp : 1000.0 : 0.0 : Phosphatidylglycerophosphate transport via ABC system (n-C18:1, periplasm)
2085 : PLIPA1E181pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylethanolamine, n-C18:1) (periplasm)
2086 : PGPP120 : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (n-C14:0)
2087 : LSERDHr : 1000.0 : -1000.0 : L-serine dehydrogenase
2088 : PGPP120pp : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C14:0)
2089 : PGPP140 : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (n-C14:0)
2090 : PLIPA1G120pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylglycerol, n-C12:0) (periplasm)
2091 : PLIPA1G140pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylglycerol, n-C14:0) (periplasm)
2092 : PLIPA1G141pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylglycerol, n-C14:1) (periplasm)
2093 : PLIPA1G160pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylglycerol, n-C16:0) (periplasm)
2094 : PLIPA1G161pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylglycerol, n-C16:1) (periplasm)
2095 : PGPP140pp : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C14:0)
2096 : PGPP141 : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (n-C14:1)
2097 : PGPP141pp : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C14:1)
2098 : PLIPA1G180pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylglycerol, n-C18:0) (periplasm)
2099 : PLIPA1G181pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylglycerol, n-C18:1) (periplasm)
2100 : PLIPA2A120pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidate, n-C12:0) (periplasm)
2101 : PLIPA2A140pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidate, n-C14:0) (periplasm)
2102 : PGPP160 : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (n-C16:0)
2103 : PGPP160pp : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C16:0)
2104 : PGPP161 : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (n-C16:1)
2105 : PLIPA2A141pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidate, n-C14:1) (periplasm)
2106 : LYSDC : 1000.0 : 0.0 : Lysine decarboxylase
2107 : PLIPA2A160pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidate, n-C16:0) (periplasm)
2108 : PLIPA2A161pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidate, n-C16:1) (periplasm)
2109 : PLIPA2A180pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidate, n-C18:0) (periplasm)
2110 : PLIPA2A181pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidate, n-C18:1) (periplasm)
2111 : PGPP161pp : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C16:1)
2112 : PGPP180 : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (n-C18:0)
2113 : PGPP180pp : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C18:0)
2114 : PGPP181 : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (n-C18:1)
2115 : PGPP181pp : 1000.0 : 0.0 : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C18:1)
2116 : PLIPA2E120pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylethanolamine, n-C12:0) (periplasm)
2117 : LYSTRS : 1000.0 : 0.0 : Lysyl-tRNA synthetase
2118 : PLIPA2E140pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylethanolamine, n-C14:0) (periplasm)
2119 : PLIPA2E141pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylethanolamine, n-C14:1) (periplasm)
2120 : PGSA120 : 1000.0 : 0.0 : Phosphatidylglycerol synthase (n-C12:0)
2121 : PGSA140 : 1000.0 : 0.0 : Phosphatidylglycerol synthase (n-C14:0)
2122 : LYSabcpp : 1000.0 : 0.0 : L-lysine transport via ABC system (periplasm)
2123 : PGSA141 : 1000.0 : 0.0 : Phosphatidylglycerol synthase (n-C14:1)
2124 : PGSA160 : 1000.0 : 0.0 : Phosphatidylglycerol synthase (n-C16:0)
2125 : PGSA161 : 1000.0 : 0.0 : Phosphatidylglycerol synthase (n-C16:1)
2126 : PGSA180 : 1000.0 : 0.0 : Phosphatidylglycerol synthase (n-C18:0)
2127 : PGSA181 : 1000.0 : 0.0 : Phosphatidylglycerol synthase (n-C18:1)
2128 : PHEMEabcpp : 1000.0 : 0.0 : Protoheme transport via ABC system (periplasm)
2129 : PLIPA2E160pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylethanolamine, n-C16:0) (periplasm)
2130 : PLIPA2E161pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylethanolamine, n-C16:1) (periplasm)
2131 : PLIPA2E180pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylethanolamine, n-C18:0) (periplasm)
2132 : PLIPA2E181pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylethanolamine, n-C18:1) (periplasm)
2133 : PLIPA2G120pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylglycerol, n-C12:0) (periplasm)
2134 : PLIPA2G140pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylglycerol, n-C14:0) (periplasm)
2135 : PLIPA2G141pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylglycerol, n-C14:1) (periplasm)
2136 : PLIPA2G160pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylglycerol, n-C16:0) (periplasm)
2137 : PLIPA2G161pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylglycerol, n-C16:1) (periplasm)
2138 : PLIPA2G180pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylglycerol, n-C18:0) (periplasm)
2139 : PHEMEtiex : 1000.0 : 0.0 : Protoheme transport irreversible out via diffusion (periplasm to extracellular)
2140 : PHETA1 : 1000.0 : -1000.0 : Phenylalanine transaminase
2141 : PHETRS : 1000.0 : 0.0 : Phenylalanyl-tRNA synthetase
2142 : PLIPA2G181pp : 1000.0 : 0.0 : Phospholipase A2 (phosphatidylglycerol, n-C18:1) (periplasm)
2143 : LYSt2pp : 1000.0 : 0.0 : L-lysine transport in via proton symport (periplasm)
2144 : PMANM : 1000.0 : -1000.0 : Phosphomannomutase
2145 : PMDPHT : 1000.0 : 0.0 : Pyrimidine phosphatase
2146 : PMEACPE : 1000.0 : 0.0 : Pimeloyl-[ACP] methyl ester esterase
2147 : PHEt2rpp : 1000.0 : -1000.0 : L-phenylalanine reversible transport via proton symport (periplasm)
2148 : PHEtex : 1000.0 : -1000.0 : L-phenylalanine transport via diffusion (extracellular to periplasm)
2149 : PHYTSpp : 1000.0 : 0.0 : Phytase (periplasm)
2150 : PIt2rpp : 1000.0 : -1000.0 : Phosphate reversible transport via symport (periplasm)
2151 : PMPK : 1000.0 : 0.0 : Phosphomethylpyrimidine kinase
2152 : PNTK : 1000.0 : 0.0 : Pantothenate kinase
2153 : PItex : 1000.0 : -1000.0 : Phosphate transport via diffusion (extracellular to periplasm)
2154 : LYSt3pp : 1000.0 : 0.0 : L-lysine transport out via proton antiport (cytoplasm to periplasm)
2155 : PIuabcpp : 1000.0 : 0.0 : Phosphate transport via ABC system (uptake, periplasm)
2156 : PLIPA1A120pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidate, n-C12:0) (periplasm)
2157 : PLIPA1A140pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidate, n-C14:0) (periplasm)
2158 : PLIPA1A141pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidate, n-C14:1) (periplasm)
2159 : PLIPA1A160pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidate, n-C16:0) (periplasm)
2160 : PNTOt4pp : 1000.0 : 0.0 : Pantothenate sodium symporter (periplasm)
2161 : PNTOtex : 1000.0 : -1000.0 : Pantothenate transport via diffusion (extracellular to periplasm)
2162 : POAACR : 1000.0 : 0.0 : Peroxyaminoacrylate reductase
2163 : POR5 : 1000.0 : -1000.0 : Pyruvate synthase
2164 : POX : 1000.0 : 0.0 : Pyruvate oxidase
2165 : PPA : 1000.0 : 0.0 : Inorganic diphosphatase
2166 : PPA2 : 1000.0 : 0.0 : Inorganic triphosphatase
2167 : PPAKr : 1000.0 : -1000.0 : Propionate kinase
2168 : PLIPA1A161pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidate, n-C16:1) (periplasm)
2169 : PLIPA1A180pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidate, n-C18:0) (periplasm)
2170 : PLIPA1A181pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidate, n-C18:1) (periplasm)
2171 : PPALtex : 1000.0 : -1000.0 : Propanal transport via diffusion (extracellular to periplasm)
2172 : PPALtpp : 1000.0 : -1000.0 : Propanal transport via channel (periplasm)
2173 : PLIPA1E120pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylethanolamine, n-C12:0) (periplasm)
2174 : PPAt4pp : 1000.0 : 0.0 : Na+/Propionate symporter (periplasm)
2175 : PPAtex : 1000.0 : -1000.0 : Propionate transport via diffusion
2176 : PPBNGS : 1000.0 : 0.0 : Porphobilinogen synthase
2177 : PPC : 1000.0 : 0.0 : Phosphoenolpyruvate carboxylase
2178 : PLIPA1E140pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylethanolamine, n-C14:0) (periplasm)
2179 : PLIPA1E141pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylethanolamine, n-C14:1) (periplasm)
2180 : PLIPA1E160pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylethanolamine, n-C16:0) (periplasm)
2181 : PLIPA1E161pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylethanolamine, n-C16:1) (periplasm)
2182 : PLIPA1E180pp : 1000.0 : 0.0 : Phospholipase A1 (phosphatidylethanolamine, n-C18:0) (periplasm)
2183 : PPCDC : 1000.0 : 0.0 : Phosphopantothenoylcysteine decarboxylase
2184 : PPCK : 1000.0 : 0.0 : Phosphoenolpyruvate carboxykinase
2185 : PYDXtex : 1000.0 : -1000.0 : Pyridoxal transport via diffusion (extracellular)
2186 : PPCSCT : 1000.0 : 0.0 : Propanoyl-CoA: succinate CoA-transferase
2187 : PPGPPDP : 1000.0 : 0.0 : Guanosine-3',5'-bis(diphosphate) 3'-diphosphatase
2188 : PPK2 : 1000.0 : -1000.0 : Polyphosphate kinase
2189 : PPK : 1000.0 : -1000.0 : Polyphosphate kinase
2190 : PPM : 1000.0 : -1000.0 : Phosphopentomutase
2191 : PPM2 : 1000.0 : -1000.0 : Phosphopentomutase 2 (deoxyribose)
2192 : PPNCL2 : 1000.0 : 0.0 : Phosphopantothenate-cysteine ligase
2193 : PPND : 1000.0 : 0.0 : Prephenate dehydrogenase
2194 : PPNDH : 1000.0 : 0.0 : Prephenate dehydratase
2195 : PPPGO : 1000.0 : 0.0 : Protoporphyrinogen oxidase (aerobic)
2196 : PPPGO3 : 1000.0 : 0.0 : Protoporphyrinogen oxidase (anaerobic)
2197 : PPPNDO : 1000.0 : 0.0 : Phenylpropanoate Dioxygenase
2198 : PPPNt2rpp : 1000.0 : -1000.0 : 3-phenylpropionate transport via proton symport, reversible (periplasm)
2199 : PPPNtex : 1000.0 : -1000.0 : 3-phenylpropionate transport via diffusion (extracellular to periplasm)
2200 : PPS : 1000.0 : 0.0 : Phosphoenolpyruvate synthase
2201 : PPTHpp : 1000.0 : 0.0 : Phosphonate hydrogenase (periplasm)
2202 : PPTtex : 1000.0 : -1000.0 : Phosphonate transport via diffusion (extracellular to periplasm)
2203 : PRAGSr : 1000.0 : -1000.0 : Phosphoribosylglycinamide synthase
2204 : PRAIS : 1000.0 : 0.0 : Phosphoribosylaminoimidazole synthase
2205 : PRAIi : 1000.0 : 0.0 : Phosphoribosylanthranilate isomerase (irreversible)
2206 : PRAMPC : 1000.0 : 0.0 : Phosphoribosyl-AMP cyclohydrolase
2207 : PRASCSi : 1000.0 : 0.0 : Phosphoribosylaminoimidazolesuccinocarboxamide synthase
2208 : PRATPP : 1000.0 : 0.0 : Phosphoribosyl-ATP pyrophosphatase
2209 : PRFGS : 1000.0 : 0.0 : Phosphoribosylformylglycinamidine synthase
2210 : PRMICI : 1000.0 : -1000.0 : 1-(5-phosphoribosyl)-5-[(5-phosphoribosylamino)methylideneamino)imidazole-4-carboxamide isomerase
2211 : PROD2 : 1000.0 : 0.0 : Proline dehydrogenase
2212 : PROGLYabcpp : 1000.0 : 0.0 : L-Prolinylglycine (Pro-Gly) transport via ABC system (periplasm)
2213 : PROGLYtex : 1000.0 : -1000.0 : L-Prolinylglycine transport via diffusion (extracellular to periplasm)
2214 : PROTRS : 1000.0 : 0.0 : Prolyl-tRNA synthetase
2215 : PROabcpp : 1000.0 : 0.0 : L-proline transport via ABC system (periplasm)
2216 : PROt2rpp : 1000.0 : -1000.0 : L-proline reversible transport via proton symport (periplasm)
2217 : PROt4pp : 1000.0 : 0.0 : Na+/Proline-L symporter (periplasm)
2218 : PROtex : 1000.0 : -1000.0 : L-proline transport via diffusion (extracellular to periplasm)
2219 : PRPPS : 1000.0 : -1000.0 : Phosphoribosylpyrophosphate synthetase
2220 : PSCLYSt2pp : 1000.0 : 0.0 : Psicoselysine transport via proton symport (periplasm)
2221 : PSCLYStex : 1000.0 : -1000.0 : Psicoselysine transporter via diffusion (extracellular)
2222 : PSCVT : 1000.0 : -1000.0 : 3-phosphoshikimate 1-carboxyvinyltransferase
2223 : PSD120 : 1000.0 : 0.0 : Phosphatidylserine decarboxylase (n-C12:0)
2224 : RNTR4c2 : 1000.0 : 0.0 : Ribonucleoside-triphosphate reductase (UTP) (flavodoxin)
2225 : RPE : 1000.0 : -1000.0 : Ribulose 5-phosphate 3-epimerase
2226 : RPI : 1000.0 : -1000.0 : Ribose-5-phosphate isomerase
2227 : RZ5PP : 1000.0 : 0.0 : Alpha-ribazole 5-phosphate phosphatase
2228 : S2FE2SR : 1000.0 : 0.0 : SUF [2Fe-2S] regeneration
2229 : S2FE2SS : 1000.0 : 0.0 : SUF [2Fe-2S] Synthesis
2230 : S2FE2SS2 : 1000.0 : 0.0 : SUF [2Fe-2S] Synthesis II
2231 : PSD140 : 1000.0 : 0.0 : Phosphatidylserine decarboxylase (n-C14:0)
2232 : PSD141 : 1000.0 : 0.0 : Phosphatidylserine decarboxylase (n-C14:1)
2233 : S2FE2ST : 1000.0 : 0.0 : SUF [2Fe-2S] Transfer
2234 : S4FE4SR : 1000.0 : 0.0 : SUF [4Fe-4S] Reduction
2235 : PYDXtpp : 1000.0 : 0.0 : Pyridoxal import
2236 : S4FE4ST : 1000.0 : 0.0 : SUF [4Fe-4S] Transfer
2237 : S7PI : 1000.0 : 0.0 : Sedoheptulose 7-phosphate isomerase
2238 : SADH : 1000.0 : 0.0 : Succinylarginine dihydrolase
2239 : PSD160 : 1000.0 : 0.0 : Phosphatidylserine decarboxylase (n-C16:0)
2240 : PYK : 1000.0 : 0.0 : Pyruvate kinase
2241 : PSD161 : 1000.0 : 0.0 : Phosphatidylserine decarboxylase (n-C16:1)
2242 : SADT2 : 1000.0 : 0.0 : Sulfate adenyltransferase
2243 : PYNP2r : 1000.0 : -1000.0 : Pyrimidine-nucleoside phosphorylase (uracil)
2244 : SARCOX : 1000.0 : 0.0 : Sarcosine oxidase
2245 : SBTPD : 1000.0 : -1000.0 : Sorbitol-6-phosphate dehydrogenase
2246 : SBTptspp : 1000.0 : 0.0 : D-sorbitol transport via PEP:Pyr PTS (periplasm)
2247 : SBTtex : 1000.0 : -1000.0 : D-sorbitol transport via diffusion (extracellular to periplasm)
2248 : PSD180 : 1000.0 : 0.0 : Phosphatidylserine decarboxylase (n-C18:0)
2249 : PSD181 : 1000.0 : 0.0 : Phosphatidylserine decarboxylase (n-C18:1)
2250 : SCYSDS : 1000.0 : 0.0 : SUF Cysteine desulfuration
2251 : PYROX : 1000.0 : 0.0 : Pyrimidine oxygenase
2252 : SDPDS : 1000.0 : 0.0 : Succinyl-diaminopimelate desuccinylase
2253 : SDPTA : 1000.0 : -1000.0 : Succinyldiaminopimelate transaminase
2254 : SELCYSS : 1000.0 : 0.0 : Selenocysteine synthase
2255 : SELGTHR : 1000.0 : 0.0 : Selenate glutathione reductase
2256 : SELGTHR2 : 1000.0 : 0.0 : Selenate glutathione reductase II
2257 : SELGTHR3 : 1000.0 : 0.0 : Selenate glutathione reductase III
2258 : PSERT : 1000.0 : 0.0 : Phosphoserine transaminase
2259 : PSERtex : 1000.0 : -1000.0 : Phospho-L-serine transport via diffusion (extracellular to periplasm)
2260 : PSP_L : 1000.0 : 0.0 : Phosphoserine phosphatase (L-serine)
2261 : PSP_Lpp : 1000.0 : 0.0 : Phospho-L-serine phosphatase (periplasmic)
2262 : PSSA120 : 1000.0 : 0.0 : Phosphatidylserine syntase (n-C12:0)
2263 : SELNPS : 1000.0 : 0.0 : Selenophosphate synthase
2264 : PYRt2rpp : 1000.0 : -1000.0 : Pyruvate reversible transport via proton symport (periplasm)
2265 : SELR : 1000.0 : 0.0 : Selenate reductase
2266 : SELtex : 1000.0 : -1000.0 : Selenate transport via diffusion (extracellular to periplasm)
2267 : SELtpp : 1000.0 : 0.0 : Selenate transport via proton symport (periplasm)
2268 : PSSA140 : 1000.0 : 0.0 : Phosphatidylserine syntase (n-C14:0)
2269 : PSSA141 : 1000.0 : 0.0 : Phosphatidylserine syntase (n-C14:1)
2270 : SEPHCHCS : 1000.0 : 0.0 : 2-succinyl-5-enolpyruvyl-6-hydroxy-3-cyclohexene-1-carboxylate synthase
2271 : PSSA160 : 1000.0 : 0.0 : Phosphatidylserine syntase (n-C16:0)
2272 : SERASr : 1000.0 : -1000.0 : (L-seryl)adenylate synthase
2273 : PYRtex : 1000.0 : -1000.0 : Pyruvate transport via diffusion (extracellular to periplasm)
2274 : SERAT : 1000.0 : -1000.0 : Serine O-acetyltransferase
2275 : PSSA161 : 1000.0 : 0.0 : Phosphatidylserine syntase (n-C16:1)
2276 : PSSA180 : 1000.0 : 0.0 : Phosphatidylserine syntase (n-C18:0)
2277 : PSSA181 : 1000.0 : 0.0 : Phosphatidylserine syntase (n-C18:1)
2278 : PTA2 : 1000.0 : 0.0 : Phosphate acetyltransferase
2279 : PTAr : 1000.0 : -1000.0 : Phosphotransacetylase
2280 : SERD_D : 1000.0 : 0.0 : D-serine deaminase
2281 : SERD_L : 1000.0 : 0.0 : L-serine deaminase
2282 : PTHRpp : 1000.0 : 0.0 : Phospho-L-threonine phosphatase (periplasmic)
2283 : PTPATi : 1000.0 : 0.0 : Pantetheine-phosphate adenylyltransferase
2284 : SERTRS : 1000.0 : 0.0 : Seryl-tRNA synthetase
2285 : PTRCORNt7pp : 1000.0 : -1000.0 : Putrescine/ornithine antiporter (periplasm)
2286 : QMO2 : 1000.0 : 0.0 : Quinol monooxygenase (Ubiquinol-8)
2287 : PTRCTA : 1000.0 : 0.0 : Putrescine Transaminase
2288 : SERTRS2 : 1000.0 : 0.0 : Seryl-tRNA synthetase (selenocystein)
2289 : SERt2rpp : 1000.0 : -1000.0 : L-serine reversible transport via proton symport (periplasm)
2290 : SERt4pp : 1000.0 : 0.0 : L-serine via sodium symport (periplasm)
2291 : SERtex : 1000.0 : -1000.0 : L-serine transport via diffusion (extracellular to periplasm)
2292 : SFGTHi : 1000.0 : 0.0 : S-Formylglutathione hydralase
2293 : SGDS : 1000.0 : 0.0 : Succinylglutamate desuccinylase
2294 : SGSAD : 1000.0 : 0.0 : Succinylglutamic semialdehyde dehydrogenase
2295 : PTRCabcpp : 1000.0 : 0.0 : Putrescine transport via ABC system (periplasm)
2296 : PTRCt2pp : 1000.0 : 0.0 : Putrescine transport in via proton symport
2297 : PTRCtex : 1000.0 : -1000.0 : Putrescine transport via diffusion (extracellular to periplasm)
2298 : SHCHCS3 : 1000.0 : 0.0 : 2-succinyl-6-hydroxy-2,4-cyclohexadiene 1-carboxylate synthase
2299 : QMO3 : 1000.0 : 0.0 : Quinol monooxygenase (menaquinol 8)
2300 : SHCHD2 : 1000.0 : 0.0 : Sirohydrochlorin dehydrogenase (NAD)
2301 : SHCHF : 1000.0 : 0.0 : Sirohydrochlorin ferrochelatase
2302 : PUNP1 : 1000.0 : -1000.0 : Purine-nucleoside phosphorylase (Adenosine)
2303 : PUNP2 : 1000.0 : -1000.0 : Purine-nucleoside phosphorylase (Deoxyadenosine)
2304 : SHK3Dr : 1000.0 : -1000.0 : Shikimate dehydrogenase
2305 : QUIN2tex : 1000.0 : -1000.0 : Quinate transport via diffusion (extracellular to periplasm)
2306 : SHKK : 1000.0 : 0.0 : Shikimate kinase
2307 : SHSL1 : 1000.0 : 0.0 : O-succinylhomoserine lyase (L-cysteine)
2308 : SKMt2pp : 1000.0 : 0.0 : Shikimate transport in via proton symport (periplasm)
2309 : SKMtex : 1000.0 : -1000.0 : Shikimate transport via diffusion (extracellular to periplasm)
2310 : SLNTtex : 1000.0 : -1000.0 : Selenite transport via diffusion (extracellular to periplasm)
2311 : PUNP3 : 1000.0 : -1000.0 : Purine-nucleoside phosphorylase (Guanosine)
2312 : PUNP4 : 1000.0 : -1000.0 : Purine-nucleoside phosphorylase (Deoxyguanosine)
2313 : PUNP5 : 1000.0 : -1000.0 : Purine-nucleoside phosphorylase (Inosine)
2314 : PUNP6 : 1000.0 : -1000.0 : Purine-nucleoside phosphorylase (Deoxyinosine)
2315 : QUIN2tpp : 1000.0 : -1000.0 : Quinate transport (periplasm)
2316 : PUNP7 : 1000.0 : -1000.0 : Purine-nucleoside phosphorylase (Xanthosine)
2317 : PYAM5PO : 1000.0 : 0.0 : Pyridoxamine 5'-phosphate oxidase
2318 : SLNTtpp : 1000.0 : 0.0 : Selenite transport via proton symport (periplasm)
2319 : SO2tex : 1000.0 : -1000.0 : SO2 transport via diffusion (extracellular to periplasm)
2320 : SO2tpp : 1000.0 : -1000.0 : SO2 transport via diffusion (periplasm)
2321 : SO3tex : 1000.0 : -1000.0 : Sulfite transport via diffusion (extracellular to periplasm)
2322 : SO4t2pp : 1000.0 : 0.0 : Sulfate transport in via proton symport (periplasm to cytoplasm)
2323 : SO4tex : 1000.0 : -1000.0 : Sulfate transport via diffusion (extracellular to periplasm)
2324 : PYDAMK : 1000.0 : 0.0 : Pyridoxamine kinase
2325 : PYDAMtex : 1000.0 : -1000.0 : Pyridoxamine transport via diffusion (extracellular)
2326 : PYDAMtpp : 1000.0 : 0.0 : Pyridoxamine import
2327 : PYDXK : 1000.0 : 0.0 : Pyridoxal kinase
2328 : PYDXNK : 1000.0 : 0.0 : Pyridoxine kinase
2329 : QUINDH : 1000.0 : -1000.0 : Quinate dehydrogenase
2330 : PYDXNtex : 1000.0 : -1000.0 : Pyridoxine transport via diffusion (extracellular)
2331 : PYDXNtpp : 1000.0 : 0.0 : Pyridoxine import
2332 : SOTA : 1000.0 : 0.0 : Succinylornithine transaminase
2333 : SPMDAT1 : 1000.0 : 0.0 : Spermidine acetyltransferase
2334 : SPMDAT2 : 1000.0 : 0.0 : Spermidine acetyltransferase (N8)
2335 : QULNS : 1000.0 : 0.0 : Quinolinate synthase
2336 : SPMDabcpp : 1000.0 : 0.0 : Spermidine transport via ABC system (periplasm)
2337 : PYDXPP : 1000.0 : 0.0 : Pyridoxal 5-phosphate phosphatase
2338 : R15BPK : 1000.0 : 0.0 : Ribose-1,5-bisphosphokinase
2339 : SPMDt3pp : 1000.0 : 0.0 : Spermidine transport out via proton antiport (periplasm)
2340 : SPMDtex : 1000.0 : -1000.0 : Spermidine transport via diffusion (extracellular to periplasm)
2341 : R1PK : 1000.0 : 0.0 : Ribose 1-phosphokinase
2342 : SPMS : 1000.0 : 0.0 : Spermidine synthase
2343 : SPODM : 0.0 : 0.0 : Superoxide dismutase
2344 : THMtex : 1000.0 : -1000.0 : Thiamine transport via diffusion (extracellular to periplasm)
2345 : THRA2 : 1000.0 : 0.0 : L-allo-Threonine Aldolase
2346 : THRA : 1000.0 : 0.0 : Threonine aldolase
2347 : SPODMpp : 0.0 : 0.0 : Superoxide dismutase
2348 : SSALx : 1000.0 : 0.0 : Succinate-semialdehyde dehydrogenase (NAD)
2349 : THRD : 1000.0 : 0.0 : L-threonine dehydrogenase
2350 : R5PP : 1000.0 : 0.0 : Ribose 5-phosphate phosphatase
2351 : THRD_L : 1000.0 : 0.0 : L-threonine deaminase
2352 : THRPtex : 1000.0 : -1000.0 : Phospho-L-threonine transport via diffusion (extracellular to periplasm)
2353 : THRS : 1000.0 : 0.0 : Threonine synthase
2354 : THRTRS : 1000.0 : 0.0 : Threonyl-tRNA synthetase
2355 : THRabcpp : 1000.0 : 0.0 : L-threonine transport via ABC system (periplasm)
2356 : THRt2pp : 1000.0 : 0.0 : L-threonine efflux transport via proton antiport (periplasm)
2357 : SSALy : 1000.0 : 0.0 : Succinate-semialdehyde dehydrogenase (NADP)
2358 : SUCASPtpp : 0.0 : 0.0 : Succinate:aspartate antiporter (periplasm)
2359 : SUCBZL : 1000.0 : 0.0 : O-succinylbenzoate-CoA ligase
2360 : SUCBZS : 1000.0 : 0.0 : O-succinylbenzoate-CoA synthase
2361 : SUCCt2_2pp : 1000.0 : 0.0 : Succinate transport via proton symport (2 H) (periplasm)
2362 : SUCCt2_3pp : 1000.0 : 0.0 : Succintate transport via proton symport (3 H) (periplasm)
2363 : SUCCt3pp : 1000.0 : 0.0 : Succinate transport out via proton antiport (periplasm)
2364 : SUCCtex : 1000.0 : -1000.0 : Succinate transport via diffusion (extracellular to periplasm)
2365 : SUCDi : 1000.0 : 0.0 : Succinate dehydrogenase (irreversible)
2366 : SUCFUMtpp : 0.0 : 0.0 : Succinate:fumarate antiporter (periplasm)
2367 : SUCMALtpp : 0.0 : 0.0 : Succinate:malate antiporter (periplasm)
2368 : THRt2rpp : 1000.0 : -1000.0 : L-threonine reversible transport via proton symport (periplasm)
2369 : THRt4pp : 1000.0 : 0.0 : L-threonine  via sodium symport (periplasm)
2370 : THRtex : 1000.0 : -1000.0 : L-threonine transport via diffusion (extracellular to periplasm)
2371 : THYMt3pp : 1000.0 : 0.0 : Thymine transport out via proton antiport (periplasm)
2372 : SUCOAS : 1000.0 : -1000.0 : Succinyl-CoA synthetase (ADP-forming)
2373 : R5PPpp : 1000.0 : 0.0 : Ribose 5-phosphate phosphatase
2374 : SUCRtex : 1000.0 : -1000.0 : Sucrose transport transport via diffusion (extracellular to periplasm)
2375 : SUCTARTtpp : 0.0 : 0.0 : Succinate:D-tartrate antiporter (periplasm)
2376 : THYMtex : 1000.0 : -1000.0 : Thymine transport via diffusion (extracellular to periplasm)
2377 : THZPSN3 : 1000.0 : 0.0 : Thiazole phosphate synthesis
2378 : R5Ptex : 1000.0 : -1000.0 : Ribose 5-phosphate transport via diffusion (extracellular to periplasm)
2379 : TKT1 : 1000.0 : -1000.0 : Transketolase
2380 : SUCptspp : 1000.0 : 0.0 : Sucrose transport via PEP:Pyr  (periplasm)
2381 : RBFK : 1000.0 : 0.0 : Riboflavin kinase
2382 : SULFACabcpp : 1000.0 : 0.0 : Sulfoacetate transport via ABC system (periplasm)
2383 : TKT2 : 1000.0 : -1000.0 : Transketolase
2384 : RBFSa : 1000.0 : 0.0 : Riboflavin synthase
2385 : TMAOR1 : 1000.0 : 0.0 : Trimethylamine N-oxide reductase (menaquinol 8)
2386 : TMAOR1pp : 1000.0 : 0.0 : Trimethylamine N-oxide reductase (menaquinol 8) (periplasm)
2387 : TMAOR2 : 1000.0 : 0.0 : Trimethylamine N-oxide reductase (demethylmenaquinol 8)
2388 : TMAOR2pp : 1000.0 : 0.0 : Trimethylamine N-oxide reductase (demethylmenaquinol 8) (periplasm)
2389 : TMAOtex : 1000.0 : -1000.0 : Trimethylamine N-oxide transport via diffusion (extracellular to periplasm)
2390 : SULFACtex : 1000.0 : -1000.0 : Sulfoaceate transport via diffusion (extracellular to periplasm)
2391 : SULR : 1000.0 : 0.0 : Sulfite reductase (NADPH2)
2392 : SULabcpp : 1000.0 : 0.0 : Sulfate transport via ABC system (periplasm)
2393 : T2DECAI : 1000.0 : -1000.0 : Trans-2-decenoyl-ACP isomerase
2394 : TAGURr : 1000.0 : -1000.0 : Tagaturonate reductase
2395 : TALA : 1000.0 : -1000.0 : Transaldolase
2396 : TARTD : 1000.0 : 0.0 : L(+)-tartrate dehydratase
2397 : TARTRDtex : 1000.0 : -1000.0 : D-tartrate transport via diffusion (extracellular to periplasm)
2398 : TMAtex : 1000.0 : -1000.0 : Trimethylamine transport via diffusion (extracellular to periplasm)
2399 : TMDK1 : 1000.0 : 0.0 : Thymidine kinase (ATP:thymidine)
2400 : TMDPP : 1000.0 : -1000.0 : Thymidine phosphorylase
2401 : TMDS : 1000.0 : 0.0 : Thymidylate synthase
2402 : TARTRt7pp : 1000.0 : -1000.0 : Tartrate/succinate antiporter (periplasm)
2403 : TARTRtex : 1000.0 : -1000.0 : Tartrate transport via diffusion (extracellular to periplasm)
2404 : TMK : 1000.0 : 0.0 : Thiamine kinase
2405 : RBFSb : 1000.0 : 0.0 : Riboflavin synthase
2406 : TMPK : 1000.0 : 0.0 : Thiamine-phosphate kinase
2407 : TMPPP : 1000.0 : 0.0 : Thiamine-phosphate diphosphorylase
2408 : TARTt2_3pp : 1000.0 : 0.0 : D-tartrate transport via proton symport (3 H) (periplasm)
2409 : TAUDO : 1000.0 : 0.0 : Taurine dioxygenase
2410 : RBK : 1000.0 : 0.0 : Ribokinase
2411 : TAURabcpp : 1000.0 : 0.0 : Taurine transport via ABC system (periplasm)
2412 : TAURtex : 1000.0 : -1000.0 : Taurine transport via diffusion (extracellular to periplasm)
2413 : TPI : 1000.0 : -1000.0 : Triose-phosphate isomerase
2414 : RBK_L1 : 1000.0 : 0.0 : L-ribulokinase (L-ribulose)
2415 : TCYNTtex : 1000.0 : -1000.0 : Thiocyanate transport via diffusion (extracellular to periplasm)
2416 : TDP : 1000.0 : 0.0 : Thiamin pyrophosphatase
2417 : TDPADGAT : 1000.0 : 0.0 : DTDP-4-amino-4,6-dideoxy-D-glucose acetyltransferase
2418 : TDPAGTA : 1000.0 : 0.0 : DTDP-4-amino-4,6-dideoxy-D-glucose transaminase
2419 : TDPDRE : 1000.0 : 0.0 : DTDP-4-dehydrorhamnose 3,5-epimerase
2420 : TDPDRR : 1000.0 : 0.0 : DTDP-4-dehydrorhamnose reductase
2421 : TPRDCOAS : 1000.0 : 0.0 : Triphosphoribosyl-dephospho-CoA synthase
2422 : TRDR : 1000.0 : 0.0 : Thioredoxin reductase (NADPH)
2423 : TRE6PH : 1000.0 : 0.0 : Trehalose-6-phosphate hydrolase
2424 : TRE6PP : 1000.0 : 0.0 : Trehalose-phosphatase
2425 : TDPGDH : 1000.0 : 0.0 : DTDPglucose 4,6-dehydratase
2426 : TDSK : 1000.0 : 0.0 : Tetraacyldisaccharide 4'kinase
2427 : TRE6PS : 1000.0 : 0.0 : Alpha,alpha-trehalose-phosphate synthase (UDP-forming)
2428 : RBP4E : 1000.0 : -1000.0 : L-ribulose-phosphate 4-epimerase
2429 : TREH : 1000.0 : 0.0 : Alpha,alpha-trehalase
2430 : TREHpp : 1000.0 : 0.0 : Alpha,alpha-trehalase (periplasm)
2431 : TREptspp : 1000.0 : 0.0 : Trehalose transport via PEP:Pyr PTS (periplasm)
2432 : TDSR1 : 1000.0 : 0.0 : Thiol:disulfide reductase (DsbC)
2433 : TDSR2 : 1000.0 : 0.0 : Thiol:disulfide reductase (DsbG)
2434 : TGBPA : 1000.0 : -1000.0 : Tagatose-bisphosphate aldolase
2435 : THD2pp : 1000.0 : 0.0 : NAD(P) transhydrogenase (periplasm)
2436 : THDPS : 1000.0 : 0.0 : Tetrahydrodipicolinate succinylase
2437 : THFAT : 1000.0 : 0.0 : Tetrahydrofolate aminomethyltransferase
2438 : THIORDXi : 1000.0 : 0.0 : Hydrogen peroxide reductase (thioredoxin)
2439 : THMDt2pp_copy1 : 1000.0 : 0.0 : Thymidine transport in via proton symport (periplasm)
2440 : TREtex : 1000.0 : -1000.0 : Trehalose transport via diffusion (extracellular to periplasm)
2441 : TRPAS2 : 1000.0 : -1000.0 : Tryptophanase (L-tryptophan)
2442 : TRPS1 : 1000.0 : 0.0 : Tryptophan synthase (indoleglycerol phosphate)
2443 : TRPS2 : 1000.0 : 0.0 : Tryptophan synthase (indole)
2444 : TRPS3 : 1000.0 : 0.0 : Tryptophan synthase (indoleglycerol phosphate)
2445 : TRPTRS : 1000.0 : 0.0 : Tryptophanyl-tRNA synthetase
2446 : THMDt2pp_copy2 : 1000.0 : -1000.0 : Thymidine transport in via proton symport (periplasm)
2447 : THMDtex : 1000.0 : -1000.0 : Thymidine transport via diffusion (extracellular to periplasm)
2448 : TRPt2rpp : 1000.0 : -1000.0 : L-tryptophan reversible transport via proton symport (periplasm)
2449 : REPHACCOAI : 1000.0 : -1000.0 : Ring 1,2-epoxyphenylacetyl-CoA isomerase (oxepin-CoA forming)
2450 : TRPtex : 1000.0 : -1000.0 : L-tryptophan transport via diffusion (extracellular to periplasm)
2451 : TRSARr : 1000.0 : -1000.0 : Tartronate semialdehyde reductase
2452 : TSULabcpp : 1000.0 : 0.0 : Thiosulfate transport via ABC system (periplasm)
2453 : TSULtex : 1000.0 : -1000.0 : Thiosulfate transport via diffusion (extracellular to periplasm)
2454 : TTDCAtexi : 1000.0 : 0.0 : Tetradecanoate transport via facilitated irreversible diffusion (extracellular to periplasm)
2455 : TTDCEAtexi : 1000.0 : 0.0 : Tetradecenoate transport via facilitated irreversible diffusion (extracellular to periplasm)
2456 : TTRCYCtex : 1000.0 : -1000.0 : Tetracycline transport via diffusion (extracellular to periplasm)
2457 : THMabcpp : 1000.0 : 0.0 : Thiamine transport via ABC system (periplasm)
2458 : TYMtex : 1000.0 : -1000.0 : Tyramine transport via diffusion (extracellular to periplasm)
2459 : TYRL : 1000.0 : 0.0 : Tyrosine lyase
2460 : TYROXDApp : 1000.0 : 0.0 : Tyramine:oxygen oxidoreductase(deaminating)(flavin-containing) (periplasm)
2461 : TYRPpp : 1000.0 : 0.0 : Phospho-L-tyrosine phosphatase (periplasmic)
2462 : TYRPtex : 1000.0 : -1000.0 : Phopho-L-tyrosine transport via diffusion (extracellular to periplasm)
2463 : TYRTA : 1000.0 : -1000.0 : Tyrosine transaminase
2464 : TYRTRS : 1000.0 : 0.0 : Tyrosyl-tRNA synthetase
2465 : TYRt2rpp : 1000.0 : -1000.0 : L-tyrosine reversible transport via proton symport (periplasm)
2466 : TYRtex : 1000.0 : -1000.0 : L-tyrosine transport via diffusion (extracellular to periplasm)
2467 : ThDPAT : 1000.0 : 0.0 : ThDP adenylyl transferase
2468 : U23GAAT : 1000.0 : 0.0 : UDP-3-O-(3-hydroxymyristoyl)glucosamine acyltransferase
2469 : UAAGDS : 1000.0 : 0.0 : UDP-N-acetylmuramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimelate synthetase
2470 : UACGALPpp : 1000.0 : 0.0 : UDP-N-acetyl-D-galactosamine pyrophosphohydrolase (periplasm)
2471 : TTRCYCtpp : 1000.0 : 0.0 : Tetracycline transport via TolC system
2472 : TUNGSabcpp : 1000.0 : 0.0 : Tungstate transport via ABC system (periplasm)
2473 : TUNGStex : 1000.0 : -1000.0 : Tungstate transport via diffusion (extracellular to periplasm)
2474 : URIH : 1000.0 : 0.0 : Uridine hydrolase
2475 : URIK2 : 1000.0 : 0.0 : Uridine kinase (GTP:Uridine)
2476 : UACGAMPpp : 1000.0 : 0.0 : UDP-N-acetyl-D-glucosamine pyrophosphohydrolase (periplasm)
2477 : UACGAMtex : 1000.0 : -1000.0 : UDP-N-acetyl-D-glucosamine transport via diffusion (extracellular to periplasm)
2478 : URIt2pp_copy1 : 1000.0 : 0.0 : Uridine transport in via proton symport (periplasm)
2479 : UACMAMO : 1000.0 : 0.0 : UDP-N-acetyl-D-mannosamine oxidoreductase
2480 : UAG2E : 1000.0 : -1000.0 : UDP-N-acetylglucosamine 2-epimerase
2481 : UAGAAT : 1000.0 : -1000.0 : UDP-N-acetylglucosamine acyltransferase
2482 : URIt2pp_copy2 : 1000.0 : -1000.0 : Uridine transport in via proton symport (periplasm)
2483 : URItex : 1000.0 : -1000.0 : Uridine transport via diffusion (extracellular to periplasm)
2484 : USHD : 1000.0 : 0.0 : UDP-sugar hydrolase
2485 : UAGCVT : 1000.0 : 0.0 : UDP-N-acetylglucosamine 1-carboxyvinyltransferase
2486 : VALTA : 1000.0 : -1000.0 : Valine transaminase
2487 : UAGDP : 1000.0 : 0.0 : UDP-N-acetylglucosamine diphosphorylase
2488 : RFAMPtex : 1000.0 : -1000.0 : Rifampin transport via diffusion (extracellular to periplasm)
2489 : UAGPT3 : 1000.0 : 0.0 : UDP-N-acetylglucosamine-N-acetylmuramyl-(pentapeptide)pyrophosphoryl-undecaprenol N-acetylglucosamine transferase
2490 : UAMAGS : 1000.0 : 0.0 : UDP-N-acetylmuramoyl-L-alanyl-D-glutamate synthetase
2491 : UAMAS : 1000.0 : 0.0 : UDP-N-acetylmuramoyl-L-alanine synthetase
2492 : VALTRS : 1000.0 : 0.0 : Valyl-tRNA synthetase
2493 : VALabcpp : 1000.0 : 0.0 : L-valine transport via ABC system (periplasm)
2494 : VALt2rpp : 1000.0 : -1000.0 : L-valine reversible transport via proton symport (periplasm)
2495 : VALtex : 1000.0 : -1000.0 : L-valine transport via diffusion (extracellular to periplasm)
2496 : RFAMPtpp : 1000.0 : 0.0 : Rifampin transport via TolC system
2497 : VPAMTr : 1000.0 : -1000.0 : Valine-pyruvate aminotransferase
2498 : WCOS : 1000.0 : 0.0 : Tungsten pterin cofactor synthase
2499 : UAPGR : 1000.0 : 0.0 : UDP-N-acetylenolpyruvoylglucosamine reductase
2500 : UDCPDP : 1000.0 : 0.0 : Undecaprenyl-diphosphatase
2501 : UDCPDPS : 1000.0 : 0.0 : Undecaprenyl diphosphate synthase
2502 : X5PL3E : 1000.0 : 0.0 : L-xylulose 5-phosphate 3-epimerase
2503 : RHAT1 : 1000.0 : 0.0 : Rhamnosyltransferase I (LPS core biosynthesis)
2504 : XAND : 1000.0 : 0.0 : Xanthine dehydrogenase
2505 : XANt2pp : 1000.0 : 0.0 : Xanthine transport in via proton symport (periplasm)
2506 : UDCPDPpp : 1000.0 : 0.0 : Undecaprenyl-diphosphatase (periplasm)
2507 : UDCPPtppi : 1000.0 : 0.0 : Undecaprenyl phosphate transport (cytoplasm to periplasm)
2508 : RHCCE : 1000.0 : 0.0 : S-ribosylhomocysteine cleavage enzyme
2509 : UDPACGALtex : 1000.0 : -1000.0 : UDP-N-acetyl-D-galactosamine transport via diffusion (extracellular to periplasm)
2510 : UDPG4E : 1000.0 : -1000.0 : UDPglucose 4-epimerase
2511 : UDPGALM : 1000.0 : 0.0 : UDPgalactopyranose mutase
2512 : UDPGALPpp : 1000.0 : 0.0 : UDPgalactose pyrophosphohydrolase
2513 : UDPGALtex : 1000.0 : -1000.0 : UDPgalactose transport via diffusion (extracellular to periplasm)
2514 : XANtex : 1000.0 : -1000.0 : Xanthine transport via diffusion (extracellular to periplasm)
2515 : XANtpp : 1000.0 : -1000.0 : Xanthine reversible transport (periplasm)
2516 : XMPtex : 1000.0 : -1000.0 : XMP transport via diffusion (extracellular to periplasm)
2517 : XPPT : 1000.0 : 0.0 : Xanthine phosphoribosyltransferase
2518 : XTSNH : 1000.0 : 0.0 : Xanthosine hydrolase
2519 : XTSNt2rpp : 1000.0 : -1000.0 : Xanthosine transport via proton symport (periplasm)
2520 : XTSNtex : 1000.0 : -1000.0 : Xanthosine transport via diffusion (extracellular to periplasm)
2521 : XYLI1 : 1000.0 : -1000.0 : Xylose isomerase
2522 : XYLI2 : 1000.0 : -1000.0 : Xylose isomerase
2523 : RIBabcpp : 1000.0 : 0.0 : D-ribose transport via ABC system (periplasm)
2524 : XYLK : 1000.0 : 0.0 : Xylulokinase
2525 : XYLK2 : 1000.0 : 0.0 : L-xylulokinase
2526 : UDPGD : 1000.0 : 0.0 : UDPglucose 6-dehydrogenase
2527 : RIBtex : 1000.0 : -1000.0 : Ribose transport via diffusion (extracellular to periplasm)
2528 : UDPGDC : 1000.0 : 0.0 : UDP-glucuronate C-4'' decarboxylase
2529 : UDPGLCURtex : 1000.0 : -1000.0 : UDP-D-glucuronate transport via diffusion (extracellular to periplasm)
2530 : XYLUt2pp : 1000.0 : 0.0 : L-xylulose transport in via proton symport (periplasm)
2531 : UDPGPpp : 1000.0 : 0.0 : UDPglucose pyrophosphohydrolase
2532 : XYLUtex : 1000.0 : -1000.0 : L-xylulose transport via diffusion (extracellular to periplasm)
2533 : RMI : 1000.0 : -1000.0 : L-rhamnose isomerase
2534 : XYLabcpp : 1000.0 : 0.0 : D-xylose transport via ABC system (periplasm)
2535 : XYLt2pp : 1000.0 : 0.0 : D-xylose transport in via proton symport (periplasm)
2536 : UDPGtex : 1000.0 : -1000.0 : UDPglucose transport via diffusion (extracellular to periplasm)
2537 : UDPKAAT : 1000.0 : -1000.0 : UDP-4''-ketopentose:UDP-4-amino-4-deoxy-L-arabinose aminotransferase
2538 : XYLtex : 1000.0 : -1000.0 : D-xylose transport via diffusion (extracellular to periplasm)
2539 : ZN2abcpp : 1000.0 : 0.0 : Zinc (Zn+2) ABC transporter, efflux (periplasm)
2540 : UGLCURPpp : 1000.0 : 0.0 : UDP-D-glucuronate pyrophosphohydrolase (periplasm)
2541 : RMK : 1000.0 : 0.0 : Rhamnulokinase
2542 : UGLT : 1000.0 : -1000.0 : UDPglucose--hexose-1-phosphate uridylyltransferase
2543 : ZN2t3pp : 1000.0 : 0.0 : Zinc (Zn+2) transport out via proton antiport (periplasm)
2544 : ZN2tpp : 1000.0 : 0.0 : Zinc transport in via permease (no H+)
2545 : ZNabcpp : 1000.0 : 0.0 : Zinc (Zn+2) transport via ABC system (periplasm)
2546 : Zn2tex : 1000.0 : -1000.0 : Zinc (Zn+2) transport via diffusion (extracellular to periplasm)
2547 : UGLYCH : 1000.0 : 0.0 : Ureidoglycolate hydrolase
2548 : UGMDDS : 1000.0 : 0.0 : UDP-N-acetylmuramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimeloyl-D-alanyl-D-alanine synthetase
2549 : UHGADA : 1000.0 : 0.0 : UDP-3-O-acetylglucosamine deacetylase
2550 : ULA4NFT : 1000.0 : 0.0 : UDP-L-Ara4N formyltransferase
2551 : RMNtex : 1000.0 : -1000.0 : L-rhamnose transport via diffusion (extracellular to periplasm)
2552 : ULA4Ntppi : 1000.0 : 0.0 : Transport (cytoplasm to periplasm)
2553 : UM3PL : 1000.0 : 0.0 : UDP-N-acetylmuramate:L-alanyl-gamma-D-glutamyl-meso-diaminopimelate ligase
2554 : UM4PCP : 1000.0 : 0.0 : UDP-N-acetylmuramoyl-L-alanyl-D-gamma-glutamyl-meso-2,6-diaminopimelate-D-alanine L,D-carboxypeptidase
2555 : UM4PL : 1000.0 : 0.0 : UDP-N-acetylmuramate:L-alanyl-gamma-D-glutamyl-meso-diaminopimelate-D-alanine ligase
2556 : UMPK : 1000.0 : -1000.0 : UMP kinase
2557 : UMPtex : 1000.0 : -1000.0 : UMP transport via diffusion (extracellular to periplasm)
2558 : UPLA4FNF : 1000.0 : 0.0 : Undecaprenyl phosphate-L-Ara4FN formylase
2559 : RMNtpp : 1000.0 : 0.0 : L-rhamnose transport via proton symport (periplasm)
2560 : UPLA4FNT : 1000.0 : 0.0 : Undecaprenyl phosphate-L-Ara4FN transferase
2561 : UPP3MT : 1000.0 : 0.0 : Uroporphyrinogen methyltransferase
2562 : UPP3S : 1000.0 : 0.0 : Uroporphyrinogen-III synthase
2563 : RMPA : 1000.0 : -1000.0 : Rhamnulose-1-phosphate aldolase
2564 : UPPDC1 : 1000.0 : 0.0 : Uroporphyrinogen decarboxylase (uroporphyrinogen III)
2565 : UPPRT : 1000.0 : 0.0 : Uracil phosphoribosyltransferase
2566 : RNDR1 : 1000.0 : 0.0 : Ribonucleoside-diphosphate reductase (ADP)
2567 : URACPAH : 1000.0 : 0.0 : Peroxyureidoacrylate hydrolase
2568 : URAt2pp_copy1 : 1000.0 : 0.0 : Uracil transport in via proton symport (periplasm)
2569 : RNDR1b : 1000.0 : 0.0 : Ribonucleoside-diphosphate reductase (ADP) (glutaredoxin)
2570 : URAt2pp_copy2 : 1000.0 : -1000.0 : Uracil transport in via proton symport (periplasm)
2571 : URAtex : 1000.0 : -1000.0 : Uracil transport via diffusion (extracellular to periplasm)
2572 : RNDR2 : 1000.0 : 0.0 : Ribonucleoside-diphosphate reductase (GDP)
2573 : URDGLYCD : 1000.0 : 0.0 : Ureidoglycolate dehydrogenase
2574 : UREAtex : 1000.0 : -1000.0 : Urea transport via diffusion (extracellular to periplasm)
2575 : RNDR2b : 1000.0 : 0.0 : Ribonucleoside-diphosphate reductase (GDP) (glutaredoxin)
2576 : UREAtpp : 1000.0 : -1000.0 : Urea transport via facilitate diffusion (periplasm)
2577 : RNDR3 : 1000.0 : 0.0 : Ribonucleoside-diphosphate reductase (CDP)
2578 : RNDR3b : 1000.0 : 0.0 : Ribonucleoside-diphosphate reductase (CDP) (glutaredoxin)
2579 : RNDR4 : 1000.0 : 0.0 : Ribonucleoside-diphosphate reductase (UDP)
2580 : RNDR4b : 1000.0 : 0.0 : Ribonucleoside-diphosphate reductase (UDP) (glutaredoxin)
2581 : RNTR1c2 : 1000.0 : 0.0 : Ribonucleoside-triphosphate reductase (ATP) (flavodoxin)
2582 : RNTR2c2 : 1000.0 : 0.0 : Ribonucleoside-triphosphate reductase (GTP) (flavodoxin)
2583 : RNTR3c2 : 1000.0 : 0.0 : Ribonucleoside-triphosphate reductase (CTP) (flavodoxin)
```