**Synopsis:** List the reactants and products for each reaction in a model, with Cameo.

**Usage:** `python astools.py cameo-rxn-cpds [option]`

where `[option]` can be 

* `model`: Model acceptable by Cameo (see http://cameo.bio/02-import-models.html).

**For example:** 
```
python astools.py cameo-rxn-cpds --model=iJO1366
```

**Working example:**
```
D:\Dropbox\MyProjects\astoolkit>python astools.py cameo-rxn-cpds --model=iJO1366
C:\Users\mauri\.conda\envs\py37\lib\site-packages\cameo\visualization\plotting\__init__.py:52 UserWarning: Cannot import any plotting library. Please install one of 'plotly', 'bokeh' or 'ggplot' if you want to use any plotting function.

This operation uses Cameo (https://github.com/biosustain/cameo). If you used it in your study, please cite: Cardoso, J.G., Jensen, K., Lieven, C., Lærke Hansen, A.S., Galkina, S., Beber, M., Ozdemir, E., Herrgård, M.J., Redestig, H. and Sonnenschein, N., 2018. Cameo: a Python library for computer aided metabolic engineering and optimization of cell factories. ACS synthetic biology, 7(4), pp.1163-1166.


Load model: iJO1366

Number : Reaction ID : Reactants : Products : Reaction Name
1 : EX_cm_e : cm_e :  : Chloramphenicol exchange
2 : EX_cmp_e : cmp_e :  : CMP exchange
3 : EX_co2_e : co2_e :  : CO2 exchange
4 : EX_cobalt2_e : cobalt2_e :  : Co2+ exchange
5 : DM_4crsol_c : 4crsol_c :  : Sink needed to allow p-Cresol to leave system
6 : DM_5drib_c : 5drib_c :  : Sink needed to allow 5'-deoxyribose to leave system
7 : DM_aacald_c : aacald_c :  : Sink needed to allow aminoacetaldehyde to leave system
8 : DM_amob_c : amob_c :  : Sink needed to allow S-Adenosyl-4-methylthio-2-oxobutanoate to leave system
9 : DM_mththf_c : mththf_c :  : Sink needed to allow (2R,4S)-2-methyl-2,3,3,4-tetrahydroxytetrahydrofuran to leave system
10 : EX_colipa_e : colipa_e :  : Core oligosaccharide lipid A exchange
11 : DM_oxam_c : oxam_c :  : Sink needed to allow oxamate to leave system
12 : EX_glc__D_e : glc__D_e :  : D-Glucose exchange
13 : EX_glcn_e : glcn_e :  : D-Gluconate exchange
14 : BIOMASS_Ec_iJO1366_WT_53p95M : 10fthf_c|2dmmql8_c|2fe2s_c|4fe4s_c|5mthf_c|accoa_c|adocbl_c|ala__L_c|amet_c|arg__L_c|asn__L_c|asp__L_c|atp_c|bmocogdp_c|btn_c|ca2_c|chor_c|cl_c|clpn160_p|clpn161_p|clpn181_p|coa_c|cobalt2_c|colipa_e|ctp_c|cu2_c|cys__L_c|datp_c|dctp_c|dgtp_c|dttp_c|enter_c|fad_c|fe2_c|fe3_c|gln__L_c|glu__L_c|gly_c|glycogen_c|gthrd_c|gtp_c|h2o_c|hemeO_c|his__L_c|ile__L_c|k_c|leu__L_c|lipopb_c|lys__L_c|malcoa_c|met__L_c|mg2_c|mlthf_c|mn2_c|mobd_c|mococdp_c|mocogdp_c|mql8_c|murein3p3p_p|murein3px4p_p|murein4p4p_p|murein4px4p_p|murein4px4px4p_p|nad_c|nadh_c|nadp_c|nadph_c|nh4_c|ni2_c|pe160_c|pe160_p|pe161_c|pe161_p|pe181_c|pe181_p|pg160_c|pg160_p|pg161_c|pg161_p|pg181_c|pg181_p|phe__L_c|pheme_c|pro__L_c|ptrc_c|pydx5p_c|q8h2_c|ribflv_c|ser__L_c|sheme_c|so4_c|spmd_c|succoa_c|thf_c|thmpp_c|thr__L_c|trp__L_c|tyr__L_c|udcpdp_c|utp_c|val__L_c|zn2_c : adp_c|h_c|pi_c|ppi_c : E. coli biomass objective function (iJO1366) - WT - with 53.95 GAM estimate
15 : EX_glcr_e : glcr_e :  : D-Glucarate exchange
16 : EX_colipap_e : colipap_e :  : Core oligosaccharide lipid A diphosphate exchange
17 : EX_glcur_e : glcur_e :  : D-Glucuronate exchange
18 : EX_glcur1p_e : glcur1p_e :  : D-Glucuronate 1-phosphate exchange
19 : BIOMASS_Ec_iJO1366_core_53p95M : 10fthf_c|2fe2s_c|2ohph_c|4fe4s_c|ala__L_c|amet_c|arg__L_c|asn__L_c|asp__L_c|atp_c|bmocogdp_c|btn_c|ca2_c|cl_c|coa_c|cobalt2_c|ctp_c|cu2_c|cys__L_c|datp_c|dctp_c|dgtp_c|dttp_c|fad_c|fe2_c|fe3_c|gln__L_c|glu__L_c|gly_c|gtp_c|h2o_c|his__L_c|ile__L_c|k_c|kdo2lipid4_e|leu__L_c|lys__L_c|met__L_c|mg2_c|mlthf_c|mn2_c|mobd_c|murein5px4p_p|nad_c|nadp_c|nh4_c|ni2_c|pe160_c|pe160_p|pe161_c|pe161_p|phe__L_c|pheme_c|pro__L_c|pydx5p_c|ribflv_c|ser__L_c|sheme_c|so4_c|thf_c|thmpp_c|thr__L_c|trp__L_c|tyr__L_c|udcpdp_c|utp_c|val__L_c|zn2_c : adp_c|h_c|pi_c|ppi_c : E. coli biomass objective function (iJO1366) - core - with 53.95 GAM estimate
20 : EX_12ppd__R_e : 12ppd__R_e :  : (R)-Propane-1,2-diol exchange
21 : EX_gln__L_e : gln__L_e :  : L-Glutamine exchange
22 : EX_cpgn_e : cpgn_e :  : Coprogen exchange
23 : EX_glu__L_e : glu__L_e :  : L-Glutamate exchange
24 : EX_gly_e : gly_e :  : Glycine exchange
25 : EX_glyald_e : glyald_e :  : D-Glyceraldehyde exchange
26 : EX_glyb_e : glyb_e :  : Glycine betaine exchange
27 : EX_glyc_e : glyc_e :  : Glycerol exchange
28 : EX_12ppd__S_e : 12ppd__S_e :  : (S)-Propane-1,2-diol exchange
29 : EX_14glucan_e : 14glucan_e :  : 1,4-alpha-D-glucan exchange
30 : EX_cpgn_un_e : cpgn_un_e :  : Coprogen unloaded (no Fe(III)) exchange
31 : EX_15dap_e : 15dap_e :  : 1,5-Diaminopentane exchange
32 : EX_glyc__R_e : glyc__R_e :  : (R)-Glycerate exchange
33 : EX_glyc2p_e : glyc2p_e :  : Glycerol 2-phosphate exchange
34 : EX_23camp_e : 23camp_e :  : 2',3'-Cyclic AMP exchange
35 : EX_23ccmp_e : 23ccmp_e :  : 2',3'-Cyclic CMP exchange
36 : EX_23cgmp_e : 23cgmp_e :  : 2',3'-Cyclic GMP exchange
37 : EX_23cump_e : 23cump_e :  : 2',3'-Cyclic UMP exchange
38 : EX_23dappa_e : 23dappa_e :  : 2,3-diaminopropionate exchange
39 : EX_26dap__M_e : 26dap__M_e :  : Meso-2,6-Diaminoheptanedioate exchange
40 : EX_glyc3p_e : glyc3p_e :  : Glycerol 3-phosphate exchange
41 : EX_glyclt_e : glyclt_e :  : Glycolate exchange
42 : EX_gmp_e : gmp_e :  : GMP exchange
43 : EX_gsn_e : gsn_e :  : Guanosine exchange
44 : EX_gthox_e : gthox_e :  : Oxidized glutathione exchange
45 : EX_gthrd_e : gthrd_e :  : Reduced glutathione exchange
46 : EX_gtp_e : gtp_e :  : GTP exchange
47 : EX_gua_e : gua_e :  : Guanine exchange
48 : EX_h_e : h_e :  : H+ exchange
49 : EX_h2_e : h2_e :  : H2 exchange
50 : EX_h2o_e : h2o_e :  : H2O exchange
51 : EX_h2o2_e : h2o2_e :  : Hydrogen peroxide exchange
52 : EX_h2s_e : h2s_e :  : Hydrogen sulfide exchange
53 : EX_hacolipa_e : hacolipa_e :  : Hepta-acylated core oligosaccharide lipid A (E. coli) exchange
54 : EX_halipa_e : halipa_e :  : Hepta-acylated KDO(2)-lipid (A) exchange
55 : EX_hdca_e : hdca_e :  : Hexadecanoate (n-C16:0) exchange
56 : EX_hdcea_e : hdcea_e :  : Hexadecenoate (n-C16:1) exchange
57 : EX_hg2_e : hg2_e :  : Hg2+ exchange
58 : EX_his__L_e : his__L_e :  : L-Histidine exchange
59 : EX_2ddglcn_e : 2ddglcn_e :  : 2-Dehydro-3-deoxy-D-gluconate exchange
60 : EX_34dhpac_e : 34dhpac_e :  : 3,4-Dihydroxyphenylacetaldehyde exchange
61 : EX_3amp_e : 3amp_e :  : 3'-AMP exchange
62 : EX_3cmp_e : 3cmp_e :  : 3'-cmp exchange
63 : EX_3gmp_e : 3gmp_e :  : 3'-GMP exchange
64 : EX_3hcinnm_e : 3hcinnm_e :  : 3-hydroxycinnamic acid exchange
65 : EX_3hpp_e : 3hpp_e :  : 3-Hydroxypropanoate exchange
66 : EX_3hpppn_e : 3hpppn_e :  : 3-(3-hydroxy-phenyl)propionate exchange
67 : EX_hom__L_e : hom__L_e :  : L-Homoserine exchange
68 : EX_hxa_e : hxa_e :  : Hexanoate (n-C6:0) exchange
69 : EX_hxan_e : hxan_e :  : Hypoxanthine exchange
70 : EX_idon__L_e : idon__L_e :  : L-Idonate exchange
71 : EX_3ump_e : 3ump_e :  : 3'-UMP exchange
72 : EX_4abut_e : 4abut_e :  : 4-Aminobutanoate exchange
73 : EX_4hoxpacd_e : 4hoxpacd_e :  : 4-Hydroxyphenylacetaldehyde exchange
74 : EX_5dglcn_e : 5dglcn_e :  : 5-Dehydro-D-gluconate exchange
75 : EX_5mtr_e : 5mtr_e :  : 5-Methylthio-D-ribose exchange
76 : EX_LalaDglu_e : LalaDglu_e :  : L-alanine-D-glutamate exchange
77 : EX_ile__L_e : ile__L_e :  : L-Isoleucine exchange
78 : EX_imp_e : imp_e :  : IMP exchange
79 : EX_indole_e : indole_e :  : Indole exchange
80 : EX_inost_e : inost_e :  : Myo-Inositol exchange
81 : EX_ins_e : ins_e :  : Inosine exchange
82 : EX_isetac_e : isetac_e :  : Isethionic acid exchange
83 : EX_k_e : k_e :  : K+ exchange
84 : EX_LalaDgluMdap_e : LalaDgluMdap_e :  : L-alanine-D-glutamate-meso-2,6-diaminoheptanedioate exchange
85 : EX_LalaDgluMdapDala_e : LalaDgluMdapDala_e :  : L-alanine-D-glutamate-meso-2,6-diaminoheptanedioate-D-alanine exchange
86 : EX_LalaLglu_e : LalaLglu_e :  : L-alanine-L-glutamate exchange
87 : EX_kdo2lipid4_e : kdo2lipid4_e :  : KDO(2)-lipid IV(A) exchange
88 : EX_ac_e : ac_e :  : Acetate exchange
89 : EX_crn_e : crn_e :  : L-Carnitine exchange
90 : EX_acac_e : acac_e :  : Acetoacetate exchange
91 : EX_acald_e : acald_e :  : Acetaldehyde exchange
92 : EX_lac__D_e : lac__D_e :  : D-lactate exchange
93 : EX_lac__L_e : lac__L_e :  : L-Lactate exchange
94 : EX_crn__D_e : crn__D_e :  : D-carnitine exchange
95 : EX_lcts_e : lcts_e :  : Lactose exchange
96 : EX_acgal_e : acgal_e :  : N-Acetyl-D-galactosamine exchange
97 : EX_acgal1p_e : acgal1p_e :  : N-Acetyl-D-galactosamine 1-phosphate exchange
98 : EX_acgam_e : acgam_e :  : N-Acetyl-D-glucosamine exchange
99 : EX_leu__L_e : leu__L_e :  : L-Leucine exchange
100 : EX_csn_e : csn_e :  : Cytosine exchange
101 : EX_acgam1p_e : acgam1p_e :  : N-Acetyl-D-glucosamine 1-phosphate exchange
102 : EX_acmana_e : acmana_e :  : N-Acetyl-D-mannosamine exchange
103 : EX_acmum_e : acmum_e :  : N-Acetylmuramate exchange
104 : EX_lipa_e : lipa_e :  : KDO(2)-lipid (A) exchange
105 : EX_cu_e : cu_e :  : Cu+ exchange
106 : EX_lipa_cold_e : lipa_cold_e :  : Cold adapted KDO(2)-lipid (A) exchange
107 : EX_acnam_e : acnam_e :  : N-Acetylneuraminate exchange
108 : EX_acolipa_e : acolipa_e :  : 4-Amino-4-deoxy-L-arabinose modified core oligosaccharide lipid A exchange
109 : EX_cu2_e : cu2_e :  : Cu2+ exchange
110 : EX_acser_e : acser_e :  : O-Acetyl-L-serine exchange
111 : EX_ade_e : ade_e :  : Adenine exchange
112 : EX_adn_e : adn_e :  : Adenosine exchange
113 : EX_adocbl_e : adocbl_e :  : Adenosylcobalamin exchange
114 : EX_ag_e : ag_e :  : Silver exchange
115 : EX_lipoate_e : lipoate_e :  : Lipoate exchange
116 : EX_lys__L_e : lys__L_e :  : L-Lysine exchange
117 : EX_lyx__L_e : lyx__L_e :  : L-Lyxose exchange
118 : EX_mal__D_e : mal__D_e :  : D-Malate exchange
119 : EX_agm_e : agm_e :  : Agmatine exchange
120 : EX_akg_e : akg_e :  : 2-Oxoglutarate exchange
121 : EX_cyan_e : cyan_e :  : Hydrogen cyanide exchange
122 : EX_ala_B_e : ala_B_e :  : Beta-Alanine exchange
123 : EX_ala__D_e : ala__D_e :  : D-Alanine exchange
124 : EX_ala__L_e : ala__L_e :  : L-Alanine exchange
125 : EX_alaala_e : alaala_e :  : D-Alanyl-D-alanine exchange
126 : EX_all__D_e : all__D_e :  : D-Allose exchange
127 : EX_alltn_e : alltn_e :  : Allantoin exchange
128 : EX_amp_e : amp_e :  : AMP exchange
129 : EX_anhgm_e : anhgm_e :  : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramic acid exchange
130 : EX_arab__L_e : arab__L_e :  : L-Arabinose exchange
131 : EX_mal__L_e : mal__L_e :  : L-Malate exchange
132 : EX_malt_e : malt_e :  : Maltose exchange
133 : EX_malthx_e : malthx_e :  : Maltohexaose exchange
134 : EX_maltpt_e : maltpt_e :  : Maltopentaose exchange
135 : EX_malttr_e : malttr_e :  : Maltotriose exchange
136 : EX_maltttr_e : maltttr_e :  : Maltotetraose exchange
137 : EX_man_e : man_e :  : D-Mannose exchange
138 : EX_cynt_e : cynt_e :  : Cyanate exchange
139 : EX_man6p_e : man6p_e :  : D-Mannose 6-phosphate exchange
140 : EX_manglyc_e : manglyc_e :  : 2(alpha-D-Mannosyl)-D-glycerate exchange
141 : EX_melib_e : melib_e :  : Melibiose exchange
142 : EX_cys__D_e : cys__D_e :  : D-Cysteine exchange
143 : EX_meoh_e : meoh_e :  : Methanol exchange
144 : EX_met__D_e : met__D_e :  : D-Methionine exchange
145 : EX_arbt_e : arbt_e :  : Arbutin exchange
146 : EX_arbtn_e : arbtn_e :  : Aerobactin minus Fe3 exchange
147 : EX_arbtn_fe3_e : arbtn_fe3_e :  : Aerobactin exchange
148 : EX_met__L_e : met__L_e :  : L-Methionine exchange
149 : EX_cys__L_e : cys__L_e :  : L-Cysteine exchange
150 : EX_metsox_R__L_e : metsox_R__L_e :  : L-methionine-R-sulfoxide exchange
151 : EX_metsox_S__L_e : metsox_S__L_e :  : L-Methionine S-oxide exchange
152 : EX_mg2_e : mg2_e :  : Mg exchange
153 : EX_mincyc_e : mincyc_e :  : Minocycline exchange
154 : EX_minohp_e : minohp_e :  : Myo-Inositol hexakisphosphate exchange
155 : EX_mmet_e : mmet_e :  : S-Methyl-L-methionine exchange
156 : EX_arg__L_e : arg__L_e :  : L-Arginine exchange
157 : EX_ascb__L_e : ascb__L_e :  : L-Ascorbate exchange
158 : EX_asn__L_e : asn__L_e :  : L-Asparagine exchange
159 : EX_aso3_e : aso3_e :  : Arsenite exchange
160 : EX_asp__L_e : asp__L_e :  : L-Aspartate exchange
161 : EX_btn_e : btn_e :  : Biotin exchange
162 : EX_but_e : but_e :  : Butyrate (n-C4:0) exchange
163 : EX_mn2_e : mn2_e :  : Mn2+ exchange
164 : EX_mnl_e : mnl_e :  : D-Mannitol exchange
165 : EX_mobd_e : mobd_e :  : Molybdate exchange
166 : EX_mso3_e : mso3_e :  : Methanesulfonate exchange
167 : EX_n2o_e : n2o_e :  : Nitrous oxide exchange
168 : EX_na1_e : na1_e :  : Sodium exchange
169 : EX_nac_e : nac_e :  : Nicotinate exchange
170 : EX_nh4_e : nh4_e :  : Ammonia exchange
171 : EX_butso3_e : butso3_e :  : Butanesulfonate exchange
172 : EX_ca2_e : ca2_e :  : Calcium exchange
173 : EX_cbi_e : cbi_e :  : Cobinamide exchange
174 : EX_cytd_e : cytd_e :  : Cytidine exchange
175 : EX_cbl1_e : cbl1_e :  : Cob(I)alamin exchange
176 : EX_cd2_e : cd2_e :  : Cadmium exchange
177 : EX_cgly_e : cgly_e :  : Cys-Gly exchange
178 : EX_ni2_e : ni2_e :  : Ni2+ exchange
179 : EX_nmn_e : nmn_e :  : NMN exchange
180 : EX_no_e : no_e :  : Nitric oxide exchange
181 : EX_no2_e : no2_e :  : Nitrite exchange
182 : EX_no3_e : no3_e :  : Nitrate exchange
183 : EX_novbcn_e : novbcn_e :  : Novobiocin exchange
184 : EX_o16a4colipa_e : o16a4colipa_e :  : (O16 antigen)x4 core oligosaccharide lipid A exchange
185 : EX_o2_e : o2_e :  : O2 exchange
186 : EX_o2s_e : o2s_e :  : Superoxide anion exchange
187 : EX_ocdca_e : ocdca_e :  : Octadecanoate (n-C18:0) exchange
188 : EX_ocdcea_e : ocdcea_e :  : Octadecenoate (n-C18:1) exchange
189 : EX_octa_e : octa_e :  : Octanoate (n-C8:0) exchange
190 : EX_orn_e : orn_e :  : Ornithine exchange
191 : EX_orot_e : orot_e :  : Orotate exchange
192 : EX_pacald_e : pacald_e :  : Phenylacetaldehyde exchange
193 : EX_peamn_e : peamn_e :  : Phenethylamine exchange
194 : EX_phe__L_e : phe__L_e :  : L-Phenylalanine exchange
195 : EX_pheme_e : pheme_e :  : Protoheme exchange
196 : EX_chol_e : chol_e :  : Choline exchange
197 : EX_chtbs_e : chtbs_e :  : Chitobiose exchange
198 : EX_cit_e : cit_e :  : Citrate exchange
199 : EX_cl_e : cl_e :  : Chloride exchange
200 : EX_pi_e : pi_e :  : Phosphate exchange
201 : EX_dad_2_e : dad_2_e :  : Deoxyadenosine exchange
202 : EX_pnto__R_e : pnto__R_e :  : (R)-Pantothenate exchange
203 : EX_ppa_e : ppa_e :  : Propionate exchange
204 : EX_damp_e : damp_e :  : DAMP exchange
205 : EX_ppal_e : ppal_e :  : Propanal exchange
206 : EX_dca_e : dca_e :  : Decanoate (n-C10:0) exchange
207 : EX_pppn_e : pppn_e :  : Phenylpropanoate exchange
208 : EX_ppt_e : ppt_e :  : Phosphonate exchange
209 : EX_dcmp_e : dcmp_e :  : DCMP exchange
210 : EX_pro__L_e : pro__L_e :  : L-Proline exchange
211 : EX_dcyt_e : dcyt_e :  : Deoxycytidine exchange
212 : EX_progly_e : progly_e :  : L-Prolinylglycine exchange
213 : EX_psclys_e : psclys_e :  : Psicoselysine exchange
214 : EX_ddca_e : ddca_e :  : Dodecanoate (n-C12:0) exchange
215 : EX_pser__L_e : pser__L_e :  : O-Phospho-L-serine exchange
216 : EX_ptrc_e : ptrc_e :  : Putrescine exchange
217 : EX_dgmp_e : dgmp_e :  : DGMP exchange
218 : EX_dgsn_e : dgsn_e :  : Deoxyguanosine exchange
219 : EX_val__L_e : val__L_e :  : L-Valine exchange
220 : EX_xan_e : xan_e :  : Xanthine exchange
221 : EX_dha_e : dha_e :  : Dihydroxyacetone exchange
222 : EX_xmp_e : xmp_e :  : Xanthosine 5'-phosphate exchange
223 : EX_dimp_e : dimp_e :  : DIMP exchange
224 : EX_din_e : din_e :  : Deoxyinosine exchange
225 : EX_xtsn_e : xtsn_e :  : Xanthosine exchange
226 : EX_pydam_e : pydam_e :  : Pyridoxamine exchange
227 : EX_xyl__D_e : xyl__D_e :  : D-Xylose exchange
228 : EX_xylu__L_e : xylu__L_e :  : L-Xylulose exchange
229 : EX_zn2_e : zn2_e :  : Zinc exchange
230 : 12DGR120tipp : 12dgr120_p : 12dgr120_c : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C12:0)
231 : 12DGR140tipp : 12dgr140_p : 12dgr140_c : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C14:0)
232 : 12DGR141tipp : 12dgr141_p : 12dgr141_c : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C14:1)
233 : 12DGR160tipp : 12dgr160_p : 12dgr160_c : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C16:0)
234 : 12DGR161tipp : 12dgr161_p : 12dgr161_c : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C16:1)
235 : 12DGR180tipp : 12dgr180_p : 12dgr180_c : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C18:0)
236 : EX_pydx_e : pydx_e :  : Pyridoxal exchange
237 : EX_pydxn_e : pydxn_e :  : Pyridoxine exchange
238 : EX_pyr_e : pyr_e :  : Pyruvate exchange
239 : EX_quin_e : quin_e :  : Quinate exchange
240 : EX_r5p_e : r5p_e :  : Alpha-D-Ribose 5-phosphate exchange
241 : EX_rfamp_e : rfamp_e :  : Rifampin exchange
242 : EX_rib__D_e : rib__D_e :  : D-Ribose exchange
243 : EX_rmn_e : rmn_e :  : L-Rhamnose exchange
244 : EX_sbt__D_e : sbt__D_e :  : D-Sorbitol exchange
245 : EX_sel_e : sel_e :  : Selenate exchange
246 : EX_ser__D_e : ser__D_e :  : D-Serine exchange
247 : EX_ser__L_e : ser__L_e :  : L-Serine exchange
248 : EX_skm_e : skm_e :  : Shikimate exchange
249 : 12DGR181tipp : 12dgr181_p : 12dgr181_c : 1,2 diacylglycerol transport via flipping (periplasm to cytoplasm, n-C18:1)
250 : 12PPDRtex : 12ppd__R_e : 12ppd__R_p : (R)-Propane-1,2-diol transport via diffusion (extracellular to periplasm)
251 : 12PPDRtpp : 12ppd__R_p : 12ppd__R_c : (R)-Propane-1,2-diol facilitated transport (periplasm)
252 : EX_dms_e : dms_e :  : Dimethyl sulfide exchange
253 : 12PPDStex : 12ppd__S_e : 12ppd__S_p : (S)-Propane-1,2-diol transport via diffusion (extracellular to periplasm)
254 : 12PPDStpp : 12ppd__S_p : 12ppd__S_c : (S)-Propane-1,2-diol facilitated transport (periplasm)
255 : 14GLUCANabcpp : 14glucan_p|atp_c|h2o_c : 14glucan_c|adp_c|h_c|pi_c : 1,4-alpha-D-glucan transport via ABC system (periplasm)
256 : EX_slnt_e : slnt_e :  : Selenite exchange
257 : EX_so2_e : so2_e :  : Sulfur dioxide exchange
258 : EX_so3_e : so3_e :  : Sulfite exchange
259 : EX_dmso_e : dmso_e :  : Dimethyl sulfoxide exchange
260 : EX_so4_e : so4_e :  : Sulfate exchange
261 : EX_spmd_e : spmd_e :  : Spermidine exchange
262 : EX_succ_e : succ_e :  : Succinate exchange
263 : 14GLUCANtexi : 14glucan_e : 14glucan_p : 1,4-alpha-D-glucan transport via diffusion (extracellular to periplasm) irreversible
264 : 23CAMPtex : 23camp_e : 23camp_p : 23cAMP transport via diffusion (extracellular to periplasm)
265 : 23CCMPtex : 23ccmp_e : 23ccmp_p : 23cCMP transport via diffusion (extracellular to periplasm)
266 : EX_sucr_e : sucr_e :  : Sucrose exchange
267 : EX_sulfac_e : sulfac_e :  : Sulfoacetate exchange
268 : 23CGMPtex : 23cgmp_e : 23cgmp_p : 23cGMP transport via diffusion (extracellular to periplasm)
269 : EX_tartr__D_e : tartr__D_e :  : D-tartrate exchange
270 : 23CUMPtex : 23cump_e : 23cump_p : 23cUMP transport via diffusion (extracellular to periplasm)
271 : EX_dopa_e : dopa_e :  : Dopamine exchange
272 : 23DAPPAt2pp : 23dappa_p|h_p : 23dappa_c|h_c : 2,3-diaminopropionate transport in via proton symport
273 : 23DAPPAtex : 23dappa_e : 23dappa_p : 2,3-diaminopropionate transport via diffusion
274 : 23PDE2pp : 23cump_p|h2o_p : 3ump_p|h_p : 2',3'-cyclic-nucleotide phosphodiesterase (UMP) (periplasm)
275 : 23PDE4pp : 23ccmp_p|h2o_p : 3cmp_p|h_p : 2',3'-cyclic-nucleotide phosphodiesterase (CMP) (periplasm)
276 : EX_tartr__L_e : tartr__L_e :  : L-tartrate exchange
277 : EX_taur_e : taur_e :  : Taurine exchange
278 : EX_tcynt_e : tcynt_e :  : Thiocyanate exchange
279 : 23PDE7pp : 23camp_p|h2o_p : 3amp_p|h_p : 2',3'-cyclic-nucleotide phosphodiesterase (AMP) (periplasm)
280 : 23PDE9pp : 23cgmp_p|h2o_p : 3gmp_p|h_p : 2',3'-cyclic-nucleotide phosphodiesterase (GMP) (periplasm)
281 : EX_doxrbcn_e : doxrbcn_e :  : Doxorubicin exchange
282 : 26DAHtex : 26dap__M_e : 26dap__M_p : Meso-2,6-Diaminoheptanedioate transport via diffusion (extracellular to periplasm)
283 : 2AGPA120tipp : 2ddecg3p_p : 2ddecg3p_c : 2-Acyl-sn-glycero-3-phosphatidate (n-C12:0) transporter via facilitated diffusion (periplasm)
284 : EX_thm_e : thm_e :  : Thiamin exchange
285 : EX_thr__L_e : thr__L_e :  : L-Threonine exchange
286 : EX_dtmp_e : dtmp_e :  : DTMP exchange
287 : EX_thrp_e : thrp_e :  : L-Threonine O-3-phosphate exchange
288 : 2AGPA140tipp : 2tdecg3p_p : 2tdecg3p_c : 2-Acyl-sn-glycero-3-phosphatidate (n-C14:0) transporter via facilitated diffusion (periplasm)
289 : 2AGPA141tipp : 2tdec7eg3p_p : 2tdec7eg3p_c : 2-Acyl-sn-glycero-3-phosphatidate (n-C14:1) transporter via facilitated diffusion (periplasm)
290 : EX_thym_e : thym_e :  : Thymine exchange
291 : EX_dump_e : dump_e :  : DUMP exchange
292 : EX_thymd_e : thymd_e :  : Thymidine exchange
293 : 2AGPA160tipp : 2hdecg3p_p : 2hdecg3p_c : 2-Acyl-sn-glycero-3-phosphatidate (n-C16:0) transporter via facilitated diffusion (periplasm)
294 : 2AGPA161tipp : 2hdec9eg3p_p : 2hdec9eg3p_c : 2-Acyl-sn-glycero-3-phosphatidate (n-C16:1) transporter via facilitated diffusion (periplasm)
295 : EX_tma_e : tma_e :  : Trimethylamine exchange
296 : EX_duri_e : duri_e :  : Deoxyuridine exchange
297 : EX_tmao_e : tmao_e :  : Trimethylamine N-oxide exchange
298 : EX_tre_e : tre_e :  : Trehalose exchange
299 : EX_trp__L_e : trp__L_e :  : L-Tryptophan exchange
300 : 2AGPA180tipp : 2odecg3p_p : 2odecg3p_c : 2-Acyl-sn-glycero-3-phosphatidate (n-C18:0) transporter via facilitated diffusion (periplasm)
301 : 2AGPA181tipp : 2odec11eg3p_p : 2odec11eg3p_c : 2-Acyl-sn-glycero-3-phosphatidate (n-C18:1) transporter via facilitated diffusion (periplasm)
302 : 2AGPE120tipp : 2agpe120_p : 2agpe120_c : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C12:0) transporter via facilitated diffusion (periplasm)
303 : 2AGPE140tipp : 2agpe140_p : 2agpe140_c : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C14:0) transporter via facilitated diffusion (periplasm)
304 : 2AGPE141tipp : 2agpe141_p : 2agpe141_c : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C14:1) transporter via facilitated diffusion (periplasm)
305 : 2AGPE160tipp : 2agpe160_p : 2agpe160_c : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C16:0) transporter via facilitated diffusion (periplasm)
306 : EX_tsul_e : tsul_e :  : Thiosulfate exchange
307 : EX_eca4colipa_e : eca4colipa_e :  : (enterobacterial common antigen)x4 core oligosaccharide lipid A exchange
308 : EX_ttdca_e : ttdca_e :  : Tetradecanoate (n-C14:0) exchange
309 : 2AGPE161tipp : 2agpe161_p : 2agpe161_c : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C16:1) transporter via facilitated diffusion (periplasm)
310 : 2AGPE180tipp : 2agpe180_p : 2agpe180_c : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C18:0) transporter via facilitated diffusion (periplasm)
311 : 2AGPE181tipp : 2agpe181_p : 2agpe181_c : 2-Acyl-sn-glycero-3-phosphoethanolamine (n-C18:1) transporter via facilitated diffusion (periplasm)
312 : 2AGPEAT120 : 2agpe120_c|atp_c|ddca_c : amp_c|pe120_c|ppi_c : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C12:0)
313 : EX_ttdcea_e : ttdcea_e :  : Tetradecenoate (n-C14:1) exchange
314 : EX_enlipa_e : enlipa_e :  : Phosphoethanolamine KDO(2)-lipid (A) exchange
315 : 2AGPEAT140 : 2agpe140_c|atp_c|ttdca_c : amp_c|pe140_c|ppi_c : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C14:0)
316 : 2AGPEAT141 : 2agpe141_c|atp_c|ttdcea_c : amp_c|pe141_c|ppi_c : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C14:1)
317 : 2AGPEAT160 : 2agpe160_c|atp_c|hdca_c : amp_c|pe160_c|ppi_c : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C16:0)
318 : EX_ttrcyc_e : ttrcyc_e :  : Tetracycline exchange
319 : EX_enter_e : enter_e :  : Enterochelin exchange
320 : 2AGPEAT161 : 2agpe161_c|atp_c|hdcea_c : amp_c|pe161_c|ppi_c : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C16:1)
321 : EX_etha_e : etha_e :  : Ethanolamine exchange
322 : 2AGPEAT180 : 2agpe180_c|atp_c|ocdca_c : amp_c|pe180_c|ppi_c : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C18:0)
323 : 2AGPEAT181 : 2agpe181_c|atp_c|ocdcea_c : amp_c|pe181_c|ppi_c : 2-acyl-glycerophospho-ethanolamine acyltransferase (n-C18:1)
324 : EX_tungs_e : tungs_e :  : Tungstate exchange
325 : EX_tym_e : tym_e :  : Tyramine exchange
326 : 2AGPG120tipp : 2agpg120_p : 2agpg120_c : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C12:0) transporter via facilitated diffusion (periplasm)
327 : EX_ethso3_e : ethso3_e :  : Ethanesulfonate exchange
328 : 2AGPG140tipp : 2agpg140_p : 2agpg140_c : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C14:0) transporter via facilitated diffusion (periplasm)
329 : 2AGPG141tipp : 2agpg141_p : 2agpg141_c : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C14:1) transporter via facilitated diffusion (periplasm)
330 : 2AGPG160tipp : 2agpg160_p : 2agpg160_c : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C16:0) transporter via facilitated diffusion (periplasm)
331 : 2AGPG161tipp : 2agpg161_p : 2agpg161_c : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C16:1) transporter via facilitated diffusion (periplasm)
332 : EX_tyr__L_e : tyr__L_e :  : L-Tyrosine exchange
333 : EX_tyrp_e : tyrp_e :  : Phosphotyrosine exchange
334 : EX_uacgam_e : uacgam_e :  : UDP-N-acetyl-D-glucosamine exchange
335 : EX_udpacgal_e : udpacgal_e :  : UDP-N-acetyl-D-galactosamine exchange
336 : EX_udpg_e : udpg_e :  : UDPglucose exchange
337 : 2AGPG180tipp : 2agpg180_p : 2agpg180_c : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C18:0) transporter via facilitated diffusion (periplasm)
338 : 2AGPG181tipp : 2agpg181_p : 2agpg181_c : 2-Acyl-sn-glycero-3-phosphoglycerol (n-C18:1) transporter via facilitated diffusion (periplasm)
339 : 2AGPGAT120 : 2agpg120_c|atp_c|ddca_c : amp_c|pg120_c|ppi_c : 2-acyl-glycerophospho-glycerol acyltransferase (n-C12:0)
340 : EX_udpgal_e : udpgal_e :  : UDPgalactose exchange
341 : EX_etoh_e : etoh_e :  : Ethanol exchange
342 : EX_udpglcur_e : udpglcur_e :  : UDP-D-glucuronate exchange
343 : 2AGPGAT140 : 2agpg140_c|atp_c|ttdca_c : amp_c|pg140_c|ppi_c : 2-acyl-glycerophospho-glycerol acyltransferase (n-C14:0)
344 : 2AGPGAT141 : 2agpg141_c|atp_c|ttdcea_c : amp_c|pg141_c|ppi_c : 2-acyl-glycerophospho-glycerol acyltransferase (n-C14:1)
345 : 2AGPGAT160 : 2agpg160_c|atp_c|hdca_c : amp_c|pg160_c|ppi_c : 2-acyl-glycerophospho-glycerol acyltransferase (n-C16:0)
346 : 2AGPGAT161 : 2agpg161_c|atp_c|hdcea_c : amp_c|pg161_c|ppi_c : 2-acyl-glycerophospho-glycerol acyltransferase (n-C16:1)
347 : EX_ump_e : ump_e :  : UMP exchange
348 : 2AGPGAT180 : 2agpg180_c|atp_c|ocdca_c : amp_c|pg180_c|ppi_c : 2-acyl-glycerophospho-glycerol acyltransferase (n-C18:0)
349 : EX_f6p_e : f6p_e :  : D-fructose 6-phosphate exchange
350 : 2AGPGAT181 : 2agpg181_c|atp_c|ocdcea_c : amp_c|pg181_c|ppi_c : 2-acyl-glycerophospho-glycerol acyltransferase (n-C18:1)
351 : EX_ura_e : ura_e :  : Uracil exchange
352 : 2DGULRGx : 2dhguln_c|h_c|nadh_c : glcn_c|nad_c : 2-Dehydro-L-gulonate reductase to gluconate (NADH)
353 : EX_urea_e : urea_e :  : Urea exchange
354 : 2DGULRGy : 2dhguln_c|h_c|nadph_c : glcn_c|nadp_c : 2-Dehydro-L-gulonate reductase to gluconate (NADPH)
355 : EX_fald_e : fald_e :  : Formaldehyde exchange
356 : 2DGULRx : 2dhguln_c|h_c|nadh_c : idon__L_c|nad_c : 2-dehydro-L-gulonate reductase (NADH)
357 : 2DGULRy : 2dhguln_c|h_c|nadph_c : idon__L_c|nadp_c : 2-dehydro-L-gulonate reductase (NADPH)
358 : EX_uri_e : uri_e :  : Uridine exchange
359 : 2MAHMP : 2mahmp_c|h2o_c : 4ampm_c|h_c|pi_c : 2-Methyl-4-amino-5-hydroxymethylpyrimidine diphosphatase
360 : 34dhpactex : 34dhpac_e : 34dhpac_p : Dihydroxyphenylacetaldehyde transport via diffusion (extracellular to periplasm)
361 : EX_fe2_e : fe2_e :  : Fe2+ exchange
362 : 3AMACHYD : 3amac_c|h2o_c|h_c : msa_c|nh4_c : 3-aminoacrylate hydrolase
363 : 3AMPtex : 3amp_e : 3amp_p : 3AMP transport via diffusion (extracellular to periplasm)
364 : 3CMPtex : 3cmp_e : 3cmp_p : 3CMP transport via diffusion (extracellular to periplasm)
365 : 3GMPtex : 3gmp_e : 3gmp_p : 3GMP transport via diffusion (extracellular to periplasm)
366 : EX_fe3_e : fe3_e :  : Fe3+ exchange
367 : 3HAD100 : 3hdecACP_c : h2o_c|tdec2eACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C10:0)
368 : EX_fe3dcit_e : fe3dcit_e :  : Fe(III)dicitrate exchange
369 : 3HAD120 : 3hddecACP_c : h2o_c|tddec2eACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C12:0)
370 : 5DOAN : dad_5_c|h2o_c : 5drib_c|ade_c : 5'-deoxyadenosine nuclosidase
371 : EX_fe3dhbzs_e : fe3dhbzs_e :  : Ferric 2,3-dihydroxybenzoylserine exchange
372 : 5MTRtex : 5mtr_e : 5mtr_p : 5-Methylthio-D-ribose transport via proton diffusion (extracellular to periplasm)
373 : 5MTRtpp : 5mtr_c|h_c : 5mtr_p|h_p : 5-Methylthio-D-ribose transport via proton symport (periplasm)
374 : 3HAD121 : 3hcddec5eACP_c : h2o_c|t3c5ddeceACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C12:1)
375 : 3HAD140 : 3hmrsACP_c : h2o_c|tmrs2eACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C14:0)
376 : A5PISO : ru5p__D_c : ara5p_c : Arabinose-5-phosphate isomerase
377 : EX_fe3hox_e : fe3hox_e :  : Fe(III)hydroxamate exchange
378 : AACPS1 : ACP_c|atp_c|ttdca_c : amp_c|myrsACP_c|ppi_c : Acyl-[acyl-carrier-protein] synthetase (n-C14:0)
379 : AACPS2 : ACP_c|atp_c|ttdcea_c : amp_c|ppi_c|tdeACP_c : Acyl-[acyl-carrier-protein] synthetase  (n-C14:1)
380 : 3HAD141 : 3hcmrs7eACP_c : h2o_c|t3c7mrseACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C14:1)
381 : EX_fe3hox_un_e : fe3hox_un_e :  : Fe(III)hydoxamate, unloaded exchange
382 : AACPS3 : ACP_c|atp_c|hdca_c : amp_c|palmACP_c|ppi_c : Acyl-[acyl-carrier-protein] synthetase  (n-C16:0)
383 : AACPS4 : ACP_c|atp_c|hdcea_c : amp_c|hdeACP_c|ppi_c : Acyl-[acyl-carrier-protein] synthetase  (n-C16:1)
384 : AACPS5 : ACP_c|atp_c|ocdcea_c : amp_c|octeACP_c|ppi_c : Acyl-[acyl-carrier-protein] synthetase  (n-C18:1)
385 : 3HAD160 : 3hpalmACP_c : h2o_c|tpalm2eACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C16:0)
386 : AACPS6 : ACP_c|atp_c|ocdca_c : amp_c|ocdcaACP_c|ppi_c : Acyl-[acyl-carrier-protein] synthetase  (n-C18:0)
387 : EX_fecrm_e : fecrm_e :  : Ferrichrome exchange
388 : AACPS7 : ACP_c|atp_c|ddca_c : amp_c|ddcaACP_c|ppi_c : Acyl-[acyl-carrier-protein] synthetase  (n-C12:0)
389 : 3HAD161 : 3hcpalm9eACP_c : h2o_c|t3c9palmeACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C16:1)
390 : AACPS8 : ACP_c|atp_c|dca_c : amp_c|dcaACP_c|ppi_c : Acyl-[acyl-carrier-protein] synthetase  (n-C10:0)
391 : EX_fecrm_un_e : fecrm_un_e :  : Ferrichrome minus Fe(III) exchange
392 : AACPS9 : ACP_c|atp_c|octa_c : amp_c|ocACP_c|ppi_c : Acyl-[acyl-carrier-protein] synthetase  (n-C8:0)
393 : 3HAD180 : 3hoctaACP_c : h2o_c|toctd2eACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C18:0)
394 : 3HAD181 : 3hcvac11eACP_c : h2o_c|t3c11vaceACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C18:1)
395 : AACTOOR : aact_c|h2o_c|o2_c : h2o2_c|mthgxl_c|nh4_c : Aminoacetone:oxygen oxidoreductase(deaminating)(flavin-containing)
396 : AADDGT : dtdp4aaddg_c|unagamu_c : dtdp_c|h_c|unagamuf_c : DTDP-N-4-acetamido-4,6-dideoxy-D-galactose transferase
397 : AAMYL : 14glucan_c : malthx_c : Alpha-amylase
398 : AAMYLpp : 14glucan_p : malthx_p : Alpha-amylase (periplasm)
399 : AB6PGH : arbt6p_c|h2o_c : g6p_c|hqn_c : Arbutin 6-phosphate glucohydrolase
400 : ABTA : 4abut_c|akg_c : glu__L_c|sucsal_c : 4-aminobutyrate transaminase
401 : ABUTD : 4abutn_c|h2o_c|nad_c : 4abut_c|h_c|nadh_c : Aminobutyraldehyde dehydrogenase
402 : 3HAD40 : 3haACP_c : but2eACP_c|h2o_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C4:0)
403 : 3HAD60 : 3hhexACP_c : h2o_c|thex2eACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C6:0)
404 : 3HAD80 : 3hoctACP_c : h2o_c|toct2eACP_c : 3-hydroxyacyl-[acyl-carrier-protein] dehydratase (n-C8:0)
405 : 3HCINNMH : 3hcinnm_c|h_c|nadh_c|o2_c : dhcinnm_c|h2o_c|nad_c : 3-hydroxycinnamate hydroxylase
406 : 3HPPPNH : 3hpppn_c|h_c|nadh_c|o2_c : dhpppn_c|h2o_c|nad_c : 3-(3-hydroxy-phenyl)propionate hydroxylase
407 : ABUTt2pp : 4abut_p|h_p : 4abut_c|h_c : 4-aminobutyrate transport in via proton symport (periplasm)
408 : EX_feenter_e : feenter_e :  : Fe-enterobactin exchange
409 : ABUTtex : 4abut_e : 4abut_p : 4-aminobutyrate transport via diffusion (extracellular to periplasm)
410 : 3HPPtex : 3hpp_e : 3hpp_p : 3-hydroxypropionate transport via diffusion (extracellular to periplasm)
411 : 3HPPtpp : 3hpp_c|h_c : 3hpp_p|h_p : 3-hydroxypropionate transport via proton symport (periplasm)
412 : ACACCT : acac_c|accoa_c : aacoa_c|ac_c : Acetyl-CoA:acetoacetyl-CoA transferase
413 : ACACT1r : accoa_c : aacoa_c|coa_c : Acetyl-CoA C-acetyltransferase
414 : 3KGK : 3dhguln_c|atp_c : 3dhgulnp_c|adp_c|h_c : 3-keto-L-gulonate kinase
415 : ACACT2r : accoa_c|btcoa_c : 3ohcoa_c|coa_c : Acetyl-CoA C-acyltransferase (butanoyl-CoA) (r)
416 : EX_feoxam_e : feoxam_e :  : Ferroxamine exchange
417 : ACACT3r : accoa_c|hxcoa_c : 3oocoa_c|coa_c : Acetyl-CoA C-acyltransferase (hexanoyl-CoA) (r)
418 : ACACT4r : accoa_c|occoa_c : 3odcoa_c|coa_c : Acetyl-CoA C-acyltransferase (octanoyl-CoA) (r)
419 : 3NTD2pp : 3ump_p|h2o_p : pi_p|uri_p : 3'-nucleotidase (UMP) (periplasm)
420 : 3NTD4pp : 3cmp_p|h2o_p : cytd_p|pi_p : 3'-nucleotidase (CMP) (periplasm)
421 : EX_feoxam_un_e : feoxam_un_e :  : Ferroxamine minus Fe(3) exchange
422 : ACACT5r : accoa_c|dcacoa_c : 3oddcoa_c|coa_c : Acetyl-CoA C-acyltransferase (decanoyl-CoA) (r)
423 : EX_for_e : for_e :  : Formate exchange
424 : ACACT6r : accoa_c|ddcacoa_c : 3otdcoa_c|coa_c : Acetyl-CoA C-acyltransferase (dodecanoyl-CoA) (r)
425 : 3NTD7pp : 3amp_p|h2o_p : adn_p|pi_p : 3'-nucleotidase (AMP) (periplasm)
426 : 3NTD9pp : 3gmp_p|h2o_p : gsn_p|pi_p : 3'-nucleotidase (GMP) (periplasm)
427 : EX_fru_e : fru_e :  : D-Fructose exchange
428 : 3OAR100 : 3odecACP_c|h_c|nadph_c : 3hdecACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C10:0)
429 : ACACT7r : accoa_c|tdcoa_c : 3ohdcoa_c|coa_c : Acetyl-CoA C-acyltransferase (tetradecanoyl-CoA) (r)
430 : EX_frulys_e : frulys_e :  : Fructoselysine exchange
431 : ACACT8r : 3ohodcoa_c|coa_c : accoa_c|pmtcoa_c : Acetyl-CoA acyltransferase (hexadecanoyl-CoA), (r)
432 : ACACt2pp : acac_p|h_p : acac_c|h_c : Acetoacetate transport via proton symport  (periplasm)
433 : ACACtex : acac_e : acac_p : Acetoacetate transport via diffusion (extracellular to periplasm)
434 : 3OAR120 : 3oddecACP_c|h_c|nadph_c : 3hddecACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C12:0)
435 : 3OAR121 : 3ocddec5eACP_c|h_c|nadph_c : 3hcddec5eACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C12:1)
436 : 3OAR140 : 3omrsACP_c|h_c|nadph_c : 3hmrsACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C14:0)
437 : ACALD : acald_c|coa_c|nad_c : accoa_c|h_c|nadh_c : Acetaldehyde dehydrogenase (acetylating)
438 : 3OAR141 : 3ocmrs7eACP_c|h_c|nadph_c : 3hcmrs7eACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C14:1)
439 : EX_fruur_e : fruur_e :  : D-Fructuronate exchange
440 : 3OAR160 : 3opalmACP_c|h_c|nadph_c : 3hpalmACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C16:0)
441 : ACALDtex : acald_e : acald_p : Acetaldehyde transport via diffusion (extracellular to periplasm)
442 : EX_fuc__L_e : fuc__L_e :  : L-Fucose exchange
443 : 3OAR161 : 3ocpalm9eACP_c|h_c|nadph_c : 3hcpalm9eACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C16:1)
444 : EX_fum_e : fum_e :  : Fumarate exchange
445 : ACALDtpp : acald_p : acald_c : Acetaldehyde reversible transport (periplasm)
446 : 3OAR180 : 3ooctdACP_c|h_c|nadph_c : 3hoctaACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C18:0)
447 : EX_fusa_e : fusa_e :  : Fusidic acid exchange
448 : ACANTHAT : accoa_c|anth_c : acanth_c|coa_c : Acetyl-CoA:anthranilate acetyltransferase
449 : 3OAR181 : 3ocvac11eACP_c|h_c|nadph_c : 3hcvac11eACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C18:1)
450 : ACBIPGT : adocbip_c|gtp_c|h_c : agdpcbi_c|ppi_c : Adenosyl cobinamide phosphate guanyltransferase
451 : EX_g1p_e : g1p_e :  : D-Glucose 1-phosphate exchange
452 : ACCOAC : accoa_c|atp_c|hco3_c : adp_c|h_c|malcoa_c|pi_c : Acetyl-CoA carboxylase
453 : 3OAR40 : actACP_c|h_c|nadph_c : 3haACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C4:0)
454 : EX_g3pc_e : g3pc_e :  : Sn-Glycero-3-phosphocholine exchange
455 : 3OAR60 : 3ohexACP_c|h_c|nadph_c : 3hhexACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C6:0)
456 : ACCOAL : atp_c|coa_c|ppa_c : adp_c|pi_c|ppcoa_c : Acetate-CoA ligase (ADP-forming)
457 : ACGAL1PPpp : acgal1p_p|h2o_p : acgal_p|pi_p : N-acetyl-D-galactosamine 1-phosphatase (periplasm)
458 : 3OAR80 : 3ooctACP_c|h_c|nadph_c : 3hoctACP_c|nadp_c : 3-oxoacyl-[acyl-carrier-protein] reductase (n-C8:0)
459 : EX_g3pe_e : g3pe_e :  : Sn-Glycero-3-phosphoethanolamine exchange
460 : ACGAL1Ptex : acgal1p_e : acgal1p_p : N-acetyl-D-galactosamine 1-phosphate transport via diffusion (extracellular to periplasm)
461 : ACGALtex : acgal_e : acgal_p : N-acetyl-D-galactosamine transport via diffusion (extracellular to periplasm)
462 : ACGAM1PPpp : acgam1p_p|h2o_p : acgam_p|pi_p : N-acetyl-D-glucosamine 1-phosphatase (periplasm)
463 : 3OAS100 : h_c|malACP_c|ocACP_c : 3odecACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C10:0)
464 : ACGAM1Ptex : acgam1p_e : acgam1p_p : N-acetyl-D-glucosamine 1-phosphate transport via diffusion (extracellular to periplasm)
465 : ACGAMK : acgam_c|atp_c : acgam6p_c|adp_c|h_c : N-acetylglucosamine kinase
466 : ACGAMT : uacgam_c|udcpp_c : ump_c|unaga_c : UDP-N-acetylglucosamine:undecaprenylphosphate N-acetylglucosamine -1-phosphate transferase
467 : 3OAS120 : dcaACP_c|h_c|malACP_c : 3oddecACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C12:0)
468 : 3OAS121 : cdec3eACP_c|h_c|malACP_c : 3ocddec5eACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C12:1)
469 : 3OAS140 : ddcaACP_c|h_c|malACP_c : 3omrsACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C14:0)
470 : ACGAptspp : acgam_p|pep_c : acgam6p_c|pyr_c : N-Acetyl-D-glucosamine transport via PEP:Pyr PTS  (periplasm)
471 : EX_g3pg_e : g3pg_e :  : Glycerophosphoglycerol exchange
472 : ACGAtex : acgam_e : acgam_p : N-Acetyl-D-glucosamine transport via diffusion (extracellular to periplasm)
473 : ACGK : acglu_c|atp_c : acg5p_c|adp_c : Acetylglutamate kinase
474 : ACGS : accoa_c|glu__L_c : acglu_c|coa_c|h_c : N-acetylglutamate synthase
475 : 3OAS141 : cddec5eACP_c|h_c|malACP_c : 3ocmrs7eACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C14:1)
476 : 3OAS160 : h_c|malACP_c|myrsACP_c : 3opalmACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C16:0)
477 : 3OAS161 : h_c|malACP_c|tdeACP_c : 3ocpalm9eACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C16:1)
478 : ACHBS : 2obut_c|h_c|pyr_c : 2ahbut_c|co2_c : 2-aceto-2-hydroxybutanoate synthase
479 : EX_g3pi_e : g3pi_e :  : Sn-Glycero-3-phospho-1-inositol exchange
480 : 3OAS180 : h_c|malACP_c|palmACP_c : 3ooctdACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C18:0)
481 : ACKr : ac_c|atp_c : actp_c|adp_c : Acetate kinase
482 : EX_g3ps_e : g3ps_e :  : Glycerophosphoserine exchange
483 : ACLS : h_c|pyr_c : alac__S_c|co2_c : Acetolactate synthase
484 : ACM6PH : acmum6p_c|h2o_c : acgam6p_c|lac__D_c : N-acetylmuramate 6-phosphate hydrolase
485 : ACMAMUT : uacmamu_c|unaga_c : h_c|udp_c|unagamu_c : UDP-N-acetyl-D-mannosaminuronic acid transferase
486 : 3OAS181 : h_c|hdeACP_c|malACP_c : 3ocvac11eACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C18:1)
487 : EX_g6p_e : g6p_e :  : D-Glucose 6-phosphate exchange
488 : 3OAS60 : butACP_c|h_c|malACP_c : 3ohexACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C6:0)
489 : ACMANAptspp : acmana_p|pep_c : acmanap_c|pyr_c : N-acetyl-D-mannosamine transport via PTS  (periplasm)
490 : EX_gal_e : gal_e :  : D-Galactose exchange
491 : ACMANAtex : acmana_e : acmana_p : N-acetyl-D-mannosamine transport via diffusion (extracellular to periplasm)
492 : ACMUMptspp : acmum_p|pep_c : acmum6p_c|pyr_c : N-acetylmuramate transport via PEP:Pyr PTS (periplasm)
493 : 3OAS80 : h_c|hexACP_c|malACP_c : 3ooctACP_c|ACP_c|co2_c : 3-oxoacyl-[acyl-carrier-protein] synthase (n-C8:0)
494 : 3OXCOAT : coa_c|oxadpcoa_c : accoa_c|succoa_c : 3-oxoadipyl-CoA thiolase
495 : ACMUMtex : acmum_e : acmum_p : N-acetylmuramate transport via diffusion (extracellular to periplasm)
496 : EX_gal_bD_e : gal_bD_e :  : Beta D-Galactose exchange
497 : ACNAMt2pp : acnam_p|h_p : acnam_c|h_c : N-acetylneuraminate proton symport (periplasm)
498 : 3PEPTabcpp : LalaDgluMdap_p|atp_c|h2o_c : LalaDgluMdap_c|adp_c|h_c|pi_c : Tripeptide (LalaDgluMdap) transport via ABC system (periplasm)
499 : 3PEPTtex : LalaDgluMdap_e : LalaDgluMdap_p : LalaDgluMdap (tripeptide) transport via diffusion (extracellular to periplasm)
500 : 3UMPtex : 3ump_e : 3ump_p : 3UMP transport via diffusion (extracellular to periplasm)
501 : EX_gal1p_e : gal1p_e :  : Alpha-D-Galactose 1-phosphate exchange
502 : 42A12BOOXpp : dopa_p|h2o_p|o2_p : 34dhpac_p|h2o2_p|nh4_p : 4-(2-Aminoethyl)-1,2-benzenediol:oxygen oxidoreductase(deaminating)(flavin-containing)
503 : ACNAMtex : acnam_e : acnam_p : N-acetylneuraminate transport via diffusion (extracellular to periplasm)
504 : ACNML : acnam_c : acmana_c|pyr_c : N-Acetylneuraminate lyase
505 : ACOAD1f : btcoa_c|fad_c : b2coa_c|fadh2_c : Acyl-CoA dehydrogenase (butanoyl-CoA)
506 : 4HOXPACDtex : 4hoxpacd_e : 4hoxpacd_p : 4-hydroxyphenylacetaldehyde transport via diffusion (extracellular to periplasm)
507 : 4HTHRS : h2o_c|phthr_c : 4hthr_c|pi_c : 4-Hydroxy-L-threonine synthase
508 : ACOAD2f : fad_c|hxcoa_c : fadh2_c|hx2coa_c : Acyl-CoA dehydrogenase (hexanoyl-CoA)
509 : EX_galct__D_e : galct__D_e :  : D-Galactarate exchange
510 : ACOAD3f : fad_c|occoa_c : fadh2_c|oc2coa_c : Acyl-CoA dehydrogenase (octanoyl-CoA)
511 : ACOAD4f : dcacoa_c|fad_c : dc2coa_c|fadh2_c : Acyl-CoA dehydrogenase (decanoyl-CoA)
512 : 4PCP : LalaDgluMdapDala_c|h2o_c : LalaDgluMdap_c|ala__D_c : Tetrapeptide L,D-carboxypeptidase
513 : 4PCPpp : LalaDgluMdapDala_p|h2o_p : LalaDgluMdap_p|ala__D_p : Tetrapeptide L,D-carboxypeptidase (periplasm)
514 : ACOAD5f : ddcacoa_c|fad_c : dd2coa_c|fadh2_c : Acyl-CoA dehydrogenase (dodecanoyl-CoA)
515 : 4PEPTabcpp : LalaDgluMdapDala_p|atp_c|h2o_c : LalaDgluMdapDala_c|adp_c|h_c|pi_c : Tetrapeptide (LalaDgluMdapDala) transport via ABC system (periplasm)
516 : EX_galctn__D_e : galctn__D_e :  : D-Galactonate exchange
517 : 4PEPTtex : LalaDgluMdapDala_e : LalaDgluMdapDala_p : LalaDgluMdapDala (pentapeptide) transport via diffusion (extracellular to periplasm)
518 : 5DGLCNR : 5dglcn_c|h_c|nadph_c : glcn_c|nadp_c : 5-dehydro-D-gluconate reductase
519 : ACOAD6f : fad_c|tdcoa_c : fadh2_c|td2coa_c : Acyl-CoA dehydrogenase (tetradecanoyl-CoA)
520 : ACOAD7f : fad_c|pmtcoa_c : fadh2_c|hdd2coa_c : Acyl-CoA dehydrogenase (hexadecanoyl-CoA)
521 : ACOAD8f : fad_c|stcoa_c : fadh2_c|od2coa_c : Acyl-CoA dehydrogenase (octadecanoyl-CoA)
522 : ACOATA : ACP_c|accoa_c : acACP_c|coa_c : Acetyl-CoA ACP transacylase
523 : 5DGLCNt2rpp : 5dglcn_p|h_p : 5dglcn_c|h_c : 5-Dehydro-D-gluconate transport via proton symport, reversible (periplasm)
524 : 5DGLCNtex : 5dglcn_e : 5dglcn_p : 5-Dehydro-D-gluconate transport via diffusion (extracellular to periplasm)
525 : ACODA : acorn_c|h2o_c : ac_c|orn_c : Acetylornithine deacetylase
526 : EX_galctn__L_e : galctn__L_e :  : L-Galactonate exchange
527 : ACOLIPAabctex : acolipa_p|atp_c|h2o_c : acolipa_e|adp_c|h_c|pi_c : Arabinose modified core oligosaccharide lipid A transport via ABC system (periplasm to extracellular)
528 : ACONIs : acon_T_c : acon_C_c : Aconitate isomerase (spontaneous)
529 : EX_galt_e : galt_e :  : Galactitol exchange
530 : ACONMT : acon_T_c|amet_c : aconm_c|ahcys_c : Trans-aconitate methyltransferase
531 : ACONTa : cit_c : acon_C_c|h2o_c : Aconitase (half-reaction A, Citrate hydro-lyase)
532 : ACONTb : acon_C_c|h2o_c : icit_c : Aconitase (half-reaction B, Isocitrate hydro-lyase)
533 : ACOTA : acorn_c|akg_c : acg5sa_c|glu__L_c : Acetylornithine transaminase
534 : ACPPAT120 : ddcaACP_c|h_c|pi_c : ACP_c|ddcap_c : Acyl-(acyl carrier protein):phosphate acyltransferase (C12:0)
535 : AGM4PCPpp : anhgm4p_p|h2o_p : ala__D_p|anhgm3p_p : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide L,D-carboxypeptidase (periplasmic)
536 : AGM4PH : anhgm4p_c|h2o_c : acgam_c|anhm4p_c : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide beta -1,4-N-acetylglucosaminidase
537 : AGM4Pt2pp : anhgm4p_p|h_p : anhgm4p_c|h_c : GlcNAc-anhMurNAc tetrapeptide transport in via proton symport (periplasm)
538 : AGMH : anhgm_c|h2o_c : acgam_c|anhm_c : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl beta -1,4-N-acetylglucosaminidase
539 : ACPPAT140 : h_c|myrsACP_c|pi_c : ACP_c|ttdcap_c : Acyl-(acyl carrier protein):phosphate acyltransferase (C14:0)
540 : EX_galur_e : galur_e :  : D-Galacturonate exchange
541 : ACPPAT141 : h_c|pi_c|tdeACP_c : ACP_c|ttdceap_c : Acyl-(acyl carrier protein):phosphate acyltransferase (C14:1)
542 : ACPPAT160 : h_c|palmACP_c|pi_c : ACP_c|hdcap_c : Acyl-(acyl carrier protein):phosphate acyltransferase (C16:0)
543 : AGMHE : adphep_DD_c : adphep_LD_c : ADP-D-glycero-D-manno-heptose epimerase
544 : AGMT : agm_c|h2o_c : ptrc_c|urea_c : Agmatinase
545 : ACPPAT161 : h_c|hdeACP_c|pi_c : ACP_c|hdceap_c : Acyl-(acyl carrier protein):phosphate acyltransferase (C16:1)
546 : AGMt2pp : anhgm_p|h_p : anhgm_c|h_c : GlcNAc-anhMurNAc transport in via proton symport (periplasm)
547 : EX_gam_e : gam_e :  : D-Glucosamine exchange
548 : AGMtex : agm_e : agm_p : Agmatine transport via diffusion (extracellular to periplasm)
549 : ACPPAT180 : h_c|ocdcaACP_c|pi_c : ACP_c|ocdcap_c : Acyl-(acyl carrier protein):phosphate acyltransferase (C18:0)
550 : ACPPAT181 : h_c|octeACP_c|pi_c : ACP_c|ocdceap_c : Acyl-(acyl carrier protein):phosphate acyltransferase (C18:1)
551 : ACPS1 : apoACP_c|coa_c : ACP_c|h_c|pap_c : Acyl-carrier protein synthase
552 : AGPAT120 : 1ddecg3p_c|ddcaACP_c : ACP_c|pa120_c : 1-tetradecanoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C12:0)
553 : AGPAT140 : 1tdecg3p_c|myrsACP_c : ACP_c|pa140_c : 1-tetradecanoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C14:0)
554 : EX_gam6p_e : gam6p_e :  : D-Glucosamine 6-phosphate exchange
555 : ACS : ac_c|atp_c|coa_c : accoa_c|amp_c|ppi_c : Acetyl-CoA synthetase
556 : ACSERtex : acser_e : acser_p : O-Acetyl-L-serine transport via diffusion (extracellular to periplasm)
557 : AGPAT141 : 1tdec7eg3p_c|tdeACP_c : ACP_c|pa141_c : 1-tetradec-7-enoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C14:1)
558 : EX_gbbtn_e : gbbtn_e :  : Gamma-butyrobetaine exchange
559 : ACSERtpp : acser_c : acser_p : O-Acetyl-L-serine export via facilitated transport
560 : AGPAT160 : 1hdecg3p_c|palmACP_c : ACP_c|pa160_c : 1-hexadecanoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C16:0)
561 : EX_gdp_e : gdp_e :  : GDP exchange
562 : AGPAT161 : 1hdec9eg3p_c|hdeACP_c : ACP_c|pa161_c : 1-hexadec-7-enoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C16:1)
563 : AGPAT180 : 1odecg3p_c|ocdcaACP_c : ACP_c|pa180_c : 1-octadecanoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C18:0)
564 : AGPAT181 : 1odec11eg3p_c|octeACP_c : ACP_c|pa181_c : 1-octadec-7-enoyl-sn-glycerol 3-phosphate O-acyltransferase (n-C18:1)
565 : AGPR : acg5sa_c|nadp_c|pi_c : acg5p_c|h_c|nadph_c : N-acetyl-g-glutamyl-phosphate reductase
566 : ACt2rpp : ac_p|h_p : ac_c|h_c : Acetate reversible transport via proton symport (periplasm)
567 : ACt4pp : ac_p|na1_p : ac_c|na1_c : Na+/Acetate symport (periplasm)
568 : ACtex : ac_e : ac_p : Acetate transport via diffusion (extracellular to periplasm)
569 : ADA : adn_c|h2o_c|h_c : ins_c|nh4_c : Adenosine deaminase
570 : ADCL : 4adcho_c : 4abz_c|h_c|pyr_c : 4-aminobenzoate synthase
571 : AGt3 : ag_c|h_e : ag_e|h_c : Silver transport out via proton antiport
572 : AHCYSNS : ahcys_c|h2o_c : ade_c|rhcys_c : S-adenosylhomocysteine nucleosidase
573 : ADCS : chor_c|gln__L_c : 4adcho_c|glu__L_c : 4-amino-4-deoxychorismate synthase
574 : AICART : 10fthf_c|aicar_c : fprica_c|thf_c : Phosphoribosylaminoimidazolecarboxamide formyltransferase
575 : AMALT3 : malt_c|maltpt_c : glc__D_c|malthx_c : Amylomaltase (maltopentaose)
576 : AIRC2 : air_c|atp_c|hco3_c : 5caiz_c|adp_c|h_c|pi_c : Phosphoribosylaminoimidazole carboxylase
577 : AIRC3 : 5aizc_c : 5caiz_c : Phosphoribosylaminoimidazole carboxylase (mutase rxn)
578 : AKGDH : akg_c|coa_c|nad_c : co2_c|nadh_c|succoa_c : 2-Oxogluterate dehydrogenase
579 : AKGt2rpp : akg_p|h_p : akg_c|h_c : 2-oxoglutarate reversible transport via symport (periplasm)
580 : AKGtex : akg_e : akg_p : Alpha-ketoglutarate transport via diffusion (extracellular to periplasm)
581 : ALAALAD : alaala_c|h2o_c : ala__D_c : D-alanine-D-alanine dipeptidase
582 : ALAALAabcpp : alaala_p|atp_c|h2o_c : adp_c|alaala_c|h_c|pi_c : D-alanyl-D-alanine (DalaDala) transport via ABC system (periplasm)
583 : ADD : ade_c|h2o_c|h_c : hxan_c|nh4_c : Adenine deaminase
584 : ADEt2rpp : ade_p|h_p : ade_c|h_c : Adenine transport via proton symport (reversible) (periplasm)
585 : ADEtex : ade_e : ade_p : Adenine transport via diffusion (extracellular to periplasm)
586 : ADK1 : amp_c|atp_c : adp_c : Adenylate kinase
587 : ADK3 : amp_c|gtp_c : adp_c|gdp_c : Adentylate kinase (GTP)
588 : ADK4 : amp_c|itp_c : adp_c|idp_c : Adentylate kinase (ITP)
589 : ADMDC : amet_c|h_c : ametam_c|co2_c : Adenosylmethionine decarboxylase
590 : ADNCYC : atp_c : camp_c|ppi_c : Adenylate cyclase
591 : ADNK1 : adn_c|atp_c : adp_c|amp_c|h_c : Adenosine kinase
592 : ALAALAr : ala__D_c|atp_c : adp_c|alaala_c|h_c|pi_c : D-alanine-D-alanine ligase (reversible)
593 : ALAALAtex : alaala_e : alaala_p : D-alanyl-D-alanine (DalaDala) transport via diffusion (extracellular to periplasm)
594 : ALAGLUE : LalaDglu_c : LalaLglu_c : L-alanyl-gamma-glutamate epimerase
595 : ALAR : ala__L_c : ala__D_c : Alanine racemase
596 : ADNUC : adn_c|h2o_c : ade_c|rib__D_c : Adenosine hydrolase
597 : ADNt2pp_copy1 : adn_p|h_p : adn_c|h_c : Adenosine transport in via proton symport (periplasm)
598 : ADNt2pp_copy2 : adn_p|h_p : adn_c|h_c : Adenosine transport in via proton symport (periplasm)
599 : ADNtex : adn_e : adn_p : Adenosine transport via diffusion (extracellular to periplasm)
600 : ADOCBIK : adocbi_c|atp_c : adocbip_c|adp_c|h_c : Adenosyl cobinamide kinase
601 : ADOCBLS : agdpcbi_c|rdmbzi_c : adocbl_c|gmp_c|h_c : Adenosylcobalamin 5'-phosphate synthase
602 : ALATA_D2 : ala__D_c|pydx5p_c : pyam5p_c|pyr_c : D-alanine transaminase
603 : ALATA_L : akg_c|ala__L_c : glu__L_c|pyr_c : L-alanine transaminase
604 : ALATA_L2 : ala__L_c|pydx5p_c : pyam5p_c|pyr_c : Alanine transaminase
605 : ALATRS : ala__L_c|atp_c|trnaala_c : alatrna_c|amp_c|ppi_c : Alanyl-tRNA synthetase
606 : ALAabcpp : ala__L_p|atp_c|h2o_c : adp_c|ala__L_c|h_c|pi_c : L-alanine transport via ABC system (periplasm)
607 : ALAt2pp_copy1 : ala__L_p|h_p : ala__L_c|h_c : L-alanine transport in via proton symport (periplasm)
608 : ADOCBLabcpp : adocbl_p|atp_c|h2o_c : adocbl_c|adp_c|h_c|pi_c : Adenosylcobalamin transport via ABC system (periplasm)
609 : ADOCBLtonex : adocbl_e|h_p : adocbl_p|h_c : Adenosylcobalimin transport via ton system (extermal)
610 : ALAt2pp_copy2 : ala__L_p|h_p : ala__L_c|h_c : L-alanine transport in via proton symport (periplasm)
611 : AMALT4 : malt_c|malthx_c : glc__D_c|malthp_c : Amylomaltase (maltohexaose)
612 : ALAt4pp : ala__L_p|na1_p : ala__L_c|na1_c : L-alanine transport in via sodium symport (periplasm)
613 : ALAtex : ala__L_e : ala__L_p : L-alanine transport via diffusion (extracellular to periplasm)
614 : ALCD19 : glyald_c|h_c|nadh_c : glyc_c|nad_c : Alcohol dehydrogenase (glycerol)
615 : ALCD2x : etoh_c|nad_c : acald_c|h_c|nadh_c : Alcohol dehydrogenase (ethanol)
616 : ADPRDP : adprib_c|h2o_c : amp_c|h_c|r5p_c : ADPribose diphosphatase
617 : ADPT : ade_c|prpp_c : amp_c|ppi_c : Adenine phosphoribosyltransferase
618 : ADSK : aps_c|atp_c : adp_c|h_c|paps_c : Adenylyl-sulfate kinase
619 : ADSL1r : dcamp_c : amp_c|fum_c : Adenylsuccinate lyase
620 : ADSL2r : 25aics_c : aicar_c|fum_c : Adenylosuccinate lyase
621 : ADSS : asp__L_c|gtp_c|imp_c : dcamp_c|gdp_c|h_c|pi_c : Adenylosuccinate synthase
622 : AGDC : acgam6p_c|h2o_c : ac_c|gam6p_c : N-acetylglucosamine-6-phosphate deacetylase
623 : ALDD19xr : h2o_c|nad_c|pacald_c : h_c|nadh_c|pac_c : Aldehyde dehydrogenase (phenylacetaldehyde, NAD)
624 : ALDD2x : acald_c|h2o_c|nad_c : ac_c|h_c|nadh_c : Aldehyde dehydrogenase (acetaldehyde, NAD)
625 : AMANAPEr : acmanap_c : acgam6p_c : N-acetylmannosamine 6-phosphate epimerase
626 : ALDD2y : acald_c|h2o_c|nadp_c : ac_c|h_c|nadph_c : Aldehyde dehydrogenase (acetaldehyde, NADP)
627 : ALDD3y : h2o_c|nadp_c|ppal_c : h_c|nadph_c|ppa_c : Aldehyde dehydrogenase (propanal, NADP)
628 : ALDD4 : btal_c|h2o_c|nad_c : but_c|h_c|nadh_c : Aldehyde dehydrogenase (butanal, NAD)
629 : AGM3PA : anhgm3p_c|h2o_c : LalaDgluMdap_c|anhgm_c : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tripeptide amidase
630 : AGM3PApp : anhgm3p_p|h2o_p : LalaDgluMdap_p|anhgm_p : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tripeptide amidase (periplasm)
631 : AGM3PH : anhgm3p_c|h2o_c : acgam_c|anhm3p_c : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tripeptide beta -1,4-N-acetylglucosaminidase
632 : AGM3Pt2pp : anhgm3p_p|h_p : anhgm3p_c|h_c : GlcNAc-anhMurNAc tripeptide transport in via proton symport (periplasm)
633 : AGM4PA : anhgm4p_c|h2o_c : LalaDgluMdapDala_c|anhgm_c : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide amidase
634 : ALLK : all__D_c|atp_c : adp_c|all6p_c|h_c : Allose kinase
635 : ALLPI : all6p_c : allul6p_c : Allose 6-phosphate isomerase
636 : ALLTAMH : alltt_c|h2o_c|h_c : co2_c|nh4_c|urdglyc_c : Allantoate amidohydrolase
637 : ALLTN : alltn_c|h2o_c : alltt_c|h_c : Allantoinase
638 : ALLTNt2rpp : alltn_p|h_p : alltn_c|h_c : Allantoin transport in via proton symport (periplasm)
639 : AGM4PApp : anhgm4p_p|h2o_p : LalaDgluMdapDala_p|anhgm_p : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide amidase (periplasm)
640 : AGM4PCP : anhgm4p_c|h2o_c : ala__D_c|anhgm3p_c : N-Acetyl-D-glucosamine(anhydrous)N-Acetylmuramyl-tetrapeptide L,D-carboxypeptidase
641 : ALLTNtex : alltn_e : alltn_p : Allantoin transport via diffusion (extracellular to periplasm)
642 : AMANK : acmana_c|atp_c : acmanap_c|adp_c|h_c : N-acetyl-D-mannosamine kinase
643 : ALLULPE : allul6p_c : f6p_c : Allulose 6-phosphate epimerase
644 : AMAOTr : 8aonn_c|amet_c : amob_c|dann_c : Adenosylmethionine-8-amino-7-oxononanoate transaminase
645 : ALLabcpp : all__D_p|atp_c|h2o_c : adp_c|all__D_c|h_c|pi_c : D-allose transport via ABC system (periplasm)
646 : ALLtex : all__D_e : all__D_p : Allose transport via diffusion (extracellular to periplasm)
647 : AMMQLT8 : 2dmmql8_c|amet_c : ahcys_c|h_c|mql8_c : S-adenosylmethione:2-demthylmenaquinole methyltransferase (menaquinone 8)
648 : ALPATE160pp : alpp_p|pe160_p : 2agpe160_p|lpp_p : Apolipoprotein N-acyltransferase (phosphatidylethanolamine, periplasm)
649 : ASCBptspp : ascb__L_p|pep_c : ascb6p_c|pyr_c : L-ascorbate transport via PEP:Pyr PTS (periplasm)
650 : ASCBtex : ascb__L_e : ascb__L_p : L-ascorbate transport via diffusion (extracellular to periplasm)
651 : ALPATG160pp : alpp_p|pg160_p : 2agpg160_p|lpp_p : Apolipoprotein N-acyltransferase (phosphatidylglycerol, periplasm)
652 : AMPMS2 : air_c|h2o_c|nad_c : 4ampm_c|for_c|h_c|nadh_c : 4-amino-2-methyl-5-phosphomethylpyrimidine synthetase
653 : ALR2 : h_c|mthgxl_c|nadph_c : acetol_c|nadp_c : Aldose reductase (methylglyoxal)
654 : ALR4x : acetol_c|h_c|nadh_c : 12ppd__R_c|nad_c : Aldose reductase (acetol)
655 : ASNN : asn__L_c|h2o_c : asp__L_c|nh4_c : L-asparaginase
656 : ASNNpp : asn__L_p|h2o_p : asp__L_p|nh4_p : L-asparaginase
657 : AMPN : amp_c|h2o_c : ade_c|r5p_c : AMP nucleosidase
658 : ASNS1 : asp__L_c|atp_c|gln__L_c|h2o_c : amp_c|asn__L_c|glu__L_c|h_c|ppi_c : Asparagine synthase (glutamine-hydrolysing)
659 : ALTRH : altrn_c : 2ddglcn_c|h2o_c : Altronate hydrolase
660 : AM3PA : anhm3p_c|h2o_c : LalaDgluMdap_c|anhm_c : Anhydrous-N-Acetylmuramyl-tripeptide amidase
661 : ASNS2 : asp__L_c|atp_c|nh4_c : amp_c|asn__L_c|h_c|ppi_c : Asparagine synthetase
662 : AMPTASECG : cgly_c|h2o_c : cys__L_c|gly_c : Alanyl aminopeptidase (cys-gly)
663 : AM4PA : anhm4p_c|h2o_c : LalaDgluMdapDala_c|anhm_c : Anhydrous-N-Acetylmuramyl-tetrapeptide amidase
664 : ASNTRS : asn__L_c|atp_c|trnaasn_c : amp_c|asntrna_c|ppi_c : Asparaginyl-tRNA synthetase
665 : AM4PCP : anhm4p_c|h2o_c : ala__D_c|anhm3p_c : Anhydrous-N-Acetylmuramyl-tetrapeptide L,D-carboxypeptidase
666 : AMALT1 : malt_c|malttr_c : glc__D_c|maltttr_c : Amylomaltase (maltotriose)
667 : ASNabcpp : asn__L_p|atp_c|h2o_c : adp_c|asn__L_c|h_c|pi_c : L-asparagine transport via ABC system (periplasm)
668 : ASNt2rpp : asn__L_p|h_p : asn__L_c|h_c : L-asparagine reversible transport via proton symport (periplasm)
669 : ASNtex : asn__L_e : asn__L_p : L-asparagine transport via diffusion (extracellular to periplasm)
670 : AMALT2 : malt_c|maltttr_c : glc__D_c|maltpt_c : Amylomaltase (maltotetraose)
671 : ASO3t8pp : aso3_c|atp_c|h2o_c : adp_c|aso3_p|h_c|pi_c : Arsenite efflux via ATP hydrolysis (periplasm)
672 : AMPTASEPG : h2o_c|progly_c : gly_c|pro__L_c : Aminopeptidase (pro-gly)
673 : ASO3tex : aso3_e : aso3_p : Arsenite transport via diffusion (extracellular to periplasm)
674 : ASP1DC : asp__L_c|h_c : ala_B_c|co2_c : Aspartate 1-decarboxylase
675 : AMPtex : amp_e : amp_p : AMP transport via diffusion (extracellular to periplasm)
676 : ASPCT : asp__L_c|cbp_c : cbasp_c|h_c|pi_c : Aspartate carbamoyltransferase
677 : ANHGMtex : anhgm_e : anhgm_p : GlcNAc-anhMurNAc transport via diffusion (extracellular to periplasm)
678 : ASPK : asp__L_c|atp_c : 4pasp_c|adp_c : Aspartate kinase
679 : ASPO3 : asp__L_c|q8_c : h_c|iasp_c|q8h2_c : L-aspartate oxidase
680 : ANHMK : anhm_c|atp_c|h2o_c : acmum6p_c|adp_c|h_c : 1,6-anhydrous-N-Acetylmuramate kinase
681 : ASPO4 : asp__L_c|mqn8_c : h_c|iasp_c|mql8_c : L-aspartate oxidase
682 : ASPO5 : asp__L_c|fum_c : h_c|iasp_c|succ_c : L-aspartate oxidase
683 : ANPRT : anth_c|prpp_c : ppi_c|pran_c : Anthranilate phosphoribosyltransferase
684 : ASPO6 : asp__L_c|o2_c : h2o2_c|h_c|iasp_c : L-aspartate oxidase
685 : ANS : chor_c|gln__L_c : anth_c|glu__L_c|h_c|pyr_c : Anthranilate synthase
686 : AOBUTDs : 2aobut_c|h_c : aact_c|co2_c : L-2-amino-3-oxobutanoate decarboxylation (spontaneous)
687 : AOXSr2 : ala__L_c|pimACP_c : 8aonn_c|ACP_c|co2_c : 8-amino-7-oxononanoate synthase
688 : ASPT : asp__L_c : fum_c|nh4_c : L-aspartase
689 : CAT : h2o2_c : h2o_c|o2_c : Catalase
690 : ASPTA : akg_c|asp__L_c : glu__L_c|oaa_c : Aspartate transaminase
691 : AP4AH : ap4a_c|h2o_c : adp_c|h_c : Ap4A hydrolase
692 : ASPTRS : asp__L_c|atp_c|trnaasp_c : amp_c|asptrna_c|ppi_c : Aspartyl-tRNA synthetase
693 : CAt6pp : ca2_c|na1_p : ca2_p|na1_c : Calcium / sodium antiporter (1:1)
694 : CBIAT : atp_c|cbi_c|h_c : adocbi_c|pppi_c : Cobinamide adenyltransferase
695 : AP4AS : atp_c|h_c : ap4a_c|ppi_c : Ap4A synthetase
696 : CBItonex : cbi_e|h_p : cbi_p|h_c : Cobinamide transport via ton system (extermal)
697 : AP5AH : ap5a_c|h2o_c : adp_c|atp_c|h_c : Ap5A hydrolase
698 : CBIuabcpp : atp_c|cbi_p|h2o_c : adp_c|cbi_c|h_c|pi_c : Cobinamide transport via ABC system (uptake, periplasm)
699 : ASPabcpp : asp__L_p|atp_c|h2o_c : adp_c|asp__L_c|h_c|pi_c : L-aspartate transport via ABC system (periplasm)
700 : ASPt2_2pp : asp__L_p|h_p : asp__L_c|h_c : Aspartate transport via proton symport (2 H) (periplasm)
701 : ASPt2_3pp : asp__L_p|h_p : asp__L_c|h_c : L-asparate transport via proton symport (3 H) (periplasm)
702 : ASPt2pp_copy1 : asp__L_p|h_p : asp__L_c|h_c : L-aspartate transport in via proton symport (periplasm)
703 : CBL1abcpp : atp_c|cbl1_p|h2o_c : adp_c|cbl1_c|h_c|pi_c : Cob(1)alamin transport via ABC system (periplasm)
704 : CBL1tonex : cbl1_e|h_p : cbl1_p|h_c : Cob(1)alamin transport via ton system (extermal)
705 : APCS : 15dap_c|ametam_c : 5mta_c|h_c|na15dap_c : Aminopropylcadaverine synthase
706 : CBLAT : atp_c|cbl1_c|h_c : adocbl_c|pppi_c : Cob(I)alamin adenosyltransferase
707 : CBMD : cbm_c|h_c : co2_c|nh4_c : Carbamate deaminase
708 : CBMKr : atp_c|co2_c|nh4_c : adp_c|cbp_c|h_c : Carbamate kinase
709 : CBPS : atp_c|gln__L_c|h2o_c|hco3_c : adp_c|cbp_c|glu__L_c|h_c|pi_c : Carbamoyl-phosphate synthase (glutamine-hydrolysing)
710 : ASPt2pp_copy2 : asp__L_p|h_p : asp__L_c|h_c : L-aspartate transport in via proton symport (periplasm)
711 : ASPtex : asp__L_e : asp__L_p : L-aspartate transport via diffusion (extracellular to periplasm)
712 : ASR : aso4_c|gthrd_c : aso3_c|gthox_c|h2o_c : Arsenate reductase
713 : AST : arg__L_c|succoa_c : coa_c|h_c|sucarg_c : Arginine succinyltransferase
714 : ATHRDHr : athr__L_c|nadp_c : 2aobut_c|h_c|nadph_c : L-allo-threonine dehydrogenase
715 : ATPHs : atp_c|h2o_c|h_c : itp_c|nh4_c : ATP amine hydrolysis (spontaneous)
716 : ATPM : atp_c|h2o_c : adp_c|h_c|pi_c : ATP maintenance requirement
717 : CCGS : atp_c|cdg_c|nh4_c : adp_c|h2o_c|h_c|pi_c|preq0_c : 7-cyano-7-carbaguanine synthase
718 : CD2abcpp : atp_c|cd2_c|h2o_c : adp_c|cd2_p|h_c|pi_c : Cadmium (Cd+2) ABC transporter (periplasm)
719 : CD2t3pp : cd2_c|h_p : cd2_p|h_c : Cadmium (Cd+2) transport out via proton antiport (periplasm)
720 : CD2tex : cd2_e : cd2_p : Cadmium (Cd+2) transport via diffusion (extracellular to periplasm)
721 : ATPPRT : atp_c|prpp_c : ppi_c|prbatp_c : ATP phosphoribosyltransferase
722 : APG3PAT120 : ddcap_c|glyc3p_c : 1ddecg3p_c|h_c|pi_c : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C12:0)
723 : ATPS4rpp : adp_c|h_p|pi_c : atp_c|h2o_c|h_c : ATP synthase (four protons for one ATP) (periplasm)
724 : BALAt2pp : ala_B_p|h_p : ala_B_c|h_c : Beta-alanine transport in via proton symport (periplasm)
725 : BALAtex : ala_B_e : ala_B_p : Beta-alanine transport via diffusion (extracellular to periplasm)
726 : BETALDHx : betald_c|h2o_c|nad_c : glyb_c|h_c|nadh_c : Betaine-aldehyde dehydrogenase
727 : CD2tpp : cd2_p : cd2_c : Cadmium (+2) transport in via permease (no H+)
728 : CDAPPA120 : cdpdddecg_c|h2o_c : cmp_c|h_c|pa120_c : CDP-Diacylglycerol pyrophostatase (n-C12:0)
729 : CDAPPA140 : cdpdtdecg_c|h2o_c : cmp_c|h_c|pa140_c : CDP-Diacylglycerol pyrophostatase (n-C14:0)
730 : CDAPPA141 : cdpdtdec7eg_c|h2o_c : cmp_c|h_c|pa141_c : CDP-Diacylglycerol pyrophostatase (n-C14:1)
731 : CDAPPA160 : cdpdhdecg_c|h2o_c : cmp_c|h_c|pa160_c : CDP-Diacylglycerol pyrophostatase (n-C16:0)
732 : CDAPPA161 : cdpdhdec9eg_c|h2o_c : cmp_c|h_c|pa161_c : CDP-Diacylglycerol pyrophostatase (n-C16:1)
733 : CDAPPA180 : cdpdodecg_c|h2o_c : cmp_c|h_c|pa180_c : CDP-Diacylglycerol pyrophostatase (n-C18:0)
734 : CDAPPA181 : cdpdodec11eg_c|h2o_c : cmp_c|h_c|pa181_c : CDP-Diacylglycerol pyrophostatase (n-C18:1)
735 : CDGR : h_c|nadph_c|preq0_c : nadp_c|preq1_c : 7-cyano-7-deazaguanine reductase
736 : BETALDHy : betald_c|h2o_c|nadp_c : glyb_c|h_c|nadph_c : Betaine-aldehyde dehydrogenase
737 : BMOCOS : moco_c|mptamp_c : amp_c|bmoco_c|cu2_c : Bis-molybdenum cofactor synthase
738 : BMOGDS1 : bmoco_c|gtp_c|h_c : bmoco1gdp_c|ppi_c : Bis-molybdopterin guanine dinucleotide synthase (single GDP)
739 : BMOGDS2 : bmoco1gdp_c|gtp_c|h_c : bmocogdp_c|ppi_c : Bis-molybdopterin guanine dinucleotide synthase
740 : BPNT : h2o_c|pap_c : amp_c|pi_c : 3',5'-bisphosphate nucleotidase
741 : BSORx : btnso_c|h_c|nadh_c : btn_c|h2o_c|nad_c : Biotin sulfoxide reductase
742 : BSORy : btnso_c|h_c|nadph_c : btn_c|h2o_c|nadp_c : Biotin sulfoxide reductase
743 : CDGS : cph4_c|h_c : cdg_c|nh4_c : 7-deaza-7-carboxyguanine synthase
744 : CDPMEK : 4c2me_c|atp_c : 2p4c2me_c|adp_c|h_c : 4-(cytidine 5'-diphospho)-2-C-methyl-D-erythritol kinase
745 : BTNt2ipp : btn_p|h_p : btn_c|h_c : Biotin transport via proton symport (periplasm)
746 : APG3PAT140 : glyc3p_c|ttdcap_c : 1tdecg3p_c|h_c|pi_c : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C14:0)
747 : BTNtex : btn_e : btn_p : Biotin transport via diffusion (extracellular to periplasm)
748 : BTS5 : 2fe2s_c|amet_c|dtbt_c : 2fe1s_c|btn_c|dad_5_c|h_c|met__L_c : Biotin synthase
749 : BUTCT : accoa_c|but_c : ac_c|btcoa_c : Acetyl-CoA:butyrate-CoA transferase
750 : CFAS160E : amet_c|pe161_c : ahcys_c|cpe160_c|h_c : Cyclopropane fatty acid synthase (Phosphatidylethanolamine, n-C16:0)
751 : CFAS160G : amet_c|pg161_c : ahcys_c|cpg160_c|h_c : Cyclopropane fatty acid synthase (Phosphatidylglycerol, n-C16:0)
752 : CFAS180E : amet_c|pe181_c : ahcys_c|cpe180_c|h_c : Cyclopropane fatty acid synthase (Phosphatidylethanolamine, n-C18:0)
753 : BUTSO3abcpp : atp_c|butso3_p|h2o_c : adp_c|butso3_c|h_c|pi_c : Butanesulfonate transport via ABC system (periplasm)
754 : BUTSO3tex : butso3_e : butso3_p : Butanesulfonate transport via diffusion (extracellular to periplasm)
755 : CFAS180G : amet_c|pg181_c : ahcys_c|cpg180_c|h_c : Cyclopropane fatty acid synthase (Phosphatidylglycerol, n-C18:0)
756 : APG3PAT141 : glyc3p_c|ttdceap_c : 1tdec7eg3p_c|h_c|pi_c : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C14:1)
757 : CGLYabcpp : atp_c|cgly_p|h2o_c : adp_c|cgly_c|h_c|pi_c : L-Cysteinylglycine (Cys-Gly) transport via ABC system (periplasm)
758 : CGLYtex : cgly_e : cgly_p : L-Cysteinylglycine transport via diffusion (extracellular to periplasm)
759 : CHLabcpp : atp_c|chol_p|h2o_c : adp_c|chol_c|h_c|pi_c : Choline transport via ABC system (periplasm)
760 : CHLt2pp : chol_p|h_p : chol_c|h_c : Choline transport via proton symport (periplasm)
761 : CHLtex : chol_e : chol_p : Choline transport via diffusion (extracellular to periplasm)
762 : BUTt2rpp : but_p|h_p : but_c|h_c : Butyrate transport via proton symport, reversible (periplasm)
763 : BUTtex : but_e : but_p : Butyrate transport via diffusion (extracellular to periplasm)
764 : BWCOGDS1 : bwco_c|gtp_c|h_c : bwco1gdp_c|ppi_c : Tungsten bispterin guanine dinucleotide synthase (single GDP)
765 : BWCOGDS2 : bwco1gdp_c|gtp_c|h_c : bwcogdp_c|ppi_c : Tungsten bispterin guanine dinucleotide synthase
766 : BWCOS : mptamp_c|wco_c : amp_c|bwco_c|cu2_c : Tungsten bispterin cofactor synthase
767 : CA2t3pp : ca2_c|h_p : ca2_p|h_c : Calcium (Ca+2) transport out via proton antiport (periplasm)
768 : CA2tex : ca2_e : ca2_p : Calcium (Ca+2) transport via diffusion (extracellular to periplasm)
769 : CADVtpp : 15dap_c|h_p|lys__L_p : 15dap_p|h_c|lys__L_c : Lysine/Cadaverine antiporter (periplasm)
770 : CHOLD : chol_c|nad_c : betald_c|h_c|nadh_c : Choline dehydrogenase
771 : CHORM : chor_c : pphn_c : Chorismate mutase
772 : CHORS : 3psme_c : chor_c|pi_c : Chorismate synthase
773 : CHRPL : chor_c : 4hbz_c|pyr_c : Chorismate pyruvate lyase
774 : CHTBSptspp : chtbs_p|pep_c : chtbs6p_c|pyr_c : Chitobiose transport via PEP:Pyr PTS (periplasm)
775 : CHTBStex : chtbs_e : chtbs_p : Chitobiose transport via diffusion (extracellular to periplasm)
776 : CINNDO : cinnm_c|h_c|nadh_c|o2_c : cenchddd_c|nad_c : Cinnamate dioxygenase
777 : CITL : cit_c : ac_c|oaa_c : Citrate lyase
778 : CLt3_2pp : cl_p|h_c : cl_c|h_p : Chloride transport out via proton antiport (2:1) (periplasm)
779 : CITt3pp : cit_c|h_p : cit_p|h_c : Citrate transport out via proton antiport (periplasm)
780 : APG3PAT160 : glyc3p_c|hdcap_c : 1hdecg3p_c|h_c|pi_c : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C16:0)
781 : CITt7pp : cit_p|succ_c : cit_c|succ_p : Citrate transport via succinate antiport (periplasm)
782 : CITtex : cit_e : cit_p : Citrate transport via diffusion (extracellular to periplasm)
783 : CLtex : cl_e : cl_p : Chloride (Cl-1) transport via diffusion (extracellular to periplasm)
784 : CMPN : cmp_c|h2o_c : csn_c|r5p_c : CMP nucleosidase
785 : CMPtex : cmp_e : cmp_p : CMP transport via diffusion (extracellular to periplasm)
786 : CLIPAabctex : atp_c|h2o_c|lipa_cold_p : adp_c|h_c|lipa_cold_e|pi_c : Cold lipid A transport via ABC system (periplasm to extracellular)
787 : APG3PAT161 : glyc3p_c|hdceap_c : 1hdec9eg3p_c|h_c|pi_c : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C16:1)
788 : CLPNH120pp : clpn120_p|h2o_p : h_p|pa120_p|pg120_p : Cardiolipin hydrolase (periplasm, n-C12:0)
789 : CLPNH140pp : clpn140_p|h2o_p : h_p|pa140_p|pg140_p : Cardiolipin hydrolase (periplasm, n-C14:0)
790 : CLPNH141pp : clpn141_p|h2o_p : h_p|pa141_p|pg141_p : Cardiolipin hydrolase (periplasm, n-C14:1)
791 : CMtex : cm_e : cm_p : Chloramphenicol transport via diffusion (extracellular to periplasm)
792 : CMtpp : cm_p|h_p : cm_e|h_c : Chloramphenicol transport via TolC system
793 : CO2tex : co2_e : co2_p : CO2 transport via diffusion (extracellular to periplasm)
794 : CLPNH160pp : clpn160_p|h2o_p : h_p|pa160_p|pg160_p : Cardiolipin hydrolase (periplasm, n-C16:0)
795 : CO2tpp : co2_p : co2_c : CO2 transporter via diffusion (periplasm)
796 : COBALT2abcpp : atp_c|cobalt2_c|h2o_c : adp_c|cobalt2_p|h_c|pi_c : Cobalt (Co+2) ABC transporter (periplasm)
797 : COBALT2t3pp : cobalt2_c|h_p : cobalt2_p|h_c : Cobalt (Co+2) transport out via proton antiport (periplasm)
798 : COBALT2tex : cobalt2_e : cobalt2_p : Cobalt (Co+2) transport via diffusion (extracellular to periplasm)
799 : CLPNH161pp : clpn161_p|h2o_p : h_p|pa161_p|pg161_p : Cardiolipin hydrolase (periplasm, n-C16:1)
800 : CLPNH180pp : clpn180_p|h2o_p : h_p|pa180_p|pg180_p : Cardiolipin hydrolase (periplasm, n-C18:0)
801 : CLPNH181pp : clpn181_p|h2o_p : h_p|pa181_p|pg181_p : Cardiolipin hydrolase (periplasm, n-C18:1)
802 : CLPNS120pp : pg120_p : clpn120_p|glyc_p : Cardiolipin synthase (periplasmic, n-C12:0)
803 : CLPNS140pp : pg140_p : clpn140_p|glyc_p : Cardiolipin synthase (periplasmic, n-C14:0)
804 : COBALT2tpp : cobalt2_p : cobalt2_c : Cobalt transport in via permease (no H+)
805 : APG3PAT180 : glyc3p_c|ocdcap_c : 1odecg3p_c|h_c|pi_c : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C18:0)
806 : COLIPAKpp : colipa_p|udcpdp_p : colipap_p|udcpp_p : Lipid A core kinase (periplasm)
807 : CLPNS141pp : pg141_p : clpn141_p|glyc_p : Cardiolipin synthase (periplasmic, n-C14:1)
808 : CLPNS160pp : pg160_p : clpn160_p|glyc_p : Cardiolipin synthase (periplasmic, n-C16:0)
809 : APG3PAT181 : glyc3p_c|ocdceap_c : 1odec11eg3p_c|h_c|pi_c : Acyl-phosphate:glycerol-3-phosphate acyltransferase (C18:1)
810 : CLPNS161pp : pg161_p : clpn161_p|glyc_p : Cardiolipin synthase (periplasmic, n-C16:1)
811 : COLIPAPabctex : atp_c|colipap_p|h2o_c : adp_c|colipap_e|h_c|pi_c : Core oligosaccharide lipid A diphosphate transport via ABC system (periplasm to extracellular)
812 : COLIPAabcpp : atp_c|colipa_c|h2o_c : adp_c|colipa_p|h_c|pi_c : Core oligosaccharide lipid A transport via ABC system (periplasm)
813 : APH120 : ddcap_c|h2o_c : ddca_c|h_c|pi_c : Acylphosphatase (C12:0)
814 : COLIPAabctex : atp_c|colipa_p|h2o_c : adp_c|colipa_e|h_c|pi_c : Core oligosaccharide lipid A transport via ABC system (periplasm to extracellular)
815 : CLPNS180pp : pg180_p : clpn180_p|glyc_p : Cardiolipin synthase (periplasmic, n-C18:0)
816 : APH140 : h2o_c|ttdcap_c : h_c|pi_c|ttdca_c : Acylphosphatase (C14:0)
817 : CLPNS181pp : pg181_p : clpn181_p|glyc_p : Cardiolipin synthase (periplasmic, n-C18:1)
818 : CPGNR1 : cpgn_c|fadh2_c : cpgn_un_c|fad_c|fe2_c|h_c : Coprogen(Fe(III)) reductase
819 : APH141 : h2o_c|ttdceap_c : h_c|pi_c|ttdcea_c : Acylphosphatase (C14:1)
820 : APH160 : h2o_c|hdcap_c : h_c|hdca_c|pi_c : Acylphosphatase (C16:0)
821 : CPGNR2 : cpgn_c|fmnh2_c : cpgn_un_c|fe2_c|fmn_c|h_c : Coprogen(Fe(III)) reductase
822 : CPGNR3 : cpgn_c|rbflvrd_c : cpgn_un_c|fe2_c|h_c|ribflv_c : Coprogen(Fe(III)) reductase
823 : APH161 : h2o_c|hdceap_c : h_c|hdcea_c|pi_c : Acylphosphatase (C16:1)
824 : CYANSTpp : cyan_p|tsul_p : h_p|so3_p|tcynt_p : Cyanide sulfurtransferase (periplasmic)
825 : CPGNUtex : cpgn_un_p|h_p : cpgn_un_e|h_c : Coprogen unloaded secretion (extracellular)
826 : APH180 : h2o_c|ocdcap_c : h_c|ocdca_c|pi_c : Acylphosphatase (C18:0)
827 : APH181 : h2o_c|ocdceap_c : h_c|ocdcea_c|pi_c : Acylphosphatase (C18:1)
828 : CPGNUtpp : cpgn_un_c|h_p : cpgn_un_p|h_c : Coprogen unloaded secretion
829 : APPLDHr : aact_c|h_c|nadh_c : appl_c|nad_c : Aminopropanol dehydrogenase reversible
830 : CPGNabcpp : atp_c|cpgn_p|h2o_c : adp_c|cpgn_c|h_c|pi_c : Coprogen transport via ABC system (periplasm)
831 : CPGNexs : cpgn_un_e|fe3_e : cpgn_e : Coprogen Fe-loading reaction (spontaneaous)
832 : CPGNtonex : cpgn_e|h_p : cpgn_p|h_c : Coprogen transport via ton system (extracellular)
833 : CPH4S : ahdt_c|h2o_c : acald_c|cph4_c|h_c|pppi_c : 6-carboxy-5,6,7,8-tetrahydropterin synthase
834 : CPMPS : gtp_c|h2o_c : cpmp_c|ppi_c : Cyclic pyranopterin monophosphate synthase
835 : CYANtex : cyan_e : cyan_p : Cyanide transport via diffusion (extracellular to periplasm)
836 : CYNTAH : cynt_c|h_c|hco3_c : co2_c|nh4_c : Cyanate aminohydrolase
837 : CYNTt2pp : cynt_p|h_p : cynt_c|h_c : Cyanate transport via proton symport (periplasm)
838 : CYNTtex : cynt_e : cynt_p : Cyanate transport via diffusion (extracellular to periplasm)
839 : CYSDDS : cys__D_c|h2o_c : h2s_c|nh4_c|pyr_c : D-cysteine desulfhydrase
840 : CYSDS : cys__L_c|h2o_c : h2s_c|nh4_c|pyr_c : Cysteine Desulfhydrase
841 : CYSDabcpp : atp_c|cys__D_p|h2o_c : adp_c|cys__D_c|h_c|pi_c : D-cysteine uptake via ABC system (periplasm)
842 : CYSDtex : cys__D_e : cys__D_p : D-cysteine transport via diffusion (extracellular to periplasm)
843 : CYSS : acser_c|h2s_c : ac_c|cys__L_c|h_c : Cysteine synthase
844 : CYSSADS : 3sala_c|h_c : ala__L_c|so2_c : L-cysteine sulfinic acid desulfurase
845 : CPPPGO : cpppg3_c|h_c|o2_c : co2_c|h2o_c|pppg9_c : Coproporphyrinogen oxidase (O2 required)
846 : CPPPGO2 : amet_c|cpppg3_c : co2_c|dad_5_c|met__L_c|pppg9_c : Oxygen Independent coproporphyrinogen-III oxidase
847 : CRNBTCT : bbtcoa_c|crn_c : crncoa_c|gbbtn_c : Gamma-butyrobetainyl-CoA: carnitine CoA transferase
848 : CRNCAL2 : atp_c|coa_c|crn_c : adp_c|crncoa_c|pi_c : Carnitine-CoA Ligase
849 : CRNCAR : crncoa_c : crnDcoa_c : Carnitine-CoA racemase
850 : CRNCBCT : crn_c|ctbtcoa_c : crncoa_c|ctbt_c : Crotonobetainyl-CoA: carnitine CoA transferase
851 : CYSTL : cyst__L_c|h2o_c : hcys__L_c|nh4_c|pyr_c : Cystathionine b-lyase
852 : APRAUR : 5apru_c|h_c|nadph_c : 5aprbu_c|nadp_c : 5-amino-6-(5-phosphoribosylamino)uracil reductase
853 : CYSTRS : atp_c|cys__L_c|trnacys_c : amp_c|cystrna_c|ppi_c : Cysteinyl-tRNA synthetase
854 : CYSabc2pp : atp_c|cys__L_c|h2o_c : adp_c|cys__L_p|h_c|pi_c : L-cysteine export via ABC system (cytoplasm to periplasm)
855 : CRNCDH : crncoa_c : ctbtcoa_c|h2o_c : Carnityl-CoA dehydratse
856 : CRNDCAL2 : atp_c|coa_c|crn__D_c : adp_c|crnDcoa_c|pi_c : D-Carnitine-CoA Ligase
857 : ARAI : arab__L_c : rbl__L_c : L-arabinose isomerase
858 : CRNDabcpp : atp_c|crn__D_p|h2o_c : adp_c|crn__D_c|h_c|pi_c : D-carnitine transport via ABC system (periplasm)
859 : CYSabcpp : atp_c|cys__L_p|h2o_c : adp_c|cys__L_c|h_c|pi_c : L-cysteine uptake via ABC system (periplasm)
860 : CYStex : cys__L_e : cys__L_p : L-cysteine transport via diffusion (extracellular to periplasm)
861 : ARBTNR1 : arbtn_fe3_c|fadh2_c : arbtn_c|fad_c|fe2_c|h_c : Aerobactin reductase
862 : CYStpp : cys__L_c : cys__L_p : L-cysteine export via facilitated transport
863 : CYTBD2pp : h_c|mql8_c|o2_c : h2o_c|h_p|mqn8_c : Cytochrome oxidase bd (menaquinol-8: 2 protons) (periplasm)
864 : CYTBDpp : h_c|o2_c|q8h2_c : h2o_c|h_p|q8_c : Cytochrome oxidase bd (ubiquinol-8: 2 protons) (periplasm)
865 : CYTBO3_4pp : h_c|o2_c|q8h2_c : h2o_c|h_p|q8_c : Cytochrome oxidase bo3 (ubiquinol-8: 4 protons) (periplasm)
866 : CYTD : cytd_c|h2o_c|h_c : nh4_c|uri_c : Cytidine deaminase
867 : CRNDt2rpp : crn__D_p|h_p : crn__D_c|h_c : D-carnitine outward transport (H+ antiport)
868 : CRNDtex : crn__D_e : crn__D_p : D-carnitine transport via diffusion (extracellular to periplasm)
869 : CRNabcpp : atp_c|crn_p|h2o_c : adp_c|crn_c|h_c|pi_c : L-carnitine transport via ABC system (periplasm)
870 : CRNt2rpp : crn_p|h_p : crn_c|h_c : L-carnitine outward transport (H+ antiport)
871 : CRNt7pp : crn_p|gbbtn_c : crn_c|gbbtn_p : Carnitine/butyrobetaine antiporter (periplasm)
872 : CYTDH : cytd_c|h2o_c : csn_c|rib__D_c : Cytidine hydrolase
873 : CRNt8pp : crn__D_c|crn_p : crn__D_p|crn_c : L-carnitine/D-carnitine antiporter (periplasm)
874 : CYTDK2 : cytd_c|gtp_c : cmp_c|gdp_c|h_c : Cytidine kinase (GTP)
875 : ARBTNR2 : arbtn_fe3_c|fmnh2_c : arbtn_c|fe2_c|fmn_c|h_c : Aerobactin reductase
876 : CYTDt2pp_copy1 : cytd_p|h_p : cytd_c|h_c : Cytidine transport in via proton symport (periplasm)
877 : CRNtex : crn_e : crn_p : L-carnitine transport via diffusion (extracellular to periplasm)
878 : CS : accoa_c|h2o_c|oaa_c : cit_c|coa_c|h_c : Citrate synthase
879 : CSND : csn_c|h2o_c|h_c : nh4_c|ura_c : Cytosine deaminase
880 : CYTDt2pp_copy2 : cytd_p|h_p : cytd_c|h_c : Cytidine transport in via proton symport (periplasm)
881 : CYTDtex : cytd_e : cytd_p : Cytidine transport via diffusion (extracellular to periplasm)
882 : CSNt2pp : csn_p|h_p : csn_c|h_c : Cytosine transport in via proton symport (periplasm)
883 : ARBTNR3 : arbtn_fe3_c|rbflvrd_c : arbtn_c|fe2_c|h_c|ribflv_c : Aerobactin reductase
884 : CSNtex : csn_e : csn_p : Cytosine transport via diffusion (extracellular to periplasm)
885 : CTBTCAL2 : atp_c|coa_c|ctbt_c : adp_c|ctbtcoa_c|pi_c : Crotonobetaine-CoA Ligase
886 : CTBTabcpp : atp_c|ctbt_p|h2o_c : adp_c|ctbt_c|h_c|pi_c : Crotonobetaine transport via ABC system (periplasm)
887 : CYTK1 : atp_c|cmp_c : adp_c|cdp_c : Cytidylate kinase (CMP)
888 : CYTK2 : atp_c|dcmp_c : adp_c|dcdp_c : Cytidylate kinase (dCMP)
889 : D_LACt2pp : h_p|lac__D_p : h_c|lac__D_c : D-lactate transport via proton symport (periplasm)
890 : D_LACtex : lac__D_e : lac__D_p : D-lactate transport via diffusion (extracellular to periplasm)
891 : CTBTt2rpp : ctbt_p|h_p : ctbt_c|h_c : Cronobetaine outward transport (H+ antiport)
892 : CTECOAI6 : tdecoa_c : td2coa_c : 3-cis-2-trans-enoyl-CoA isomerase
893 : ARBTNabcpp : arbtn_fe3_p|atp_c|h2o_c : adp_c|arbtn_fe3_c|h_c|pi_c : Aerobactin transport via ABC system (periplasm)
894 : CTECOAI7 : hdcoa_c : hdd2coa_c : 3-cis-2-trans-enoyl-CoA isomerase
895 : CTECOAI8 : odecoa_c : od2coa_c : 3-cis-2-trans-enoyl-CoA isomerase
896 : DAAD : ala__D_c|fad_c|h2o_c : fadh2_c|nh4_c|pyr_c : D-Amino acid dehydrogenase
897 : DADA : dad_2_c|h2o_c|h_c : din_c|nh4_c : Deoxyadenosine deaminase
898 : DADK : atp_c|damp_c : adp_c|dadp_c : Deoxyadenylate kinase
899 : DADNt2pp : dad_2_p|h_p : dad_2_c|h_c : Deoxyadenosine transport in via proton symport (periplasm)
900 : DADNtex : dad_2_e : dad_2_p : Deoxyadenosine transport via diffusion (extracellular to periplasm)
901 : DAGK120 : 12dgr120_c|atp_c : adp_c|h_c|pa120_c : Diacylglycerol kinase (n-C12:0)
902 : CTPS2 : atp_c|gln__L_c|h2o_c|utp_c : adp_c|ctp_c|glu__L_c|h_c|pi_c : CTP synthase (glutamine)
903 : CU1Opp : cu_p|h_p|o2_p : cu2_p|h2o_p : Cuprous Oxidase (Cu+1)
904 : CU1abcpp : atp_c|cu_c|h2o_c : adp_c|cu_p|h_c|pi_c : Copper (Cu +1) ABC transporter (periplasm)
905 : CU2abcpp : atp_c|cu2_c|h2o_c : adp_c|cu2_p|h_c|pi_c : Copper (Cu+2) ABC transporter (periplasm)
906 : CU2tex : cu2_e : cu2_p : Copper (Cu+2) transport via diffusion (extracellular to periplasm)
907 : DAGK140 : 12dgr140_c|atp_c : adp_c|h_c|pa140_c : Diacylglycerol kinase (n-C14:0)
908 : ARBTNexs : arbtn_e|fe3_e : arbtn_fe3_e : Aerobactin Fe-loading reaction (spontaneous)
909 : DAGK141 : 12dgr141_c|atp_c : adp_c|h_c|pa141_c : Diacylglycerol kinase (n-C14:1)
910 : DAGK160 : 12dgr160_c|atp_c : adp_c|h_c|pa160_c : Diacylglycerol kinase (n-C16:0)
911 : CU2tpp : cu2_p : cu2_c : Copper transport in via permease (no H+)
912 : CUt3 : cu_c|h_e : cu_e|h_c : Copper transport out via proton antiport
913 : CUtex : cu_e : cu_p : Copper (Cu+1) transport via diffusion (extracellular to periplasm)
914 : DAGK161 : 12dgr161_c|atp_c : adp_c|h_c|pa161_c : Diacylglycerol kinase (n-C16:1)
915 : ARBTNtex : arbtn_p|h_p : arbtn_e|h_c : Aerobactin secretion (to extracellular)
916 : DAGK180 : 12dgr180_c|atp_c : adp_c|h_c|pa180_c : Diacylglycerol kinase (n-C18:0)
917 : DAGK181 : 12dgr181_c|atp_c : adp_c|h_c|pa181_c : Diacylglycerol kinase (n-C18:1)
918 : CYANST : cyan_c|tsul_c : h_c|so3_c|tcynt_c : Cyanide sulfurtransferase
919 : DALAt2pp : ala__D_p|h_p : ala__D_c|h_c : D-alanine transport in via proton symport (periplasm)
920 : ARBTNtonex : arbtn_fe3_e|h_p : arbtn_fe3_p|h_c : Aerobactin transport via ton system (extracellular)
921 : DALAtex : ala__D_e : ala__D_p : D-Alanine transport via diffusion (extracellular to periplasm)
922 : DAMPtex : damp_e : damp_p : DAMP transport via diffusion (extracellular to periplasm)
923 : DCYTt2pp : dcyt_p|h_p : dcyt_c|h_c : Deoxycytidine transport in via proton symport (periplasm)
924 : ARBTNtpp : arbtn_c|h_p : arbtn_p|h_c : Aerobactin secretion (to periplasm)
925 : DCYTtex : dcyt_e : dcyt_p : Deoxycytidine transport via diffusion (extracellular to periplasm)
926 : DDCAtexi : ddca_e : ddca_p : Fatty acid (dodecanoate) transport via facilitated irreversible diffusion (extracellular to periplasm)
927 : DAPAL : 23dappa_c|h2o_c : nh4_c|pyr_c : 2,3-diaminopropionate amonnia lyase
928 : DAPDC : 26dap__M_c|h_c : co2_c|lys__L_c : Diaminopimelate decarboxylase
929 : DAPE : 26dap_LL_c : 26dap__M_c : Diaminopimelate epimerase
930 : DAPabcpp : 26dap__M_p|atp_c|h2o_c : 26dap__M_c|adp_c|h_c|pi_c : M-diaminopimelic acid ABC transport (periplasm)
931 : DDGALK : 2dh3dgal_c|atp_c : 2dh3dgal6p_c|adp_c|h_c : 2-dehydro-3-deoxygalactonokinase
932 : DDGLCNt2rpp : 2ddglcn_p|h_p : 2ddglcn_c|h_c : 2-dehydro-3-deoxy-D-gluconate transport via proton symport, reversible (periplasm)
933 : DDGLCNtex : 2ddglcn_e : 2ddglcn_p : 2-dehydro-3-deoxy-D-gluconate transport via diffusion (extracellular to periplasm)
934 : DDGLK : 2ddglcn_c|atp_c : 2ddg6p_c|adp_c|h_c : 2-dehydro-3-deoxygluconokinase
935 : DDPA : e4p_c|h2o_c|pep_c : 2dda7p_c|pi_c : 3-deoxy-D-arabino-heptulosonate 7-phosphate synthetase
936 : DAPtex : 15dap_e : 15dap_p : 1,5-Diaminopentane transport via diffusion (extracellular to periplasm)
937 : DASYN120 : ctp_c|h_c|pa120_c : cdpdddecg_c|ppi_c : CDP-diacylglycerol synthetase (n-C12:0)
938 : DASYN140 : ctp_c|h_c|pa140_c : cdpdtdecg_c|ppi_c : CDP-diacylglycerol synthetase (n-C14:0)
939 : DASYN141 : ctp_c|h_c|pa141_c : cdpdtdec7eg_c|ppi_c : CDP-diacylglycerol synthetase (n-C14:1)
940 : DASYN160 : ctp_c|h_c|pa160_c : cdpdhdecg_c|ppi_c : CDP-diacylglycerol synthetase (n-C16:0)
941 : DDPGALA : 2dh3dgal6p_c : g3p_c|pyr_c : 2-dehydro-3-deoxy-6-phosphogalactonate aldolase
942 : DGK1 : atp_c|dgmp_c : adp_c|dgdp_c : Deoxyguanylate kinase (dGMP:ATP)
943 : DGMPtex : dgmp_e : dgmp_p : DGMP transport via diffusion (extracellular to periplasm)
944 : DASYN161 : ctp_c|h_c|pa161_c : cdpdhdec9eg_c|ppi_c : CDP-diacylglycerol synthetase (n-C16:1)
945 : ARBTptspp : arbt_p|pep_c : arbt6p_c|pyr_c : Arbutin transport via PEP:Pyr PTS (periplasm)
946 : DASYN180 : ctp_c|h_c|pa180_c : cdpdodecg_c|ppi_c : CDP-diacylglycerol synthetase (n-C18:0)
947 : DASYN181 : ctp_c|h_c|pa181_c : cdpdodec11eg_c|ppi_c : CDP-diacylglycerol synthetase (n-C18:1)
948 : DGSNt2pp : dgsn_p|h_p : dgsn_c|h_c : Deoxyguanosine transport in via proton symport (periplasm)
949 : DGSNtex : dgsn_e : dgsn_p : Deoxyguanosine transport via diffusion (extracellular to periplasm)
950 : DHACOAH : 23dhacoa_c|h2o_c : 3hadpcoa_c : 2,3-dehydroadipyl-CoA hydratase
951 : DATPHs : datp_c|h2o_c|h_c : ditp_c|nh4_c : DATP amine hydrolysis (spontaneous)
952 : DB4PS : ru5p__D_c : db4p_c|for_c|h_c : 3,4-Dihydroxy-2-butanone-4-phosphate synthase
953 : DHAD1 : 23dhmb_c : 3mob_c|h2o_c : Dihydroxy-acid dehydratase (2,3-dihydroxy-3-methylbutanoate)
954 : ARBTtex : arbt_e : arbt_p : Arbutin transport via diffusion (extracellular to periplasm)
955 : DHAD2 : 23dhmp_c : 3mop_c|h2o_c : Dihydroxy-acid dehydratase (2,3-dihydroxy-3-methylpentanoate)
956 : DHAPT : dha_c|pep_c : dhap_c|pyr_c : Dihydroxyacetone phosphotransferase
957 : DBTS : atp_c|co2_c|dann_c : adp_c|dtbt_c|h_c|pi_c : Dethiobiotin synthase
958 : DC6PH : chtbs6p_c|h2o_c : acgam6p_c|acgam_c : Diacetylchitobiose-6-phosphate hydrolase
959 : DCAtex : dca_e : dca_p : Decanoate transport via diffusion (extracellular to periplasm)
960 : DHAtex : dha_e : dha_p : Dihydroxyacetone transport via diffusion (extracellular to periplasm)
961 : ARBabcpp : arab__L_p|atp_c|h2o_c : adp_c|arab__L_c|h_c|pi_c : L-arabinose transport via ABC system (periplasm)
962 : DHAtpp : dha_p : dha_c : Dihydroxyacetone transport via facilitated diffusion (periplasm)
963 : DHBD : 23ddhb_c|nad_c : 23dhb_c|h_c|nadh_c : 2,3-dihydro-2,3-dihydroxybenzoate dehydrogenase
964 : DHBS : 23dhb_c|atp_c|h_c : 23dhba_c|ppi_c : 2,3-dihydroxybenzoate adenylate synthase
965 : DHBSH : 23dhbzs_c|h2o_c : 23dhb_c|ser__L_c : 2,3-dihydroxybenzoylserine hydrolase
966 : DHCIND : cenchddd_c|nad_c : dhcinnm_c|h_c|nadh_c : 2,3-dihydroxycinnamate dehydrogenase
967 : DCMPtex : dcmp_e : dcmp_p : DCMP transport via diffusion (extracellular to periplasm)
968 : DCTPD : dctp_c|h2o_c|h_c : dutp_c|nh4_c : DCTP deaminase
969 : DCYTD : dcyt_c|h2o_c|h_c : duri_c|nh4_c : Deoxycytidine deaminase
970 : DHCINDO : dhcinnm_c|o2_c : h_c|hkntd_c : 2,3-dihydroxycinnamate 1,2-dioxygenase
971 : ARBt2rpp : arab__L_p|h_p : arab__L_c|h_c : L-arabinose transport via proton symport (periplasm)
972 : DHDPRy : 23dhdp_c|h_c|nadph_c : nadp_c|thdp_c : Dihydrodipicolinate reductase (NADPH)
973 : DHDPS : aspsa_c|pyr_c : 23dhdp_c|h2o_c|h_c : Dihydrodipicolinate synthase
974 : ARBt3ipp : arab__L_c|h_p : arab__L_p|h_c : L-arabinose transport via proton antiport (periplasm)
975 : DHFR : dhf_c|h_c|nadph_c : nadp_c|thf_c : Dihydrofolate reductase
976 : DHFS : atp_c|dhpt_c|glu__L_c : adp_c|dhf_c|h_c|pi_c : Dihydrofolate synthase
977 : FFSD : h2o_c|suc6p_c : fru_c|g6p_c : Beta-fructofuranosidase
978 : ARBtex : arab__L_e : arab__L_p : L-arabinose transport via diffusion (extracellular to periplasm)
979 : DNMPPA : dhpmp_c|h2o_c : dhnpt_c|pi_c : Dihydroneopterin monophosphate dephosphorylase
980 : DHMPTR : dhmpt_c|h_c|nadph_c : nadp_c|thmnp_c : Dihydromonapterin reductase
981 : DHNAOT4 : dhna_c|h_c|octdp_c : 2dmmql8_c|co2_c|ppi_c : 1,4-dihydroxy-2-naphthoate octaprenyltransferase
982 : DHNCOAS : h_c|sbzcoa_c : 14dhncoa_c|h2o_c : 1,4-dihydroxy-2-napthoyl-CoA synthase
983 : DNTPPA : ahdt_c|h2o_c : dhpmp_c|h_c|ppi_c : Dihydroneopterin triphosphate pyrophosphatase
984 : ARGAGMt7pp : agm_c|arg__L_p : agm_p|arg__L_c : Arginine/agmatine antiport (periplasm)
985 : DOGULNR : 23doguln_c|h_c|nadh_c : 3dhguln_c|nad_c : 2,3 dioxo-L-gulonate reductase
986 : DHNCOAT : 14dhncoa_c|h2o_c : coa_c|dhna_c|h_c : 1,4-dihydroxy-2-napthoyl-CoA thioesterase
987 : DHNPA2r : dhnpt_c : 6hmhpt_c|gcald_c : Dihydroneopterin aldolase reversible
988 : DOPAtex : dopa_e : dopa_p : Dopamine transport via diffusion (extracellular to periplasm)
989 : ARGDC : arg__L_c|h_c : agm_c|co2_c : Arginine decarboxylase
990 : DHNPTE : dhnpt_c : dhmpt_c : Dihydroneopterin epimerase
991 : DOXRBCNtex : doxrbcn_e : doxrbcn_p : Doxorubicin transport via diffusion (extracellular to periplasm)
992 : ARGDCpp : arg__L_p|h_p : agm_p|co2_p : Arginine decarboxylase
993 : DOXRBCNtpp : doxrbcn_p|h_p : doxrbcn_e|h_c : Doxorubicin transport via TolC system
994 : DHORD2 : dhor__S_c|q8_c : orot_c|q8h2_c : Dihydoorotic acid dehydrogenase (quinone8)
995 : ARGORNt7pp : arg__L_p|orn_c : arg__L_c|orn_p : Arginine/ornithine antiporter (periplasm)
996 : DHORD5 : dhor__S_c|mqn8_c : mql8_c|orot_c : Dihydroorotic acid (menaquinone-8)
997 : DHORDfum : dhor__S_c|fum_c : orot_c|succ_c : Fumarate dependent DHORD
998 : DHORTS : dhor__S_c|h2o_c : cbasp_c|h_c : Dihydroorotase
999 : DHPPD : cechddd_c|nad_c : dhpppn_c|h_c|nadh_c : 2,3-dihydroxyphenylpropionate dehydrogenase
1000 : DPCOAK : atp_c|dpcoa_c : adp_c|coa_c|h_c : Dephospho-CoA kinase
1001 : DPR : 2dhp_c|h_c|nadph_c : nadp_c|pant__R_c : 2-dehydropantoate 2-reductase
1002 : DRPA : 2dr5p_c : acald_c|g3p_c : Deoxyribose-phosphate aldolase
1003 : DSBAO1 : dsbard_p|q8_c : dsbaox_p|q8h2_c : DsbA protein reoxidation reaction (aerobic)
1004 : DHPPDA2 : 25drapp_c|h2o_c|h_c : 5apru_c|nh4_c : Diaminohydroxyphosphoribosylaminopryrimidine deaminase (25drapp)
1005 : ARGSL : argsuc_c : arg__L_c|fum_c : Argininosuccinate lyase
1006 : DHPS2 : 4abz_c|6hmhptpp_c : dhpt_c|ppi_c : Dihydropteroate synthase
1007 : DHPTDCs2 : dhptd_c : mdhdhf_c : 4,5-dihydroxy-2,3-pentanedione cyclization (spontaneous)
1008 : DSBAO2 : dsbard_p|mqn8_c : dsbaox_p|mql8_c : DsbA protein reoxidation reaction (anaerobic)
1009 : DSBCGT : dsbcox_p|gthrd_p : dsbcrd_p|gthox_p : DsbC:glutathione thiotransferase
1010 : DSBDR : dsbdox_c|trdrd_c : dsbdrd_c|trdox_c : DsbD reductase
1011 : DHPTDNR : dhptdn_c|h_c|nadph_c : nadp_c|thptdn_c : Dihydropteridine reductase
1012 : DHPTDNRN : dhptdn_c|h_c|nadh_c : nad_c|thptdn_c : Dihydropteridine reductase (NADH)
1013 : ARGSS : asp__L_c|atp_c|citr__L_c : amp_c|argsuc_c|h_c|ppi_c : Argininosuccinate synthase
1014 : DHPTPE : ahdt_c : dhmptp_c : Dihydroneopterin triphosphate 2'-epimerase
1015 : DHQS : 2dda7p_c : 3dhq_c|pi_c : 3-dehydroquinate synthase
1016 : DSBGGT : dsbgox_p|gthrd_p : dsbgrd_p|gthox_p : DsbG:glutathione thiotransferase
1017 : DSERDHr : nadp_c|ser__D_c : 2amsa_c|h_c|nadph_c : D-serine dehydrogenase
1018 : DSERt2pp : h_p|ser__D_p : h_c|ser__D_c : D-serine transport in via proton symport (periplasm)
1019 : DSERtex : ser__D_e : ser__D_p : D-serine transport via diffusion (extracellular to periplasm)
1020 : DHQTi : 3dhq_c : 3dhsk_c|h2o_c : 3-dehydroquinate dehydratase, irreversible
1021 : ARGTRS : arg__L_c|atp_c|trnaarg_c : amp_c|argtrna_c|ppi_c : Arginyl-tRNA synthetase
1022 : DIMPtex : dimp_e : dimp_p : DIMP transport via diffusion (extracellular to periplasm)
1023 : DINSt2pp : din_p|h_p : din_c|h_c : Deoxyinosine transport in via proton symport (periplasm)
1024 : DTARTD : tartr__D_c : h2o_c|oaa_c : D(-)-tartrate dehydratase
1025 : ARGabcpp : arg__L_p|atp_c|h2o_c : adp_c|arg__L_c|h_c|pi_c : L-arginine transport via ABC system (periplasm)
1026 : DTMPK : atp_c|dtmp_c : adp_c|dtdp_c : DTMP kinase
1027 : DINStex : din_e : din_p : Deoxyinosine transport via diffusion (extracellular to periplasm)
1028 : DKGLCNR1 : 25dkglcn_c|h_c|nadph_c : 2dhguln_c|nadp_c : 2,5-diketo-D-gluconate reductase
1029 : DTMPtex : dtmp_e : dtmp_p : DTMP transport via diffusion (extracellular to periplasm)
1030 : ARGt3pp : arg__L_c|h_p : arg__L_p|h_c : L-arginine transport out via proton antiport (cytoplasm to periplasm)
1031 : DUMPtex : dump_e : dump_p : DUMP transport via diffusion (extracellular to periplasm)
1032 : DURADx : 56dura_c|nad_c : h_c|nadh_c|ura_c : Dihydrouracil dehydrogenase (NAD)
1033 : DURIK1 : atp_c|duri_c : adp_c|dump_c|h_c : Deoxyuridine kinase (ATP:Deoxyuridine)
1034 : DURIPP : duri_c|pi_c : 2dr1p_c|ura_c : Deoxyuridine phosphorylase
1035 : DURIt2pp : duri_p|h_p : duri_c|h_c : Deoxyuridine transport in via proton symport (periplasm)
1036 : DURItex : duri_e : duri_p : Deoxyuridine transport via diffusion (extracellular to periplasm)
1037 : DKGLCNR2x : 25dkglcn_c|h_c|nadh_c : 5dglcn_c|nad_c : 2,5-diketo-D-gluconate reductase (NADH)
1038 : DUTPDP : dutp_c|h2o_c : dump_c|h_c|ppi_c : DUTP diphosphatase
1039 : ARGtex : arg__L_e : arg__L_p : L-arginine transport via diffusion (extracellular to periplasm)
1040 : DXPRIi : dxyl5p_c|h_c|nadph_c : 2me4p_c|nadp_c : 1-deoxy-D-xylulose reductoisomerase
1041 : DXPS : g3p_c|h_c|pyr_c : co2_c|dxyl5p_c : 1-deoxy-D-xylulose 5-phosphate synthase
1042 : DKGLCNR2y : 25dkglcn_c|h_c|nadph_c : 5dglcn_c|nadp_c : 2,5-diketo-D-gluconate reductase (NADPH)
1043 : DMATT : dmpp_c|ipdp_c : grdp_c|ppi_c : Dimethylallyltranstransferase
1044 : DMPPS : h2mb4p_c|h_c|nadh_c : dmpp_c|h2o_c|nad_c : 1-hydroxy-2-methyl-2-(E)-butenyl 4-diphosphate reductase (dmpp)
1045 : DMQMT : 2omhmbl_c|amet_c : ahcys_c|h_c|q8h2_c : 3-Dimethylubiquinonol 3-methyltransferase
1046 : DXYLK : atp_c|dxyl_c : adp_c|dxyl5p_c|h_c : 1-Deoxy-D-xylulose kinase
1047 : E4PD : e4p_c|h2o_c|nad_c : 4per_c|h_c|nadh_c : Erythrose 4-phosphate dehydrogenase
1048 : DMSOR1 : dmso_c|mql8_c : dms_c|h2o_c|mqn8_c : Dimethyl sulfoxide reductase (Menaquinol 8)
1049 : ASAD : aspsa_c|nadp_c|pi_c : 4pasp_c|h_c|nadph_c : Aspartate-semialdehyde dehydrogenase
1050 : DMSOR1pp : dmso_p|mql8_c : dms_p|h2o_p|mqn8_c : Dimethyl sulfoxide reductase (Menaquinol 8) (periplasm)
1051 : DMSOR2 : 2dmmql8_c|dmso_c : 2dmmq8_c|dms_c|h2o_c : Dimethyl sulfoxide reductase (Demethylmenaquinol 8)
1052 : EAR100x : h_c|nadh_c|tdec2eACP_c : dcaACP_c|nad_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C10:0)
1053 : EAR100y : h_c|nadph_c|tdec2eACP_c : dcaACP_c|nadp_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C10:0)
1054 : EAR120x : h_c|nadh_c|tddec2eACP_c : ddcaACP_c|nad_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C12:0)
1055 : DMSOR2pp : 2dmmql8_c|dmso_p : 2dmmq8_c|dms_p|h2o_p : Dimethyl sulfoxide reductase (Demethylmenaquinol 8) (periplasm)
1056 : EAR120y : h_c|nadph_c|tddec2eACP_c : ddcaACP_c|nadp_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C12:0)
1057 : DMSOtex : dmso_e : dmso_p : Dimethyl sulfoxide transport via diffusion (extracellular to periplasm)
1058 : ASCBPL : ascb6p_c|h2o_c : 3dhgulnp_c|h_c : L-ascorbate 6-phosphate lactonase
1059 : DMSOtpp : dmso_p : dmso_c : Dimethyl sulfoxide transport via diffusion (periplasm)
1060 : DMStex : dms_e : dms_p : Dimethyl sulfide transport via diffusion (extracellular to periplasm)
1061 : EAR121x : h_c|nadh_c|t3c5ddeceACP_c : cddec5eACP_c|nad_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C12:1)
1062 : EAR121y : h_c|nadph_c|t3c5ddeceACP_c : cddec5eACP_c|nadp_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C12:1)
1063 : EAR140x : h_c|nadh_c|tmrs2eACP_c : myrsACP_c|nad_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C14:0)
1064 : FCLK : atp_c|fcl__L_c : adp_c|fc1p_c|h_c : L-fuculokinase
1065 : EAR140y : h_c|nadph_c|tmrs2eACP_c : myrsACP_c|nadp_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C14:0)
1066 : EAR141x : h_c|nadh_c|t3c7mrseACP_c : nad_c|tdeACP_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C14:1)
1067 : EAR141y : h_c|nadph_c|t3c7mrseACP_c : nadp_c|tdeACP_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C14:1)
1068 : EAR160x : h_c|nadh_c|tpalm2eACP_c : nad_c|palmACP_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C16:0)
1069 : EAR160y : h_c|nadph_c|tpalm2eACP_c : nadp_c|palmACP_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C16:0)
1070 : EAR161x : h_c|nadh_c|t3c9palmeACP_c : hdeACP_c|nad_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C16:1)
1071 : EAR161y : h_c|nadph_c|t3c9palmeACP_c : hdeACP_c|nadp_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C16:1)
1072 : EAR180x : h_c|nadh_c|toctd2eACP_c : nad_c|ocdcaACP_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C18:0)
1073 : EAR180y : h_c|nadph_c|toctd2eACP_c : nadp_c|ocdcaACP_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C18:0)
1074 : EAR181x : h_c|nadh_c|t3c11vaceACP_c : nad_c|octeACP_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C18:1)
1075 : EAR181y : h_c|nadph_c|t3c11vaceACP_c : nadp_c|octeACP_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C18:1)
1076 : ECOAH5 : 3hddcoa_c : dd2coa_c|h2o_c : 3-hydroxyacyl-CoA dehydratase (3-hydroxydodecanoyl-CoA)
1077 : ECOAH6 : 3htdcoa_c : h2o_c|td2coa_c : 3-hydroxyacyl-CoA dehydratase (3-hydroxytetradecanoyl-CoA)
1078 : ECOAH7 : 3hhdcoa_c : h2o_c|hdd2coa_c : 3-hydroxyacyl-CoA dehydratase (3-hydroxyhexadecanoyl-CoA)
1079 : ECOAH8 : 3hodcoa_c : h2o_c|od2coa_c : 3-hydroxyacyl-CoA dehydratase (3-hydroxyoctadecanoyl-CoA)
1080 : EDA : 2ddg6p_c : g3p_c|pyr_c : 2-dehydro-3-deoxy-phosphogluconate aldolase
1081 : EDD : 6pgc_c : 2ddg6p_c|h2o_c : 6-phosphogluconate dehydratase
1082 : EDTXS1 : ddcaACP_c|kdo2lipid4_c : ACP_c|kdo2lipid4L_c : Endotoxin Synthesis (lauroyl transferase)
1083 : EDTXS2 : kdo2lipid4L_c|myrsACP_c : ACP_c|lipa_c : Endotoxin Synthesis (myristoyl transferase)
1084 : EDTXS3 : hdeACP_c|kdo2lipid4_c : ACP_c|kdo2lipid4p_c : Endotoxin Synthesis (palmitoleoyl ACP)
1085 : EDTXS4 : kdo2lipid4p_c|myrsACP_c : ACP_c|lipa_cold_c : Endotoxin Synthesis (myristoyl transferase)
1086 : EAR40x : but2eACP_c|h_c|nadh_c : butACP_c|nad_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C4:0)
1087 : EAR40y : but2eACP_c|h_c|nadph_c : butACP_c|nadp_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C4:0)
1088 : EAR60x : h_c|nadh_c|thex2eACP_c : hexACP_c|nad_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C6:0)
1089 : EAR60y : h_c|nadph_c|thex2eACP_c : hexACP_c|nadp_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C6:0)
1090 : EGMEACPR : egmeACP_c|h_c|nadph_c : gmeACP_c|nadp_c : Enoylglutaryl-[ACP] methyl ester reductase
1091 : FCLPA : fc1p_c : dhap_c|lald__L_c : L-fuculose 1-phosphate aldolase
1092 : ENLIPAabctex : atp_c|enlipa_p|h2o_c : adp_c|enlipa_e|h_c|pi_c : Phosphoethanolamine lipid A transport via ABC system (periplasm to extracellular)
1093 : ENO : 2pg_c : h2o_c|pep_c : Enolase
1094 : EAR80x : h_c|nadh_c|toct2eACP_c : nad_c|ocACP_c : Enoyl-[acyl-carrier-protein] reductase (NADH) (n-C8:0)
1095 : EAR80y : h_c|nadph_c|toct2eACP_c : nadp_c|ocACP_c : Enoyl-[acyl-carrier-protein] reductase (NADPH) (n-C8:0)
1096 : ECA4COLIPAabctex : atp_c|eca4colipa_p|h2o_c : adp_c|eca4colipa_e|h_c|pi_c : Enterobacterial common antigen (x4) core oligosaccharide lipid A transport via ABC system (periplasm to extracellular)
1097 : ENTCS : 23dhba_c|seramp_c : amp_c|enter_c|h_c : Enterochelin synthase
1098 : ENTERES : enter_c|h2o_c : 23dhbzs_c|h_c : Enterochelin Esterase
1099 : ENTERES2 : feenter_c|h2o_c : 23dhbzs_c|fe3_c|h_c : Enterochelin Esterase (Fe containing)
1100 : EPMEACPR : epmeACP_c|h_c|nadph_c : nadp_c|pmeACP_c : Enoylpimeloyl-[ACP] methyl ester reductase
1101 : ECA4OALpp : colipa_p|eca4und_p : eca4colipa_p|h_p|udcpdp_p : Enterobacterial common antigen (x4) O-antigen ligase (periplasm)
1102 : ECAP1pp : unagamuf_p : eca2und_p|h_p|udcpdp_p : Enterobacterial common antigen polymerase (periplasm)
1103 : ECAP2pp : eca2und_p|unagamuf_p : eca3und_p|h_p|udcpdp_p : Enterobacterial common antigen polymerase (periplasm)
1104 : ECAP3pp : eca3und_p|unagamuf_p : eca4und_p|h_p|udcpdp_p : Enterobacterial common antigen polymerase (periplasm)
1105 : ECAtpp : unagamuf_c : unagamuf_p : Enterobacterial common antigen transferase (flippase, cytoplasm to periplasm)
1106 : ETHAAL : etha_c : acald_c|nh4_c : Ethanolamine ammonia-lyase
1107 : ETHAt2pp : etha_p|h_p : etha_c|h_c : Ethanolamine transport in via proton symport
1108 : ECOAH1 : 3hbcoa_c : b2coa_c|h2o_c : 3-hydroxyacyl-CoA dehydratase (3-hydroxybutanoyl-CoA)
1109 : FCLT : fe2_c|ppp9_c : h_c|pheme_c : Ferrochelatase
1110 : ECOAH2 : 3hhcoa_c : h2o_c|hx2coa_c : 3-hydroxyacyl-CoA dehydratase (3-hydroxyhexanoyl-CoA)
1111 : ECOAH3 : 3hocoa_c : h2o_c|oc2coa_c : 3-hydroxyacyl-CoA dehydratase (3-hydroxyoctanoyl-CoA)
1112 : ETHAtex : etha_e : etha_p : Ethanolamine transport via diffusion (extracellular)
1113 : ETHSO3abcpp : atp_c|ethso3_p|h2o_c : adp_c|ethso3_c|h_c|pi_c : Ethanesulfonate transport via ABC system (periplasm)
1114 : ETHSO3tex : ethso3_e : ethso3_p : Ethanesulfonate transport via diffusion (extracellular to periplasm)
1115 : ECOAH4 : 3hdcoa_c : dc2coa_c|h2o_c : 3-hydroxyacyl-CoA dehydratase (3-hydroxydecanoyl-CoA)
1116 : ETOHtex : etoh_e : etoh_p : Ethanol transport via diffusion (extracellular to periplasm)
1117 : FDH4pp : for_p|h_c|q8_c : co2_p|h_p|q8h2_c : Formate dehydrogenase (quinone-8) (periplasm)
1118 : ETOHtrpp : etoh_p : etoh_c : Ethanol reversible transport via diffusion (periplasm)
1119 : F6PA : f6p_c : dha_c|g3p_c : Fructose 6-phosphate aldolase
1120 : F6PP : f6p_c|h2o_c : fru_c|pi_c : D-fructose 6-phosphate phosphatase
1121 : FHL : for_c|h_c : co2_c|h2_c : Formate-hydrogen lyase
1122 : FLDR2 : flxso_c|nadph_c : flxr_c|h_c|nadp_c : Flavodoxin reductase (NADPH)
1123 : F6Pt6_2pp : f6p_p|pi_c : f6p_c|pi_p : Fructose-6-phosphate transport via phosphate antiport (periplasm)
1124 : FLVR : h_c|nadph_c|ribflv_c : nadp_c|rbflvrd_c : Flavin reductase
1125 : FDH5pp : for_p|h_c|mqn8_c : co2_p|h_p|mql8_c : Formate Dehydrogenase (menaquinone-8) (periplasm)
1126 : FLVRx : h_c|nadh_c|ribflv_c : nad_c|rbflvrd_c : Flavin reductase (NAD)
1127 : FMETTRS : 10fthf_c|mettrna_c : fmettrna_c|h_c|thf_c : Methionyl-tRNA formyltransferase
1128 : FMNAT : atp_c|fmn_c|h_c : fad_c|ppi_c : FMN adenylyltransferase
1129 : FMNRx : fmn_c|h_c|nadh_c : fmnh2_c|nad_c : FMN reductase
1130 : F6Ptex : f6p_e : f6p_p : Fructose 6-phosphate transport via diffusion (extracellular to periplasm)
1131 : FA100ACPHi : dcaACP_c|h2o_c : ACP_c|dca_c|h_c : Fatty-acyl-ACP hydrolase
1132 : FA120ACPHi : ddcaACP_c|h2o_c : ACP_c|ddca_c|h_c : Fatty-acyl-ACP hydrolase
1133 : FA140ACPHi : h2o_c|myrsACP_c : ACP_c|h_c|ttdca_c : Fatty-acyl-ACP hydrolase
1134 : FA141ACPHi : h2o_c|tdeACP_c : ACP_c|h_c|ttdcea_c : Fatty-acyl-ACP hydrolase
1135 : FA160ACPHi : h2o_c|palmACP_c : ACP_c|h_c|hdca_c : Fatty-acyl-ACP hydrolase
1136 : FA161ACPHi : h2o_c|hdeACP_c : ACP_c|h_c|hdcea_c : Fatty-acyl-ACP hydrolase
1137 : FMNRx2 : fmn_c|h_c|nadph_c : fmnh2_c|nadp_c : FMN reductase
1138 : FOMETRi : 5fthf_c|h_c : h2o_c|methf_c : Aminomethyltransferase
1139 : FORCT : forcoa_c|oxa_c : for_c|oxalcoa_c : Formyl-CoA Transferase
1140 : FDMO : fmnh2_c|isetac_c|o2_c : fmn_c|gcald_c|h2o_c|h_c|so3_c : FMNH2-dependent monooxygenase
1141 : FORt2pp : for_p|h_p : for_c|h_c : Formate transport via proton symport (uptake only, periplasm)
1142 : FORtex : for_e : for_p : Formate transport via diffusion (extracellular to periplasm)
1143 : FORtppi : for_c : for_p : Formate transport via diffusion (cytoplasm to periplasm)
1144 : FRD2 : fum_c|mql8_c : mqn8_c|succ_c : Fumarate reductase
1145 : FRD3 : 2dmmql8_c|fum_c : 2dmmq8_c|succ_c : Fumarate reductase
1146 : FRUK : atp_c|f1p_c : adp_c|fdp_c|h_c : Fructose-1-phosphate kinase
1147 : FRULYSDG : frulysp_c|h2o_c : g6p_c|lys__L_c : Fructoselysine phosphate deglycase
1148 : FRULYSE : psclys_c : frulys_c : Fructoselysine 3-epimerase
1149 : FA80ACPHi : h2o_c|ocACP_c : ACP_c|h_c|octa_c : Fatty-acyl-ACP hydrolase
1150 : FDMO2 : fmnh2_c|mso3_c|o2_c : fald_c|fmn_c|h2o_c|h_c|so3_c : FMNH2-dependent monooxygenase (methanesulfonate)
1151 : FRULYSK : atp_c|frulys_c : adp_c|frulysp_c|h_c : Fructoselysine Kinase
1152 : FRULYSt2pp : frulys_p|h_p : frulys_c|h_c : Fructoselysine transport via proton symport (periplasm)
1153 : FRULYStex : frulys_e : frulys_p : Fructoselysine transporter via diffusion (extracellular)
1154 : FRUURt2rpp : fruur_p|h_p : fruur_c|h_c : D-fructuronate transport via proton symport, reversible (periplasm)
1155 : FRUURtex : fruur_e : fruur_p : D-fructuronate transport via diffusion (extracellular)
1156 : FACOAE100 : dcacoa_c|h2o_c : coa_c|dca_c|h_c : Fatty-acid-CoA thioesterase (decanoate)
1157 : FACOAE120 : ddcacoa_c|h2o_c : coa_c|ddca_c|h_c : Fatty-acid-CoA thioesterase (dodecanoate)
1158 : FACOAE140 : h2o_c|tdcoa_c : coa_c|h_c|ttdca_c : Fatty-acid-CoA thioesterase (tetradecanoate)
1159 : FRUpts2pp : fru_p|pep_c : f6p_c|pyr_c : Fructose transport via PEP:Pyr PTS (f6p generating) (periplasm)
1160 : FRUptspp : fru_p|pep_c : f1p_c|pyr_c : D-fructose transport via PEP:Pyr PTS (periplasm)
1161 : FRUtex : fru_e : fru_p : D-fructose transport via diffusion (extracellular to periplasm)
1162 : FTHFD : 10fthf_c|h2o_c : for_c|h_c|thf_c : Formyltetrahydrofolate deformylase
1163 : FTHFLi : atp_c|for_c|thf_c : 10fthf_c|adp_c|pi_c : Formate-tetrahydrofolate ligase
1164 : FUCtex : fuc__L_e : fuc__L_p : L-fucose transport via diffusion (extracellular to periplasm)
1165 : FUCtpp : fuc__L_p|h_p : fuc__L_c|h_c : L-fucose transport via proton symport (periplasm)
1166 : FUM : fum_c|h2o_c : mal__L_c : Fumarase
1167 : FUMt2_2pp : fum_p|h_p : fum_c|h_c : Fumarate transport via proton symport (2 H) (periplasm)
1168 : FUMt2_3pp : fum_p|h_p : fum_c|h_c : Fumarate transport via proton symport (3 H) (periplasm)
1169 : FACOAE141 : h2o_c|tdecoa_c : coa_c|h_c|ttdcea_c : Fatty-acid-CoA thioesterase (tetradecenoate)
1170 : FACOAE160 : h2o_c|pmtcoa_c : coa_c|h_c|hdca_c : Fatty-acid-CoA thioesterase (hexadecanoate)
1171 : FACOAE161 : h2o_c|hdcoa_c : coa_c|h_c|hdcea_c : Fatty-acid-CoA thioesterase (hexadecenoate)
1172 : FACOAE180 : h2o_c|stcoa_c : coa_c|h_c|ocdca_c : Fatty-acid-CoA thioesterase (octadecanoate)
1173 : FACOAE181 : h2o_c|odecoa_c : coa_c|h_c|ocdcea_c : Fatty-acid-CoA thioesterase (octadecenoate)
1174 : FUMtex : fum_e : fum_p : Fumarate transport via diffusion (extracellular to periplasm)
1175 : FUSAtex : fusa_e : fusa_p : Fusidic acid transport via diffusion (extracellular to periplasm)
1176 : FDMO3 : ethso3_c|fmnh2_c|o2_c : acald_c|fmn_c|h2o_c|h_c|so3_c : FMNH2-dependent monooxygenase (ethanesulfonate)
1177 : FUSAtpp : fusa_p|h_p : fusa_e|h_c : Fusidic acid transport via TolC system
1178 : G1PACT : accoa_c|gam1p_c : acgam1p_c|coa_c|h_c : Glucosamine-1-phosphate N-acetyltransferase
1179 : G1PPpp : g1p_p|h2o_p : glc__D_p|pi_p : Glucose-1-phosphatase
1180 : FACOAE60 : h2o_c|hxcoa_c : coa_c|h_c|hxa_c : Fatty-acid-CoA thioesterase (hexanoate)
1181 : FACOAE80 : h2o_c|occoa_c : coa_c|h_c|octa_c : Fatty-acid-CoA thioesterase (octanoate)
1182 : FACOAL100t2pp : atp_c|coa_c|dca_p|h_p : amp_c|dcacoa_c|h_c|ppi_c : Fatty-acid-CoA ligase (decanoate transport via vectoral Co-A coupling)
1183 : FACOAL120t2pp : atp_c|coa_c|ddca_p|h_p : amp_c|ddcacoa_c|h_c|ppi_c : Fatty-acid-CoA ligase (dodecanoate transport via vectoral Co-A coupling)
1184 : FACOAL140t2pp : atp_c|coa_c|h_p|ttdca_p : amp_c|h_c|ppi_c|tdcoa_c : Fatty-acid-CoA ligase (tetradecanoate transport via vectoral Co-A coupling)
1185 : G1PTT : dttp_c|g1p_c|h_c : dtdpglu_c|ppi_c : Glucose-1-phosphate thymidylyltransferase
1186 : G1Ptex : g1p_e : g1p_p : D-glucose 1-phosphate transport via diffusion
1187 : G1SAT : glu1sa_c : 5aop_c : Glutamate-1-semialdehyde aminotransferase
1188 : FACOAL141t2pp : atp_c|coa_c|h_p|ttdcea_p : amp_c|h_c|ppi_c|tdecoa_c : Fatty-acid-CoA ligase (tetradecenoate transport via vectoral Co-A coupling)
1189 : FDMO4 : butso3_c|fmnh2_c|o2_c : btal_c|fmn_c|h2o_c|h_c|so3_c : FMNH2-dependent monooxygenase (butanesulfonate)
1190 : FACOAL160t2pp : atp_c|coa_c|h_p|hdca_p : amp_c|h_c|pmtcoa_c|ppi_c : Fatty-acid-CoA ligase (hexadecanoate transport via vectoral Co-A coupling)
1191 : FACOAL161t2pp : atp_c|coa_c|h_p|hdcea_p : amp_c|h_c|hdcoa_c|ppi_c : Fatty-acid-CoA ligase (hexadecenoate transport via vectoral Co-A coupling)
1192 : FACOAL180t2pp : atp_c|coa_c|h_p|ocdca_p : amp_c|h_c|ppi_c|stcoa_c : Fatty-acid-CoA ligase (octadecanoate transport via vectoral Co-A coupling)
1193 : FACOAL181t2pp : atp_c|coa_c|h_p|ocdcea_p : amp_c|h_c|odecoa_c|ppi_c : Fatty-acid-CoA ligase (octadecenoate transport via vectoral Co-A coupling)
1194 : FACOAL60t2pp : atp_c|coa_c|h_p|hxa_p : amp_c|h_c|hxcoa_c|ppi_c : Fatty-acid-CoA ligase (hexanoate transport via vectoral Co-A coupling)
1195 : FACOAL80t2pp : atp_c|coa_c|h_p|octa_p : amp_c|h_c|occoa_c|ppi_c : Fatty-acid-CoA ligase (octanoate transport via vectoral Co-A coupling)
1196 : G2PP : glyc2p_c|h2o_c : glyc_c|pi_c : Glycerol-2-phosphate phosphatase
1197 : G2PPpp : glyc2p_p|h2o_p : glyc_p|pi_p : Glycerol 2-phosphate phosphatase (periplasmic)
1198 : G3PAT120 : ddcaACP_c|glyc3p_c : 1ddecg3p_c|ACP_c : Glycerol-3-phosphate acyltransferase (C12:0)
1199 : G3PAT140 : glyc3p_c|myrsACP_c : 1tdecg3p_c|ACP_c : Glycerol-3-phosphate acyltransferase (C14:0)
1200 : G3PAT141 : glyc3p_c|tdeACP_c : 1tdec7eg3p_c|ACP_c : Glycerol-3-phosphate acyltransferase (C14:1)
1201 : G3PAT160 : glyc3p_c|palmACP_c : 1hdecg3p_c|ACP_c : Glycerol-3-phosphate acyltransferase (C16:0)
1202 : G3PAT161 : glyc3p_c|hdeACP_c : 1hdec9eg3p_c|ACP_c : Glycerol-3-phosphate acyltransferase (C16:1)
1203 : G3PAT180 : glyc3p_c|ocdcaACP_c : 1odecg3p_c|ACP_c : Glycerol-3-phosphate acyltransferase (C18:0)
1204 : FADRx : fad_c|h_c|nadh_c : fadh2_c|nad_c : FAD reductase
1205 : FDMO6 : fmnh2_c|o2_c|sulfac_c : fmn_c|glx_c|h2o_c|h_c|so3_c : FMNH2-dependent monooxygenase (sulfoacetate)
1206 : FADRx2 : fad_c|h_c|nadph_c : fadh2_c|nadp_c : FAD reductase
1207 : FALDH2 : hmgth_c|nad_c : Sfglutth_c|h_c|nadh_c : Formaldehyde dehydrogenase
1208 : FALDtex : fald_e : fald_p : Formaldehyde transport via diffusion (extracellular to periplasm)
1209 : FALDtpp : fald_p : fald_c : Formaldehyde transport via diffusion (periplasm)
1210 : FALGTHLs : fald_c|gthrd_c : hmgth_c : Formaldehyde glutathione ligase (spontaneous)
1211 : G3PAT181 : glyc3p_c|octeACP_c : 1odec11eg3p_c|ACP_c : Glycerol-3-phosphate acyltransferase (C18:1)
1212 : G3PCabcpp : atp_c|g3pc_p|h2o_c : adp_c|g3pc_c|h_c|pi_c : Sn-glycerol-3-phosphocholine transport via ABC system (periplasm)
1213 : G3PCtex : g3pc_e : g3pc_p : Glycero-3-phosphocholine transport via diffusion (extracellular to periplasm)
1214 : G3PD2 : glyc3p_c|nadp_c : dhap_c|h_c|nadph_c : Glycerol-3-phosphate dehydrogenase (NADP)
1215 : G3PD5 : glyc3p_c|q8_c : dhap_c|q8h2_c : Glycerol-3-phosphate dehydrogenase (ubiquinone-8)
1216 : G3PD6 : glyc3p_c|mqn8_c : dhap_c|mql8_c : Glycerol-3-phosphate dehydrogenase (menaquinone-8)
1217 : FBA : fdp_c : dhap_c|g3p_c : Fructose-bisphosphate aldolase
1218 : FBA3 : s17bp_c : dhap_c|e4p_c : Sedoheptulose 1,7-bisphosphate D-glyceraldehyde-3-phosphate-lyase
1219 : G3PD7 : 2dmmq8_c|glyc3p_c : 2dmmql8_c|dhap_c : Glycerol-3-phosphate dehydrogenase (demethylmenaquinone-8)
1220 : FE2abcpp : atp_c|fe2_p|h2o_c : adp_c|fe2_c|h_c|pi_c : Iron (II) transport via ABC system (periplasm)
1221 : FBP : fdp_c|h2o_c : f6p_c|pi_c : Fructose-bisphosphatase
1222 : G3PEabcpp : atp_c|g3pe_p|h2o_c : adp_c|g3pe_c|h_c|pi_c : Sn-glycerol-3-phosphoethanolamine transport via ABC system (periplasm)
1223 : FE2t2pp : fe2_p|h_p : fe2_c|h_c : Iron (II) transport in via proton symport (periplasm)
1224 : G3PEtex : g3pe_e : g3pe_p : Glycero-3-phosphoethanolamine transport via diffusion (extracellular to periplasm)
1225 : G3PGabcpp : atp_c|g3pg_p|h2o_c : adp_c|g3pg_c|h_c|pi_c : Sn-glycerol-3-phosphoglycerol transport via ABC system (periplasm)
1226 : G3PGtex : g3pg_e : g3pg_p : Glycerophoglycerol transport via diffusion (extracellular to periplasm)
1227 : G3PIabcpp : atp_c|g3pi_p|h2o_c : adp_c|g3pi_c|h_c|pi_c : Sn-glycerol-3-phosphoethanolamine transport via ABC system (periplasm)
1228 : G3PItex : g3pi_e : g3pi_p : Glycero-3-phospho-1-inositol transport via diffusion (extracellular to periplasm)
1229 : FCI : fuc__L_c : fcl__L_c : L-fucose isomerase
1230 : G3PSabcpp : atp_c|g3ps_p|h2o_c : adp_c|g3ps_c|h_c|pi_c : Sn-glycerol-3-phosphoserine transport via ABC system (periplasm)
1231 : FE2t3pp : fe2_c|h_p : fe2_p|h_c : Iron (Fe+2) transport out via proton antiport (periplasm)
1232 : G3PStex : g3ps_e : g3ps_p : Glycerophosphserine transport via diffusion (extracellular to periplasm)
1233 : G3PT : glyc3p_c|h2o_c : glyc_c|pi_c : Glycerol-3-phosphatase
1234 : GGPTRCS : atp_c|glu__L_c|ptrc_c : adp_c|ggptrc_c|h_c|pi_c : Gamma glutamyl putrescine synthase
1235 : GHBDHx : h_c|nadh_c|sucsal_c : ghb_c|nad_c : Gamma-hydroxybutyrate dehydrogenase (NADH)
1236 : GHMT2r : ser__L_c|thf_c : gly_c|h2o_c|mlthf_c : Glycine hydroxymethyltransferase, reversible
1237 : G5SADs : glu5sa_c : 1pyr5c_c|h2o_c|h_c : L-glutamate 5-semialdehyde dehydratase (spontaneous)
1238 : FE2tex : fe2_e : fe2_p : Iron (II) transport via diffusion (extracellular to periplasm)
1239 : G5SD : glu5p_c|h_c|nadph_c : glu5sa_c|nadp_c|pi_c : Glutamate-5-semialdehyde dehydrogenase
1240 : G6PDA : gam6p_c|h2o_c : f6p_c|nh4_c : Glucosamine-6-phosphate deaminase
1241 : GK1 : atp_c|gmp_c : adp_c|gdp_c : Guanylate kinase (GMP:ATP)
1242 : GLBRAN2 : glycogen_c : bglycogen_c : 1,4-alpha-glucan branching enzyme (glycogen -> bglycogen)
1243 : GLCATr : accoa_c|glc__D_c : acglc__D_c|coa_c : D-glucose O-acetyltransferase
1244 : G6PDH2r : g6p_c|nadp_c : 6pgl_c|h_c|nadph_c : Glucose 6-phosphate dehydrogenase
1245 : FE2tpp : fe2_p : fe2_c : Iron (+2) transport in via permease (no H+)
1246 : G6PP : g6p_c|h2o_c : glc__D_c|pi_c : Glucose-6-phosphate phosphatase
1247 : G6Pt6_2pp : g6p_p|pi_c : g6p_c|pi_p : Glucose-6-phosphate transport via phosphate antiport (periplasm)
1248 : G6Ptex : g6p_e : g6p_p : Glucose 6-phosphate transport via diffusion (extracellular to periplasm)
1249 : GAL1PPpp : gal1p_p|h2o_p : gal_p|pi_p : D-galactose 1-phosphatase
1250 : GLCDpp : glc__D_p|h2o_p|q8_c : glcn_p|h_p|q8h2_c : Glucose dehydrogenase (ubiquinone-8 as acceptor) (periplasm)
1251 : FE3DCITabcpp : atp_c|fe3dcit_p|h2o_c : adp_c|cit_c|fe3_c|h_c|pi_c : Iron transport from ferric-dicitrate via ABC system (periplasm)
1252 : GLCNt2rpp : glcn_p|h_p : glcn_c|h_c : D-gluconate transport via proton symport, reversible (periplasm)
1253 : GAL1Ptex : gal1p_e : gal1p_p : D-galactose 1-phosphate transport via diffusion (extracellular to periplasm)
1254 : GALBDtex : gal_bD_e : gal_bD_p : Beta D-galactose transport via diffusion (extracellular to periplasm)
1255 : GALCTD : galct__D_c : 5dh4dglc_c|h2o_c : Galactarate dehydratase
1256 : GALCTLO : galctn__L_c|nad_c : h_c|nadh_c|tagur_c : L-galactonate oxidoreductase
1257 : GALCTND : galctn__D_c : 2dh3dgal_c|h2o_c : Galactonate dehydratase
1258 : GLCNtex : glcn_e : glcn_p : D-gluconate transport via diffusion (extracellular to periplasm)
1259 : GLCP : glycogen_c|pi_c : g1p_c : Glycogen phosphorylase
1260 : GLCP2 : bglycogen_c|pi_c : g1p_c : Glycogen phosphorylase
1261 : GALCTNLt2pp : galctn__L_p|h_p : galctn__L_c|h_c : L-galactonate transport via proton symport (periplasm)
1262 : FE3DCITtonex : fe3dcit_e|h_p : fe3dcit_p|h_c : Ferric-dicitrate transport via ton system (extracellular)
1263 : GALCTNLtex : galctn__L_e : galctn__L_p : L-galactonate transport via diffusion (extracellular to periplasm)
1264 : GALCTNt2pp : galctn__D_p|h_p : galctn__D_c|h_c : D-galactonate transport via proton symport (periplasm)
1265 : GALCTNtex : galctn__D_e : galctn__D_p : D-galactonate transport via diffusion (extracellular to periplasm)
1266 : GALCTt2rpp : galct__D_p|h_p : galct__D_c|h_c : D-galactarte transport via proton symport, reversible (periplasm)
1267 : GLCRAL : 5dh4dglc_c : 2h3oppan_c|pyr_c : 5-dehydro-4-deoxyglucarate aldolase
1268 : GLCRD : glcr_c : 5dh4dglc_c|h2o_c : Glucarate dehydratase
1269 : GLCRt2rpp : glcr_p|h_p : glcr_c|h_c : D-glucarate transport via proton symport, reversible (periplasm)
1270 : GALCTtex : galct__D_e : galct__D_p : D-galactarte transport via diffusion (extracellular to periplasm)
1271 : FE3DHBZR : fe3dhbzs_c : 23dhbzs_c|fe3_c : Release of Fe(III) from ferric 2,3-dihydroxybenzoylserine
1272 : GALKr : atp_c|gal_c : adp_c|gal1p_c|h_c : Galactokinase
1273 : GALM2pp : gal_bD_p : gal_p : Aldose-1-epimerase
1274 : GALS3 : h2o_c|melib_c : gal_c|glc__D_c : A-galactosidase (melibiose)
1275 : GLCRtex : glcr_e : glcr_p : D-glucarate transport via diffusion (extracellular to periplasm)
1276 : GLCS1 : adpglc_c : adp_c|glycogen_c|h_c : Glycogen synthase (ADPGlc)
1277 : GLCTR1 : icolipa_c|udpg_c : gicolipa_c|h_c|udp_c : Glucosyltransferase I (LPS core synthesis)
1278 : GLCTR2 : gagicolipa_c|udpg_c : ggagicolipa_c|h_c|udp_c : Glucosyltransferase II (LPS core synthesis)
1279 : GALT1 : gicolipa_c|udpg_c : gagicolipa_c|h_c|udp_c : Galactosyltransferase I (LPS core synthesis)
1280 : FE3DHBZSabcpp : atp_c|fe3dhbzs_p|h2o_c : adp_c|fe3dhbzs_c|h_c|pi_c : Ferric 2,3-dihydroxybenzoylserine transport via ABC system (periplasm)
1281 : GALTptspp : galt_p|pep_c : galt1p_c|pyr_c : Galactitol transport via PEP:Pyr PTS (periplasm)
1282 : GLCTR3 : ggagicolipa_c|udpg_c : gggagicolipa_c|h_c|udp_c : Glucosyltransferase III (LPS core synthesis)
1283 : FE3DHBZStonex : fe3dhbzs_e|h_p : fe3dhbzs_p|h_c : Ferric 2,3-dihydroxybenzoylserine transport via ton system (extracellular)
1284 : GLCUR1Ptex : glcur1p_e : glcur1p_p : D-glucuronate 1-phosphate transport via diffusion (extracellular to periplasm)
1285 : GALTtex : galt_e : galt_p : Galactitol transport via diffusion (extracellular to periplasm)
1286 : GLCURt2rpp : glcur_p|h_p : glcur_c|h_c : D-glucuronate transport via proton symport, reversible (periplasm)
1287 : GLCURtex : glcur_e : glcur_p : D-glucuronat transport via diffusion (extracellular to periplasm)
1288 : GLCabcpp : atp_c|glc__D_p|h2o_c : adp_c|glc__D_c|h_c|pi_c : D-glucose transport via ABC system (periplasm)
1289 : GALURt2rpp : galur_p|h_p : galur_c|h_c : D-galacturonate transport via proton symport, reversible (periplasm)
1290 : GALURtex : galur_e : galur_p : D-galacturonate transport via diffusion (extracellular to periplasm)
1291 : GALUi : g1p_c|h_c|utp_c : ppi_c|udpg_c : UTP-glucose-1-phosphate uridylyltransferase (irreversible)
1292 : GLCptspp : glc__D_p|pep_c : g6p_c|pyr_c : D-glucose transport via PEP:Pyr PTS (periplasm)
1293 : FE3HOXR1 : fadh2_c|fe3hox_c : fad_c|fe2_c|fe3hox_un_c|h_c : Fe(III)hydroxamate reductase
1294 : GLCt2pp : glc__D_p|h_p : glc__D_c|h_c : D-glucose transport in via proton symport (periplasm)
1295 : GALabcpp : atp_c|gal_p|h2o_c : adp_c|gal_c|h_c|pi_c : D-galactose transport via ABC system (periplasm)
1296 : FE3HOXR2 : fe3hox_c|fmnh2_c : fe2_c|fe3hox_un_c|fmn_c|h_c : Fe(III)hydroxamate reductase
1297 : GLCtex_copy1 : glc__D_e : glc__D_p : Glucose transport via diffusion (extracellular to periplasm)
1298 : FE3HOXR3 : fe3hox_c|rbflvrd_c : fe2_c|fe3hox_un_c|h_c|ribflv_c : Fe(III)hydroxamate reductase
1299 : GLCtex_copy2 : glc__D_e : glc__D_p : Glucose transport via diffusion (extracellular to periplasm)
1300 : GLDBRAN2 : bglycogen_c : glycogen_c : Glycogen debranching enzyme (bglycogen -> glycogen)
1301 : FE3HOXUtex : fe3hox_un_c|h_p : fe3hox_un_p|h_c : Fe(III)hydroxamate unloaded secretion
1302 : GLGC : atp_c|g1p_c|h_c : adpglc_c|ppi_c : Glucose-1-phosphate adenylyltransferase
1303 : FE3HOXUtpp : fe3hox_un_p|h_p : fe3hox_un_e|h_c : Fe(III)hydroxamate unloaded secretion (extracellular)
1304 : GLNS : atp_c|glu__L_c|nh4_c : adp_c|gln__L_c|h_c|pi_c : Glutamine synthetase
1305 : FE3HOXabcpp : atp_c|fe3hox_p|h2o_c : adp_c|fe3hox_c|h_c|pi_c : Ferric-dicitrate transport via ABC system (periplasm)
1306 : GLNTRS : atp_c|gln__L_c|trnagln_c : amp_c|glntrna_c|ppi_c : Glutaminyl-tRNA synthetase
1307 : FE3HOXexs : fe3_e|fe3hox_un_e : fe3hox_e : Fe(III) hydroxamate Fe-loading reaction (spontaneaous)
1308 : GLNabcpp : atp_c|gln__L_p|h2o_c : adp_c|gln__L_c|h_c|pi_c : L-glutamine transport via ABC system (periplasm)
1309 : GLNtex : gln__L_e : gln__L_p : L-glutamine transport via diffusion (extracellular to periplasm)
1310 : GLTPD : galt1p_c|nad_c : h_c|nadh_c|tag6p__D_c : Galactitol-1-phosphate dehydrogenase
1311 : GLU5K : atp_c|glu__L_c : adp_c|glu5p_c : Glutamate 5-kinase
1312 : GLUABUTt7pp : 4abut_c|glu__L_p : 4abut_p|glu__L_c : 4-aminobutyrate/glutamate antiport (periplasm)
1313 : GALt2pp : gal_p|h_p : gal_c|h_c : D-galactose transport in via proton symport (periplasm)
1314 : GALtex : gal_e : gal_p : D-galactose transport via diffusion (extracellular to periplasm)
1315 : GAM6Pt6_2pp : gam6p_p|pi_c : gam6p_c|pi_p : D-Glucosamine 6-phosphate transport via phosphate antiport (periplasm)
1316 : GAMAN6Ptex : gam6p_e : gam6p_p : D-glucosamine 6-phosphate transport via diffusion (extracellular to periplasm)
1317 : GAMptspp : gam_p|pep_c : gam6p_c|pyr_c : D-glucosamine transport via PEP:Pyr PTS (periplasm)
1318 : GAMtex : gam_e : gam_p : D-glucosamine transport via diffusion (extracellular to periplasm)
1319 : GAPD : g3p_c|nad_c|pi_c : 13dpg_c|h_c|nadh_c : Glyceraldehyde-3-phosphate dehydrogenase
1320 : GLUCYS : atp_c|cys__L_c|glu__L_c : adp_c|glucys_c|h_c|pi_c : Gamma-glutamylcysteine synthetase
1321 : GLUDC : glu__L_c|h_c : 4abut_c|co2_c : Glutamate Decarboxylase
1322 : GLUDy : glu__L_c|h2o_c|nadp_c : akg_c|h_c|nadph_c|nh4_c : Glutamate dehydrogenase (NADP)
1323 : GLUN : gln__L_c|h2o_c : glu__L_c|nh4_c : Glutaminase
1324 : GLUNpp : gln__L_p|h2o_p : glu__L_p|nh4_p : Glutaminase
1325 : GLUPRT : gln__L_c|h2o_c|prpp_c : glu__L_c|ppi_c|pram_c : Glutamine phosphoribosyldiphosphate amidotransferase
1326 : GLUR : glu__D_c : glu__L_c : Glutamate racemase
1327 : GARFT : 10fthf_c|gar_c : fgam_c|h_c|thf_c : Phosphoribosylglycinamide formyltransferase
1328 : FE3HOXtonex : fe3hox_e|h_p : fe3hox_p|h_c : Fe(III)hydroxamine transport via ton system (extracellular)
1329 : GART : atp_c|for_c|gar_c : adp_c|fgam_c|h_c|pi_c : GAR transformylase-T
1330 : GLUSy : akg_c|gln__L_c|h_c|nadph_c : glu__L_c|nadp_c : Glutamate synthase (NADPH)
1331 : GLUTRR : glutrna_c|h_c|nadph_c : glu1sa_c|nadp_c|trnaglu_c : Glutamyl-tRNA reductase
1332 : GLUTRS : atp_c|glu__L_c|trnaglu_c : amp_c|glutrna_c|ppi_c : Glutamyl-tRNA synthetase
1333 : GLUabcpp : atp_c|glu__L_p|h2o_c : adp_c|glu__L_c|h_c|pi_c : L-glutamate transport via ABC system (periplasm)
1334 : GBBTNtex : gbbtn_e : gbbtn_p : Gamma-butyrobetaine transport via diffusion (extracellular to periplasm)
1335 : GCALDD : gcald_c|h2o_c|nad_c : glyclt_c|h_c|nadh_c : Glycolaldehyde dehydrogenase
1336 : GDMANE : gdpddman_c : gdpofuc_c : GDP-4-dehydro-6-deoxy-D-mannose epimerase
1337 : GLUt2rpp : glu__L_p|h_p : glu__L_c|h_c : L-glutamate transport via proton symport, reversible (periplasm)
1338 : FE3Ri : fadh2_c|fe3_c : fad_c|fe2_c|h_c : Fe(III) reduction
1339 : GLUt4pp : glu__L_p|na1_p : glu__L_c|na1_c : Na+/glutamate symport (periplasm)
1340 : GLUtex : glu__L_e : glu__L_p : L-glutamate transport via diffusion (extracellular to periplasm)
1341 : GDPDPK : atp_c|gdp_c : amp_c|h_c|ppgpp_c : GDP diphosphokinase
1342 : GDPMNH : gdpmann_c|h2o_c : gdp_c|h_c|man_c : GDP-mannose mannosyl hydrolase
1343 : GLXCL : glx_c|h_c : 2h3oppan_c|co2_c : Glyoxalate carboligase
1344 : FE3abcpp : atp_c|fe3_p|h2o_c : adp_c|fe3_c|h_c|pi_c : Iron (III) transport via ABC system (periplasm to cytoplasm)
1345 : GLYALDtex : glyald_e : glyald_p : Glyceraldehyde transport via diffusion (extracellular to periplasm)
1346 : GDPMNP : gdpmann_c|h2o_c : gmp_c|h_c|man1p_c : GDP-mannose phyrophosphatase
1347 : GDPTPDP : gdptp_c|h2o_c : gtp_c|ppi_c : Guanosine 3'-diphosphate 5'-triphosphate 3'-diphosphatase
1348 : GLYALDtpp : glyald_p : glyald_c : Glyceraldehyde facilitated diffusion (periplasm)
1349 : GDPtex : gdp_e : gdp_p : GDP transport via diffusion (extracellular to periplasm)
1350 : FE3tex : fe3_e : fe3_p : Iron (III) transport via diffusion (extracellular to periplasm)
1351 : GF6PTA : f6p_c|gln__L_c : gam6p_c|glu__L_c : Glutamine-fructose-6-phosphate transaminase
1352 : GGGABADr : ggbutal_c|h2o_c|nadp_c : gg4abut_c|h_c|nadph_c : Gamma-glutamyl-gamma aminobutyric acid dehydrogenase
1353 : GGGABAH : gg4abut_c|h2o_c : 4abut_c|glu__L_c : Gamma-glutamyl-gamma-aminobutyric acid hydrolase
1354 : GGPTRCO : ggptrc_c|h2o_c|o2_c : ggbutal_c|h2o2_c|nh4_c : Gamma glutamyl putrescine oxidase
1355 : GLYAT : accoa_c|gly_c : 2aobut_c|coa_c : Glycine C-acetyltransferase
1356 : GLYBabcpp : atp_c|glyb_p|h2o_c : adp_c|glyb_c|h_c|pi_c : Glycine betaine transport via ABC system (periplasm)
1357 : GLYBt2pp : glyb_p|h_p : glyb_c|h_c : Glycine betaine transport via proton symport (periplasm)
1358 : GLYBtex : glyb_e : glyb_p : Glycine betaine transport via diffusion (extracellular to periplasm)
1359 : GLYC2Pabcpp : atp_c|glyc2p_p|h2o_c : adp_c|glyc2p_c|h_c|pi_c : Sn-Glycerol 2-phosphate transport via ABC system (periplasm)
1360 : GLYC2Ptex : glyc2p_e : glyc2p_p : Glycerol-2-phosphate transport via diffusion (extracellular to periplasm)
1361 : GLYC3Pabcpp : atp_c|glyc3p_p|h2o_c : adp_c|glyc3p_c|h_c|pi_c : Sn-Glycerol 3-phosphate transport via ABC system (periplasm)
1362 : FECRMR1 : fadh2_c|fecrm_c : fad_c|fe2_c|fecrm_un_c|h_c : Ferrichrome reductase
1363 : GLYC3Pt6pp : glyc3p_p|pi_c : glyc3p_c|pi_p : Glycerol-3-phosphate : phosphate antiporter (periplasm)
1364 : GLYC3Ptex : glyc3p_e : glyc3p_p : Glycerol-3-phosphate transport via diffusion (extracellular to periplasm)
1365 : GTPDPDP : gdptp_c|h2o_c : h_c|pi_c|ppgpp_c : Guanosine-5'-triphosphate,3'-diphosphate diphosphatase
1366 : GLYCAt2rpp : glyc__R_p|h_p : glyc__R_c|h_c : D-glycerate transport via proton symport, reversible (periplasm)
1367 : GTPDPK : atp_c|gtp_c : amp_c|gdptp_c|h_c : GTP diphosphokinase
1368 : FECRMR2 : fecrm_c|fmnh2_c : fe2_c|fecrm_un_c|fmn_c|h_c : Ferrichrome reductase
1369 : GTPHs : gtp_c|h2o_c|h_c : nh4_c|xtp_c : GTP amine hydrolysis (spontaneous)
1370 : GLYCAtex : glyc__R_e : glyc__R_p : D-glycerate transport via diffusion (extracellular to periplasm)
1371 : GLYCDx : glyc_c|nad_c : dha_c|h_c|nadh_c : Glycerol dehydrogenase
1372 : GLYCK : atp_c|glyc__R_c : 3pg_c|adp_c|h_c : Glycerate kinase
1373 : GTPtex : gtp_e : gtp_p : GTP transport via diffusion (extracellular to periplasm)
1374 : GUACYC : gtp_c : 35cgmp_c|ppi_c : Guanylate cyclase
1375 : GLYCK2 : atp_c|glyc__R_c : 2pg_c|adp_c|h_c : Glycerate kinase
1376 : FECRMR3 : fecrm_c|rbflvrd_c : fe2_c|fecrm_un_c|h_c|ribflv_c : Ferrichrome reductase
1377 : GLYCL : gly_c|nad_c|thf_c : co2_c|mlthf_c|nadh_c|nh4_c : Glycine Cleavage System
1378 : GLYCLTDx : glx_c|h_c|nadh_c : glyclt_c|nad_c : Glycolate dehydrogenase (NAD)
1379 : GLYCLTDy : glx_c|h_c|nadph_c : glyclt_c|nadp_c : Glycolate dehydrogenase (NADP)
1380 : GUAD : gua_c|h2o_c|h_c : nh4_c|xan_c : Guanine deaminase
1381 : GUAPRT : gua_c|prpp_c : gmp_c|ppi_c : Guanine phosphoribosyltransferase
1382 : GUAt2pp : gua_p|h_p : gua_c|h_c : Guanine transport in via proton symport (periplasm)
1383 : GUAtex : gua_e : gua_p : Guanine transport via diffusion (extracellular to periplasm)
1384 : GUAtpp : gua_p : gua_c : Guanine transport via diffusion (periplasm)
1385 : GUI1 : glcur_c : fruur_c : Glucuronate isomerase (D-glucuronate)
1386 : GUI2 : galur_c : tagur_c : Glucuronate isomerase (D-galacturonate)
1387 : GUR1PPpp : glcur1p_p|h2o_p : glcur_p|pi_p : Glucuronate 1-phosphate phosphatase (periplasm)
1388 : H2O2tex : h2o2_e : h2o2_p : Hydrogen peroxide transport via diffusion (external)
1389 : H2Otex : h2o_e : h2o_p : H2O transport via diffusion (extracellular to periplasm)
1390 : H2Otpp : h2o_p : h2o_c : H2O transport via diffusion (periplasm)
1391 : H2SO : h2s_c|o2_c : h_c|so4_c : Hydrogen sulfide oxidation
1392 : GLYCLTt2rpp : glyclt_p|h_p : glyclt_c|h_c : Glycolate transport via proton symport, reversible (periplasm)
1393 : GLYCLTt4pp : glyclt_p|na1_p : glyclt_c|na1_c : Glycolate transport via sodium symport (periplasm)
1394 : GLYCLTtex : glyclt_e : glyclt_p : Glycolate transport via diffusion (extracellular to periplasm)
1395 : GLYCTO2 : glyclt_c|q8_c : glx_c|q8h2_c : Glycolate oxidase
1396 : GLYCTO3 : glyclt_c|mqn8_c : glx_c|mql8_c : Glycolate oxidase
1397 : GLYCTO4 : 2dmmq8_c|glyclt_c : 2dmmql8_c|glx_c : Glycolate oxidase
1398 : GLYCtex : glyc_e : glyc_p : Glycerol transport via diffusion (extracellular to periplasm)
1399 : GLYCtpp : glyc_c : glyc_p : Glycerol transport via channel (periplasm)
1400 : GLYK : atp_c|glyc_c : adp_c|glyc3p_c|h_c : Glycerol kinase
1401 : H2St1pp : h2s_c : h2s_p : H2s transport (periplasm)
1402 : H2Stex : h2s_e : h2s_p : H2s transport via diffusion (extracellular to periplasm)
1403 : H2tex : h2_e : h2_p : Hydrogen transport via diffusion (extracellular to periplasm)
1404 : FECRMUtex : fecrm_un_p|h_p : fecrm_un_e|h_c : Ferrichrome (minus Fe) secretion (to extracellular)
1405 : H2tpp : h2_p : h2_c : Hydrogen transport diffusion (periplasm)
1406 : FECRMUtpp : fecrm_un_c|h_p : fecrm_un_p|h_c : Ferrichrome (minus Fe) secretion (to periplasm)
1407 : HACD1 : aacoa_c|h_c|nadh_c : 3hbcoa_c|nad_c : 3-hydroxyacyl-CoA dehydrogenase (acetoacetyl-CoA)
1408 : HACD2 : 3ohcoa_c|h_c|nadh_c : 3hhcoa_c|nad_c : 3-hydroxyacyl-CoA dehydrogenase (3-oxohexanoyl-CoA)
1409 : HACD3 : 3oocoa_c|h_c|nadh_c : 3hocoa_c|nad_c : 3-hydroxyacyl-CoA dehydrogenase (3-oxooctanoyl-CoA)
1410 : HACD4 : 3odcoa_c|h_c|nadh_c : 3hdcoa_c|nad_c : 3-hydroxyacyl-CoA dehydrogenase (3-oxodecanoyl-CoA)
1411 : HACD5 : 3oddcoa_c|h_c|nadh_c : 3hddcoa_c|nad_c : 3-hydroxyacyl-CoA dehydrogenase (3-oxododecanoyl-CoA)
1412 : HACD6 : 3otdcoa_c|h_c|nadh_c : 3htdcoa_c|nad_c : 3-hydroxyacyl-CoA dehydrogenase (3-oxotetradecanoyl-CoA)
1413 : GLYOX : h2o_c|lgt__S_c : gthrd_c|h_c|lac__D_c : Hydroxyacylglutathione hydrolase
1414 : GLYOX3 : h2o_c|mthgxl_c : h_c|lac__D_c : Glyoxalase III
1415 : GLYTRS : atp_c|gly_c|trnagly_c : amp_c|glytrna_c|ppi_c : Glycyl-tRNA synthetase
1416 : GLYt2pp_copy1 : gly_p|h_p : gly_c|h_c : Glycine transport in via proton symport (periplasm)
1417 : GLYt2pp_copy2 : gly_p|h_p : gly_c|h_c : Glycine transport in via proton symport (periplasm)
1418 : HACD7 : 3ohdcoa_c|h_c|nadh_c : 3hhdcoa_c|nad_c : 3-hydroxyacyl-CoA dehydrogenase (3-oxohexadecanoyl-CoA)
1419 : HACD8 : 3ohodcoa_c|h_c|nadh_c : 3hodcoa_c|nad_c : 3-hydroxyacyl-CoA dehydrogenase (3-oxooctadecanoyl-CoA), peroxisomal
1420 : HADPCOADH3 : 3hadpcoa_c|nad_c : h_c|nadh_c|oxadpcoa_c : 3-hydroxyadipyl-CoA dehydrogenase (NAD+)
1421 : HBZOPT : 4hbz_c|octdp_c : 3ophb_c|ppi_c : Hydroxybenzoate octaprenyltransferase
1422 : HCINNMt2rpp : 3hcinnm_p|h_p : 3hcinnm_c|h_c : 3-hydroxycinnamic acid transport via proton symport, reversible (periplasm)
1423 : FECRMabcpp : atp_c|fecrm_p|h2o_c : adp_c|fecrm_c|h_c|pi_c : Ferrichrome transport via ABC system (periplasm)
1424 : HCINNMtex : 3hcinnm_e : 3hcinnm_p : 3-hydroxycinnamic acid transport via diffusion (extracellular to periplasm)
1425 : HCO3E : co2_c|h2o_c : h_c|hco3_c : HCO3 equilibration reaction
1426 : HCYSMT : amet_c|hcys__L_c : ahcys_c|h_c|met__L_c : Homocysteine S-methyltransferase
1427 : GLYt4pp : gly_p|na1_p : gly_c|na1_c : Glycine transport in via sodium symport (periplasm)
1428 : GLYtex : gly_e : gly_p : Glycine transport via diffusion (extracellular to periplasm)
1429 : GMAND : gdpmann_c : gdpddman_c|h2o_c : GDP-D-mannose dehydratase
1430 : HCYSMT2 : hcys__L_c|mmet_c : h_c|met__L_c : Homocysteine Methyltransferase
1431 : GMHEPAT : atp_c|gmhep1p_c|h_c : adphep_DD_c|ppi_c : D-glycero-D-manno-hepose 1-phosphate adenyltransferase
1432 : FECRMexs : fe3_e|fecrm_un_e : fecrm_e : Ferrichrome Fe(III)-loading reaction (spontaneous)
1433 : GMHEPK : atp_c|gmhep7p_c : adp_c|gmhep17bp_c|h_c : D-glycero-D-manno-heptose 7-phosphate kinase
1434 : HDCAtexi : hdca_e : hdca_p : Hexadecanoate transport via facilitated irreversible diffusion (extracellular to periplasm)
1435 : HDCEAtexi : hdcea_e : hdcea_p : Hexadecenoate transport via facilitated irreversible diffusion (extracellular to periplasm)
1436 : HEMEOS : frdp_c|h2o_c|pheme_c : hemeO_c|ppi_c : Heme O synthase
1437 : HEPK1 : atp_c|hhlipa_c : adp_c|h_c|phhlipa_c : LPS heptose kinase I (LPS core synthesis)
1438 : GMHEPPA : gmhep17bp_c|h2o_c : gmhep1p_c|pi_c : D-glycero-D-manno-heptose 1,7-bisphosphate phosphatase
1439 : GMPR : gmp_c|h_c|nadph_c : imp_c|nadp_c|nh4_c : GMP reductase
1440 : HEPK2 : atp_c|hphhlipa_c : adp_c|h_c|phphhlipa_c : LPS heptose kinase II (LPS core synthesis)
1441 : HEPT1 : adphep_LD_c|lipa_c : adp_c|h_c|hlipa_c : Heptosyltransferase I (LPS core synthesis)
1442 : FECRMtonex : fecrm_e|h_p : fecrm_p|h_c : Ferrichrome transport via ton system (extracellular)
1443 : GMPS2 : atp_c|gln__L_c|h2o_c|xmp_c : amp_c|glu__L_c|gmp_c|h_c|ppi_c : GMP synthase
1444 : FEENTERR1 : fadh2_c|feenter_c : enter_c|fad_c|fe2_c|h_c : Fe-enterobactin reduction (Fe(III)-unloading)
1445 : GMPtex : gmp_e : gmp_p : GMP transport via diffusion (extracellular to periplasm)
1446 : GND : 6pgc_c|nadp_c : co2_c|nadph_c|ru5p__D_c : Phosphogluconate dehydrogenase
1447 : GNK : atp_c|glcn_c : 6pgc_c|adp_c|h_c : Gluconokinase
1448 : HEPT2 : adphep_LD_c|hlipa_c : adp_c|h_c|hhlipa_c : Heptosyltransferase II (LPS core synthesis)
1449 : HEPT3 : adphep_LD_c|phhlipa_c : adp_c|h_c|hphhlipa_c : Heptosyltransferase III (LPS core synthesis)
1450 : HEPT4 : adphep_LD_c|gggagicolipa_c : adp_c|colipa_c|h_c : Heptosyltransferase IV (LPS core synthesis)
1451 : HETZK : 4mhetz_c|atp_c : 4mpetz_c|adp_c|h_c : Hydroxyethylthiazole kinase
1452 : HEX1 : atp_c|glc__D_c : adp_c|g6p_c|h_c : Hexokinase (D-glucose:ATP)
1453 : HEX4 : atp_c|man_c : adp_c|h_c|man6p_c : Hexokinase (D-mannose:ATP)
1454 : HEX7 : atp_c|fru_c : adp_c|f6p_c|h_c : Hexokinase (D-fructose:ATP)
1455 : GOFUCR : gdpofuc_c|h_c|nadph_c : gdpfuc_c|nadp_c : GDP-4-oxo-L-fucose reductase
1456 : GP4GH : gp4g_c|h2o_c : gdp_c|h_c : Gp4G hydrolase
1457 : GPDDA1 : g3pc_c|h2o_c : chol_c|glyc3p_c|h_c : Glycerophosphodiester phosphodiesterase (Glycerophosphocholine)
1458 : HEXt2rpp : h_p|hxa_p : h_c|hxa_c : Hexanoate transport via proton symport, reversible (periplasm)
1459 : FEENTERR2 : feenter_c|fmnh2_c : enter_c|fe2_c|fmn_c|h_c : Fe-enterobactin reduction (Fe(III)-unloading)
1460 : GPDDA1pp : g3pc_p|h2o_p : chol_p|glyc3p_p|h_p : Glycerophosphodiester phosphodiesterase (Glycerophosphocholine)
1461 : GPDDA2 : g3pe_c|h2o_c : etha_c|glyc3p_c|h_c : Glycerophosphodiester phosphodiesterase (Glycerophosphoethanolamine)
1462 : FEENTERR3 : feenter_c|rbflvrd_c : enter_c|fe2_c|h_c|ribflv_c : Fe-enterobactin reduction (Fe(III)-unloading)
1463 : GPDDA2pp : g3pe_p|h2o_p : etha_p|glyc3p_p|h_p : Glycerophosphodiester phosphodiesterase (Glycerophosphoethanolamine)
1464 : HG2abcpp : atp_c|h2o_c|hg2_c : adp_c|h_c|hg2_p|pi_c : Mercury (Hg+2) ABC transporter (periplasm)
1465 : HG2t3pp : h_p|hg2_c : h_c|hg2_p : Mercury (Hg+2) transport out via proton antiport (periplasm)
1466 : FEENTERabcpp : atp_c|feenter_p|h2o_c : adp_c|feenter_c|h_c|pi_c : Fe-enterobactin transport via ABC system (periplasm)
1467 : HG2tex : hg2_e : hg2_p : Mercury (Hg+2) transport via diffusion (extracellular to periplasm)
1468 : GPDDA3 : g3ps_c|h2o_c : glyc3p_c|h_c|ser__L_c : Glycerophosphodiester phosphodiesterase (Glycerophosphoserine)
1469 : GPDDA3pp : g3ps_p|h2o_p : glyc3p_p|h_p|ser__L_p : Glycerophosphodiester phosphodiesterase (Glycerophosphoserine)
1470 : HISTD : h2o_c|histd_c|nad_c : h_c|his__L_c|nadh_c : Histidinol dehydrogenase
1471 : FEENTERexs : enter_e|fe3_e : feenter_e : Enterobactin Fe(III) binding (spontaneous)
1472 : HISTP : h2o_c|hisp_c : histd_c|pi_c : Histidinol-phosphatase
1473 : HISTRS : atp_c|his__L_c|trnahis_c : amp_c|histrna_c|ppi_c : Histidyl-tRNA synthetase
1474 : GPDDA4 : g3pg_c|h2o_c : glyc3p_c|glyc_c|h_c : Glycerophosphodiester phosphodiesterase (Glycerophosphoglycerol)
1475 : HISabcpp : atp_c|h2o_c|his__L_p : adp_c|h_c|his__L_c|pi_c : L-histidine transport via ABC system (periplasm)
1476 : FEENTERtex : enter_p|h_p : enter_e|h_c : Enterochelin transport (secretion periplasm)
1477 : GPDDA4pp : g3pg_p|h2o_p : glyc3p_p|glyc_p|h_p : Glycerophosphodiester phosphodiesterase (Glycerophosphoglycerol)
1478 : FEENTERtonex : feenter_e|h_p : feenter_p|h_c : Fe-enterobactin transport via ton system (extracellular)
1479 : GPDDA5 : g3pi_c|h2o_c : glyc3p_c|h_c|inost_c : Glycerophosphodiester phosphodiesterase (Glycerophosphoinositol)
1480 : GPDDA5pp : g3pi_p|h2o_p : glyc3p_p|h_p|inost_p : Glycerophosphodiester phosphodiesterase (Glycerophosphoinositol)
1481 : HISt2rpp : h_p|his__L_p : h_c|his__L_c : L-histidine reversible transport via proton symport (periplasm)
1482 : HIStex : his__L_e : his__L_p : L-histidine transport via diffusion (extracellular to periplasm)
1483 : HKNDDH : h2o_c|hkndd_c : h_c|op4en_c|succ_c : 2-hydroxy-6-ketonona-2,4-dienedioic acid hydrolase
1484 : HKNTDH : h2o_c|hkntd_c : fum_c|h_c|op4en_c : 2-hydroxy-6-ketononotrienedioate hydrolase
1485 : HMBS : h2o_c|ppbng_c : hmbil_c|nh4_c : Hydroxymethylbilane synthase
1486 : HMPK1 : 4ahmmp_c|atp_c : 4ampm_c|adp_c|h_c : Hydroxymethylpyrimidine kinase (ATP)
1487 : HOMt2pp : h_p|hom__L_c : h_c|hom__L_p : L-homoserineserine efflux via proton symport
1488 : GRTT : grdp_c|ipdp_c : frdp_c|ppi_c : Geranyltranstransferase
1489 : GRXR : grxox_c|gthrd_c : grxrd_c|gthox_c : Glutaredoxin reductase
1490 : FEENTERtpp : enter_c|h_p : enter_p|h_c : Enterochelin transport (secretion)
1491 : GSNK : atp_c|gsn_c : adp_c|gmp_c|h_c : Guanosine kinase
1492 : HOMtex : hom__L_e : hom__L_p : L-homoserine transport via diffusion (extracellular to periplasm)
1493 : GSNt2pp : gsn_p|h_p : gsn_c|h_c : Guanosine transport in via proton symport (periplasm)
1494 : FEOXAMR1 : fadh2_c|feoxam_c : fad_c|fe2_c|feoxam_un_c|h_c : Ferroxamine reductase
1495 : GSNtex : gsn_e : gsn_p : Guanosine transport via diffusion (extracellular to periplasm)
1496 : FEOXAMR2 : feoxam_c|fmnh2_c : fe2_c|feoxam_un_c|fmn_c|h_c : Ferroxamine reductase
1497 : FEOXAMR3 : feoxam_c|rbflvrd_c : fe2_c|feoxam_un_c|h_c|ribflv_c : Ferroxamine reductase
1498 : GSPMDA : gtspmd_c|h2o_c : gthrd_c|spmd_c : Glutathionylspermidine amidase
1499 : FEOXAMUtex : feoxam_un_p|h_p : feoxam_un_e|h_c : Ferroxamine (minus Fe3) secretion (to extracellular)
1500 : GSPMDS : atp_c|gthrd_c|spmd_c : adp_c|gtspmd_c|h_c|pi_c : Glutathionylspermidine synthetase
1501 : FEOXAMUtpp : feoxam_un_c|h_p : feoxam_un_p|h_c : Ferroxamine (minus Fe3) secretion (to periplasm)
1502 : GTHOXtex : gthox_e : gthox_p : Glutathione (ox) transport via diffusion (extracellular to periplasm)
1503 : HOPNTAL : 4h2opntn_c : acald_c|pyr_c : 4-hydroxy-2-oxopentanoate aldolase
1504 : GTHOr : gthox_c|h_c|nadph_c : gthrd_c|nadp_c : Glutathione oxidoreductase
1505 : FEOXAMabcpp : atp_c|feoxam_p|h2o_c : adp_c|feoxam_c|h_c|pi_c : Ferroxamine transport via ABC system (periplasm)
1506 : GTHPi : gthrd_c|h2o2_c : gthox_c|h2o_c : Glutathione peridoxase
1507 : HPPK2 : 6hmhpt_c|atp_c : 6hmhptpp_c|amp_c|h_c : 6-hydroxymethyl-dihydropterin pyrophosphokinase
1508 : GTHRDHpp : gthrd_p|h2o_p : cgly_p|glu__L_p : Glutathione hydralase (periplasmic)
1509 : FEOXAMexs : fe3_e|feoxam_un_e : feoxam_e : Ferroxamine Fe3-loading reaction (spontaneous)
1510 : GTHRDabc2pp : atp_c|gthrd_c|h2o_c : adp_c|gthrd_p|h_c|pi_c : Glutathione export via ABC system (cytoplasm to periplasm)
1511 : HPPPNDO : dhpppn_c|o2_c : h_c|hkndd_c : 2,3-dihydroxypheylpropionate 1,2-dioxygenase
1512 : HPPPNt2rpp : 3hpppn_p|h_p : 3hpppn_c|h_c : 3-(3-hydroxyphenyl)propionate transport via proton symport, reversible (periplasm)
1513 : FEOXAMtonex : feoxam_e|h_p : feoxam_p|h_c : Ferroxamine transport via ton system (extracellular)
1514 : HPPPNtex : 3hpppn_e : 3hpppn_p : 3-(3-hydroxyphenyl)propionate transport via diffusion (extracellular to periplasm)
1515 : HPYRI : hpyr_c : 2h3oppan_c : Hydroxypyruvate isomerase
1516 : HPYRRx : h_c|hpyr_c|nadh_c : glyc__R_c|nad_c : Hydroxypyruvate reductase (NADH)
1517 : HPYRRy : h_c|hpyr_c|nadph_c : glyc__R_c|nadp_c : Hydroxypyruvate reductase (NADPH)
1518 : HSDy : hom__L_c|nadp_c : aspsa_c|h_c|nadph_c : Homoserine dehydrogenase (NADPH)
1519 : GTHRDabcpp : atp_c|gthrd_p|h2o_c : adp_c|gthrd_c|h_c|pi_c : Reduced glutathione via ABC system (periplasm)
1520 : GTHRDtex : gthrd_e : gthrd_p : Glutathione transport via diffusion (extracellular to periplasm)
1521 : GTHS : atp_c|glucys_c|gly_c : adp_c|gthrd_c|h_c|pi_c : Glutathione synthetase
1522 : GTPCI : gtp_c|h2o_c : ahdt_c|for_c|h_c : GTP cyclohydrolase I
1523 : GTPCII2 : gtp_c|h2o_c : 25drapp_c|for_c|h_c|ppi_c : GTP cyclohydrolase II (25drapp)
1524 : FEROpp : fe2_p|h_p|o2_p : fe3_p|h2o_p : Ferroxidase
1525 : HSK : atp_c|hom__L_c : adp_c|h_c|phom_c : Homoserine kinase
1526 : HSST : hom__L_c|succoa_c : coa_c|suchms_c : Homoserine O-succinyltransferase
1527 : INStex : ins_e : ins_p : Inosine transport via diffusion (extracellular to periplasm)
1528 : FESD1s : 4fe4s_c|h2o2_c|h_c : 3fe4s_c|fe3_c|h2o_c : Iron-sulfur cluster damage (peroxide, spontaneous)
1529 : IPDDI : ipdp_c : dmpp_c : Isopentenyl-diphosphate D-isomerase
1530 : IPDPS : h2mb4p_c|h_c|nadh_c : h2o_c|ipdp_c|nad_c : 1-hydroxy-2-methyl-2-(E)-butenyl 4-diphosphate reductase (ipdp)
1531 : HSTPT : glu__L_c|imacp_c : akg_c|hisp_c : Histidinol-phosphate transaminase
1532 : HXAND : h2o_c|hxan_c|nad_c : h_c|nadh_c|xan_c : Hypoxanthine dehydrogenase
1533 : HXAtex : hxa_e : hxa_p : Hexanoate transport via diffusion (extracellular to periplasm)
1534 : IPMD : 3c2hmp_c|nad_c : 3c4mop_c|h_c|nadh_c : 3-isopropylmalate dehydrogenase
1535 : FESD2s : 4fe4s_c|h_c|no_c : 3fe4s_c|fe3_c|h2o_c|n2o_c : Iron-sulfur cluster damage (nitrous oxide, spontaneous)
1536 : IPPMIa : 3c2hmp_c : 2ippm_c|h2o_c : 3-isopropylmalate dehydratase
1537 : FESR : 3fe4s_c|fe2_c : 4fe4s_c : Iron-sulfur cluster repair
1538 : IPPMIb : 2ippm_c|h2o_c : 3c3hmp_c : 2-isopropylmalate hydratase
1539 : HXCT : accoa_c|hxa_c : ac_c|hxcoa_c : Acetyl-CoA:hexanoate-CoA transferase
1540 : LIPAabctex : atp_c|h2o_c|lipa_p : adp_c|h_c|lipa_e|pi_c : Lipid A transport via ABC system (periplasm to extracellular)
1541 : HXPRT : hxan_c|prpp_c : imp_c|ppi_c : Hypoxanthine phosphoribosyltransferase (Hypoxanthine)
1542 : HYD1pp : h2_c|h_c|q8_c : h_p|q8h2_c : Hydrogenase (ubiquinone-8: 2 protons) (periplasm)
1543 : IPPS : 3mob_c|accoa_c|h2o_c : 3c3hmp_c|coa_c|h_c : 2-isopropylmalate synthase
1544 : ISETACabcpp : atp_c|h2o_c|isetac_p : adp_c|h_c|isetac_c|pi_c : Isethionate transport via ABC system (periplasm)
1545 : ISETACtex : isetac_e : isetac_p : Isethionate transport via diffusion (extracellular to periplasm)
1546 : K2L4Aabcpp : atp_c|h2o_c|kdo2lipid4_c : adp_c|h_c|kdo2lipid4_p|pi_c : KDO(2)-lipid IV A transport via ABC system (periplasm)
1547 : K2L4Aabctex : atp_c|h2o_c|kdo2lipid4_p : adp_c|h_c|kdo2lipid4_e|pi_c : KDO(2)-lipid IV A transport via ABC system (periplasm to extracellular)
1548 : KARA1 : 23dhmb_c|nadp_c : alac__S_c|h_c|nadph_c : Ketol-acid reductoisomerase (2,3-dihydroxy-3-methylbutanoate)
1549 : HYD2pp : h2_c|h_c|mqn8_c : h_p|mql8_c : Hydrogenase (menaquinone8: 2 protons) (periplasm)
1550 : HYD3pp : 2dmmq8_c|h2_c|h_c : 2dmmql8_c|h_p : Hydrogenase (Demethylmenaquinone-8: 2 protons) (periplasm)
1551 : LIPOCT : h_c|ocACP_c : ACP_c|octapb_c : Lipoyl(octanoyl) transferase
1552 : HYPOE : h2o_c|pyam5p_c : pi_c|pydam_c : Hypothetical enyme
1553 : KARA2 : 2ahbut_c|h_c|nadph_c : 23dhmp_c|nadp_c : Ketol-acid reductoisomerase (2-Acetolactate)
1554 : KAS14 : acACP_c|h_c|malACP_c : ACP_c|actACP_c|co2_c : Beta-ketoacyl-ACP synthase
1555 : KAS15 : accoa_c|h_c|malACP_c : actACP_c|co2_c|coa_c : Beta-ketoacyl-ACP synthase (2)
1556 : LIPOS : 4fe4s_c|amet_c|h_c|nad_c|octapb_c : 2fe2s_c|dad_5_c|fe2_c|lipopb_c|met__L_c|nadh_c : Lipoate synthase
1557 : KDOCT2 : ctp_c|kdo_c : ckdo_c|ppi_c : 3-deoxy-manno-octulosonate cytidylyltransferase
1558 : KDOPP : h2o_c|kdo8p_c : kdo_c|pi_c : 3-deoxy-manno-octulosonate-8-phosphatase
1559 : HYXNtex : hxan_e : hxan_p : Hypoxanthine transport via diffusion (extracellular to periplasm)
1560 : HYXNtpp : hxan_p : hxan_c : Hypoxanthine transport (periplasm)
1561 : Htex : h_e : h_p : Proton transport via diffusion (extracellular to periplasm)
1562 : KDOPS : ara5p_c|h2o_c|pep_c : kdo8p_c|pi_c : 3-deoxy -D-manno-octulosonic -acid 8-phosphate synthase
1563 : LIPOt2pp : h_p|lipoate_p : h_c|lipoate_c : Lipoate transport via proton symport (periplasm)
1564 : KG6PDC : 3dhgulnp_c|h_c : co2_c|xu5p__L_c : 3-keto-L-gulonate 6-phosphate decarboxylase
1565 : Kabcpp : atp_c|h2o_c|k_p : adp_c|h_c|k_c|pi_c : Potassium ABC transporter (periplasm)
1566 : Kt2pp : h_p|k_p : h_c|k_c : Potassium transport in via proton symport (periplasm)
1567 : Kt3pp : h_p|k_c : h_c|k_p : Potassium transport out via proton antiport (periplasm)
1568 : Ktex : k_e : k_p : Potassium transport via diffusion (extracellular to periplasm)
1569 : L_LACD2 : lac__L_c|q8_c : pyr_c|q8h2_c : L-Lactate dehydrogenase (ubiquinone)
1570 : I2FE2SR : 2fe1s_c|iscssh_c|iscu_c : h_c|iscs_c|iscu_2fe2s_c : ISC [2Fe-2S] regeneration
1571 : I2FE2SS : fadh2_c|fe2_c|iscssh_c|iscu_c : fad_c|h_c|iscs_c|iscu_2fe2s_c : ISC [2Fe-2S] Synthesis
1572 : I2FE2SS2 : fadh2_c|fe2_c|iscssh_c|iscu_2fe2s_c : fad_c|h_c|iscs_c|iscu_2fe2s2_c : ISC [2Fe-2S] Synthesis II
1573 : I2FE2ST : h_c|iscu_2fe2s_c : 2fe2s_c|iscu_c : ISC [2Fe-2S] Transfer
1574 : I4FE4SR : fadh2_c|h_c|iscu_2fe2s2_c : fad_c|iscu_4fe4s_c : ISC [4Fe-4S] Reduction
1575 : I4FE4ST : h_c|iscu_4fe4s_c : 4fe4s_c|iscu_c : ISC [4Fe-4S] Transfer
1576 : ICDHyr : icit_c|nadp_c : akg_c|co2_c|nadph_c : Isocitrate dehydrogenase (NADP)
1577 : ICHORS_copy1 : chor_c : ichor_c : Isochorismate synthase
1578 : ICHORS_copy2 : chor_c : ichor_c : Isochorismate synthase
1579 : ICHORT : h2o_c|ichor_c : 23ddhb_c|pyr_c : Isochorismatase
1580 : ICL : icit_c : glx_c|succ_c : Isocitrate lyase
1581 : ICYSDS : cys__L_c|iscs_c : ala__L_c|iscssh_c : ISC Cysteine desulfuration
1582 : IDOND : 5dglcn_c|h_c|nadh_c : idon__L_c|nad_c : L-idonate 5-dehydrogenase
1583 : IDOND2 : 5dglcn_c|h_c|nadph_c : idon__L_c|nadp_c : L-indonate 5-dehydrogenase (NADP)
1584 : IDONt2rpp : h_p|idon__L_p : h_c|idon__L_c : L-idonate transport via proton symport, reversible (periplasm)
1585 : L_LACD3 : lac__L_c|mqn8_c : mql8_c|pyr_c : L-Lactate dehydrogenase (menaquinone)
1586 : L_LACt2rpp : h_p|lac__L_p : h_c|lac__L_c : L-lactate reversible transport via proton symport (periplasm)
1587 : L_LACtex : lac__L_e : lac__L_p : L-lactate transport via diffusion (extracellular to periplasm)
1588 : LA4NTpp : colipa_p|uLa4n_p : acolipa_p|udcpp_p : 4-amino-4-deoxy-L-arabinotransferase (LPS lipid A modification, periplasmic face of membrane))
1589 : LACZ : h2o_c|lcts_c : gal_c|glc__D_c : B-galactosidase
1590 : LACZpp : h2o_p|lcts_p : gal_p|glc__D_p : B-galactosidase
1591 : LADGMDH : LalaDgluMdap_c|h2o_c : 26dap__M_c|LalaDglu_c : L-alanyl-gamma-D-glutamyl-meso-diaminopimelate hydrolase
1592 : LALADGLUtex : LalaDglu_e : LalaDglu_p : L-alanyl-D-glutamate transport via diffusion (extracellular to periplasm)
1593 : IDONtex : idon__L_e : idon__L_p : L-idonate transport via diffusion (extracellular to periplasm)
1594 : IG3PS : gln__L_c|prlp_c : aicar_c|eig3p_c|glu__L_c|h_c : Imidazole-glycerol-3-phosphate synthase
1595 : LALADGLUtpp : LalaDglu_p|h_p : LalaDglu_c|h_c : L-alanyl-D-glutamate transport in via proton symport (periplasm)
1596 : LIPOtex : lipoate_e : lipoate_p : Lipoate transport via diffusion (extracellular to periplasm)
1597 : LALALGLUtex : LalaLglu_e : LalaLglu_p : L-alanyl-L-glutamate transport via diffusion (extracellular to periplasm)
1598 : LALALGLUtpp : LalaLglu_p|h_p : LalaLglu_c|h_c : L-alanyl-L-glutamate transport in via proton symport (periplasm)
1599 : IGPDH : eig3p_c : h2o_c|imacp_c : Imidazoleglycerol-phosphate dehydratase
1600 : IGPS : 2cpr5p_c|h_c : 3ig3p_c|co2_c|h2o_c : Indole-3-glycerol-phosphate synthase
1601 : LPADSS : lipidX_c|u23ga_c : h_c|lipidAds_c|udp_c : Lipid A disaccaride synthase
1602 : ILETA : akg_c|ile__L_c : 3mop_c|glu__L_c : Isoleucine transaminase
1603 : ILETRS : atp_c|ile__L_c|trnaile_c : amp_c|iletrna_c|ppi_c : Isoleucyl-tRNA synthetase
1604 : ILEabcpp : atp_c|h2o_c|ile__L_p : adp_c|h_c|ile__L_c|pi_c : L-isoleucine transport via ABC system (periplasm)
1605 : ILEt2rpp : h_p|ile__L_p : h_c|ile__L_c : L-isoleucine reversible transport via proton symport (periplasm)
1606 : ILEtex : ile__L_e : ile__L_p : L-isoleucine transport via diffusion (extracellular to periplasm)
1607 : IMPC : h2o_c|imp_c : fprica_c : IMP cyclohydrolase
1608 : LALDO2x : h_c|mthgxl_c|nadh_c : lald__D_c|nad_c : D-Lactaldehyde:NAD+ 1-oxidoreductase
1609 : LALDO3 : h_c|mthgxl_c|nadph_c : lald__L_c|nadp_c : L-Lactaldehyde:NADP+ 1-oxidoreductase
1610 : LALGP : LalaLglu_c|h2o_c : ala__L_c|glu__L_c : L-alanyl-gamma-L-glutamate peptidase
1611 : LCADi : h2o_c|lald__L_c|nad_c : h_c|lac__L_c|nadh_c : Lactaldehyde dehydrogenase
1612 : LCARR : h_c|lald__D_c|nadh_c : 12ppd__R_c|nad_c : Lacaldehyde reductase (R-propane-1,2-diol forming)
1613 : LCARS : h_c|lald__L_c|nadh_c : 12ppd__S_c|nad_c : Lacaldehyde reductase (S-propane-1,2-diol forming)
1614 : IMPD : h2o_c|imp_c|nad_c : h_c|nadh_c|xmp_c : IMP dehydrogenase
1615 : IMPtex : imp_e : imp_p : IMP transport via diffusion (extracellular to periplasm)
1616 : INDOLEt2pp : h_c|indole_c : h_p|indole_p : Indole transport via proton symport, irreversible (periplasm)
1617 : INDOLEt2rpp : h_p|indole_p : h_c|indole_c : Indole transport via proton symport, reversible (periplasm)
1618 : INDOLEtex : indole_e : indole_p : Indole transport via diffusion (extracellular to periplasm)
1619 : INOSTt4pp : inost_p|na1_p : inost_c|na1_c : Na+/myo-inositol symporter (periplasm)
1620 : INSH : h2o_c|ins_c : hxan_c|rib__D_c : Inosine hydrolase
1621 : INSK : atp_c|ins_c : adp_c|h_c|imp_c : Insosine kinase
1622 : INSTtex : inost_e : inost_p : Inositol transport via diffusion (extracellular to periplasm)
1623 : LCTSt3ipp : h_p|lcts_c : h_c|lcts_p : Lactose transport via proton aniport (periplasm)
1624 : LCTStex : lcts_e : lcts_p : Lactose transport via diffusion (extracellular to periplasm)
1625 : LCTStpp : h_p|lcts_p : h_c|lcts_c : Lactose transport via proton symport (periplasm)
1626 : INSt2pp_copy1 : h_p|ins_p : h_c|ins_c : Inosine transport in via proton symport (periplasm)
1627 : LDH_D : lac__D_c|nad_c : h_c|nadh_c|pyr_c : D-lactate dehydrogenase
1628 : LPLIPAL1A120pp : 1ddecg3p_p|h2o_p : ddca_p|glyc3p_p|h_p : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C12:0) (periplasm)
1629 : LDH_D2 : lac__D_c|q8_c : pyr_c|q8h2_c : D-lactate dehydrogenase
1630 : LEUTAi : 4mop_c|glu__L_c : akg_c|leu__L_c : Leucine transaminase (irreversible)
1631 : LEUTRS : atp_c|leu__L_c|trnaleu_c : amp_c|leutrna_c|ppi_c : Leucyl-tRNA synthetase
1632 : INSt2pp_copy2 : h_p|ins_p : h_c|ins_c : Inosine transport in via proton symport (periplasm)
1633 : LEUabcpp : atp_c|h2o_c|leu__L_p : adp_c|h_c|leu__L_c|pi_c : L-leucine transport via ABC system (periplasm)
1634 : LPLIPAL1A140pp : 1tdecg3p_p|h2o_p : glyc3p_p|h_p|ttdca_p : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C14:0) (periplasm)
1635 : LEUt2rpp : h_p|leu__L_p : h_c|leu__L_c : L-leucine reversible transport via proton symport (periplasm)
1636 : LEUtex : leu__L_e : leu__L_p : L-leucine transport via diffusion (extracellular to periplasm)
1637 : LYStex : lys__L_e : lys__L_p : L-lysine transport via diffusion (extracellular to periplasm)
1638 : LYXI : lyx__L_c : xylu__L_c : Lyxose isomerase
1639 : LGTHL : gthrd_c|mthgxl_c : lgt__S_c : Lactoylglutathione lyase
1640 : LPLIPAL1A141pp : 1tdec7eg3p_p|h2o_p : glyc3p_p|h_p|ttdcea_p : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C14:1) (periplasm)
1641 : LIPACabcpp : atp_c|h2o_c|lipa_cold_c : adp_c|h_c|lipa_cold_p|pi_c : Lipid (cold) A transport via ABC system (periplasm)
1642 : LIPAHT2ex : colipa_e|h_e|hdca_e : h2o_e|hacolipa_e : Core oligosaccharide lipid A:hexadecanoate transferase (n-C16:0) (extracellular membrane)
1643 : LIPAHTex : h_e|hdca_e|lipa_e : h2o_e|halipa_e : Lipid A:hexadecanoate transferase (n-C16:0) (extracellular membrane)
1644 : LIPAMPL : lipoamp_c : amp_c|lipopb_c : Lipoyl-adenylate protein ligase
1645 : LIPATPT : atp_c|lipoate_c : lipoamp_c|ppi_c : Lipoate-ATP adenylate transferase
1646 : LIPAabcpp : atp_c|h2o_c|lipa_c : adp_c|h_c|lipa_p|pi_c : Lipid A transport via ABC system (periplasm)
1647 : LYXt2pp : h_p|lyx__L_p : h_c|lyx__L_c : L-Lyxose transport via proton symport (periplasm)
1648 : LYXtex : lyx__L_e : lyx__L_p : L-Lyxose transport via diffusion (extracellular to periplasm)
1649 : M1PD : mnl1p_c|nad_c : f6p_c|h_c|nadh_c : Mannitol-1-phosphate 5-dehydrogenase
1650 : MACPD : h_c|malACP_c : acACP_c|co2_c : Malonyl-ACP decarboxylase
1651 : MALCOAMT : amet_c|malcoa_c : ahcys_c|malcoame_c : Malonyl-CoA methyltransferase
1652 : MALDDH : mal__D_c|nad_c : co2_c|nadh_c|pyr_c : Malate decarboxylating oxidoreductase (decarboxylating)
1653 : MALDt2_2pp : h_p|mal__D_p : h_c|mal__D_c : D-Malate transport via proton symport (2 H) (periplasm)
1654 : LPLIPAL1A160pp : 1hdecg3p_p|h2o_p : glyc3p_p|h_p|hdca_p : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C16:0) (periplasm)
1655 : MALDtex : mal__D_e : mal__D_p : D-Malate transport via diffusion (extracellular to periplasm)
1656 : MALS : accoa_c|glx_c|h2o_c : coa_c|h_c|mal__L_c : Malate synthase
1657 : MALTATr : accoa_c|malt_c : acmalt_c|coa_c : Maltose O-acetyltransferase
1658 : MELIBt2pp : h_p|melib_p : h_c|melib_c : Melibiose transport in via symport (periplasm)
1659 : LPLIPAL1A161pp : 1hdec9eg3p_p|h2o_p : glyc3p_p|h_p|hdcea_p : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C16:1) (periplasm)
1660 : MELIBt3ipp : h_p|melib_c : h_c|melib_p : Melibiose transport in via antiport (periplasm)
1661 : MELIBtex : melib_e : melib_p : Melibiose transport via diffusion (extracellular to periplasm)
1662 : MALTHXabcpp : atp_c|h2o_c|malthx_p : adp_c|h_c|malthx_c|pi_c : Maltohexaose transport via ABC system (periplasm)
1663 : MALTHXtexi : malthx_e : malthx_p : Maltohexaose transport via diffusion (extracellular to periplasm) irreversible
1664 : MALTPTabcpp : atp_c|h2o_c|maltpt_p : adp_c|h_c|maltpt_c|pi_c : Maltopentaose transport via ABC system (periplasm)
1665 : LPLIPAL1A180pp : 1odecg3p_p|h2o_p : glyc3p_p|h_p|ocdca_p : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C18:0) (periplasm)
1666 : MALTPTtexi : maltpt_e : maltpt_p : MaltopentaoseMaltotriose transport via diffusion (extracellular to periplasm) irreversible
1667 : MEOHtex : meoh_e : meoh_p : Methanol transport via diffusion (extracellular to periplasm)
1668 : MEOHtrpp : meoh_p : meoh_c : Methanol reversible transport via diffusion (periplasm)
1669 : MEPCT : 2me4p_c|ctp_c|h_c : 4c2me_c|ppi_c : 2-C-methyl-D-erythritol 4-phosphate cytidylyltransferase
1670 : MALTTRabcpp : atp_c|h2o_c|malttr_p : adp_c|h_c|malttr_c|pi_c : Maltotriose transport via ABC system (periplasm)
1671 : MALTTRtexi : malttr_e : malttr_p : Maltotriose transport via diffusion (extracellular to periplasm) irreversible
1672 : LPLIPAL1A181pp : 1odec11eg3p_p|h2o_p : glyc3p_p|h_p|ocdcea_p : Lysophospholipase L1 (2-acylglycerophosphotidate, n-C18:1) (periplasm)
1673 : MALTTTRabcpp : atp_c|h2o_c|maltttr_p : adp_c|h_c|maltttr_c|pi_c : Maltotetraose transport via ABC system (periplasm)
1674 : MALTTTRtexi : maltttr_e : maltttr_p : MaltotetraoseMaltotriose transport via diffusion (extracellular to periplasm) irreversible
1675 : MALTabcpp : atp_c|h2o_c|malt_p : adp_c|h_c|malt_c|pi_c : Maltose transport via ABC system (periplasm)
1676 : METAT : atp_c|h2o_c|met__L_c : amet_c|pi_c|ppi_c : Methionine adenosyltransferase
1677 : METDabcpp : atp_c|h2o_c|met__D_p : adp_c|h_c|met__D_c|pi_c : D-methionine transport via ABC system (periplasm)
1678 : METDtex : met__D_e : met__D_p : D-methionine transport via diffusion (extracellular to periplasm)
1679 : METOX1s : h2o2_c|met__L_c : h2o_c|metsox_S__L_c : Methionine oxidation (spontaneous)
1680 : METOX2s : h2o2_c|met__L_c : h2o_c|metsox_R__L_c : Methionine oxidation 2 (spontaneous)
1681 : MALTptspp : malt_p|pep_c : malt6p_c|pyr_c : Maltose transport via PEP:Pyr PTS (periplasm)
1682 : MALTtexi : malt_e : malt_p : MaltoseMaltotriose transport via diffusion (extracellular to periplasm) irreversible
1683 : LPLIPAL1E120pp : 1agpe120_p|h2o_p : ddca_p|g3pe_p|h_p : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C12:0) (periplasm)
1684 : MALt2_2pp : h_p|mal__L_p : h_c|mal__L_c : Malate transport via proton symport (2 H) (periplasm)
1685 : MALt2_3pp : h_p|mal__L_p : h_c|mal__L_c : Malate transport via proton symport (3 H) (periplasm)
1686 : METS : 5mthf_c|hcys__L_c : h_c|met__L_c|thf_c : Methionine synthase
1687 : METSOX1abcpp : atp_c|h2o_c|metsox_S__L_p : adp_c|h_c|metsox_S__L_c|pi_c : L-methionine S-oxide transport via ABC system (periplasm)
1688 : METSOX1tex : metsox_S__L_e : metsox_S__L_p : L-methionine S-oxide diffusion (extracellular)
1689 : MALt3pp : h_p|mal__L_c : h_c|mal__L_p : L-malate transport out via proton antiport (periplasm)
1690 : METSOX2abcpp : atp_c|h2o_c|metsox_R__L_p : adp_c|h_c|metsox_R__L_c|pi_c : L-methionine R-oxide transport via ABC system (periplasm)
1691 : MALtex : mal__L_e : mal__L_p : Malate transport via diffusion (extracellular to periplasm)
1692 : LPLIPAL1E140pp : 1agpe140_p|h2o_p : g3pe_p|h_p|ttdca_p : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C14:0) (periplasm)
1693 : MAN1PT2 : gdp_c|h_c|man1p_c : gdpmann_c|pi_c : Mannose-1-phosphate guanylyltransferase (GDP)
1694 : MAN6PI : man6p_c : f6p_c : Mannose-6-phosphate isomerase
1695 : LPLIPAL1E141pp : 1agpe141_p|h2o_p : g3pe_p|h_p|ttdcea_p : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C14:1) (periplasm)
1696 : MAN6Pt6_2pp : man6p_p|pi_c : man6p_c|pi_p : Mannose-6-phosphate transport via phosphate antiport (periplasm)
1697 : METSOX2tex : metsox_R__L_e : metsox_R__L_p : L-methionine R-oxide diffusion (extracellular)
1698 : LPLIPAL1E160pp : 1agpe160_p|h2o_p : g3pe_p|h_p|hdca_p : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C16:0) (periplasm)
1699 : MAN6Ptex : man6p_e : man6p_p : Mannose 6-phosphate transport via diffusion (extracellular to periplasm)
1700 : METSOXR1 : metsox_S__L_c|trdrd_c : h2o_c|met__L_c|trdox_c : L-methionine-S-oxide reductase
1701 : MANAO : mana_c|nad_c : fruur_c|h_c|nadh_c : Mannonate oxidoreductase
1702 : LPLIPAL1E161pp : 1agpe161_p|h2o_p : g3pe_p|h_p|hdcea_p : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C16:1) (periplasm)
1703 : MANGLYCptspp : manglyc_p|pep_c : man6pglyc_c|pyr_c : 2-O-alpha-mannosyl-D-glycerate transport via PEP:Pyr PTS (periplasm)
1704 : MANGLYCtex : manglyc_e : manglyc_p : 2-O-alpha-mannosyl-D-glycerate transport via diffusion (extracellular to periplasm)
1705 : METSOXR2 : metsox_R__L_c|trdrd_c : h2o_c|met__L_c|trdox_c : L-methionine-R-sulfoxide reductase
1706 : METTRS : atp_c|met__L_c|trnamet_c : amp_c|mettrna_c|ppi_c : Methionyl-tRNA synthetase
1707 : LPLIPAL1E180pp : 1agpe180_p|h2o_p : g3pe_p|h_p|ocdca_p : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C18:0) (periplasm)
1708 : METabcpp : atp_c|h2o_c|met__L_p : adp_c|h_c|met__L_c|pi_c : L-methionine transport via ABC system (periplasm)
1709 : METtex : met__L_e : met__L_p : L-methionine transport via diffusion (extracellular to periplasm)
1710 : MANPGH : h2o_c|man6pglyc_c : glyc__R_c|man6p_c : 2-O-alpha-mannosyl-6-phosphate-D-glycerate hydrolase
1711 : MANptspp : man_p|pep_c : man6p_c|pyr_c : D-mannose transport via PEP:Pyr PTS (periplasm)
1712 : MANtex : man_e : man_p : D-mannose transport via diffusion (extracellular to periplasm)
1713 : MCITD : 2mcit_c : 2mcacn_c|h2o_c : 2-methylcitrate dehydratase
1714 : MG2t3_2pp : h_c|mg2_p : h_p|mg2_c : Magnesium (Mg+2) transport in/out via proton antiport (periplasm)
1715 : LPLIPAL1E181pp : 1agpe181_p|h2o_p : g3pe_p|h_p|ocdcea_p : Lysophospholipase L1 (2-acylglycerophosphoethanolamine, n-C18:1) (periplasm)
1716 : MG2tex : mg2_e : mg2_p : Magnesium (Mg+2) transport via diffusion (extracellular to periplasm)
1717 : MG2tpp : mg2_p : mg2_c : Magnesium (+2) transport in via diffusion
1718 : MCITL2 : micit_c : pyr_c|succ_c : Methylisocitrate lyase
1719 : MCITS : h2o_c|oaa_c|ppcoa_c : 2mcit_c|coa_c|h_c : 2-methylcitrate synthase
1720 : MG2uabcpp : atp_c|h2o_c|mg2_p : adp_c|h_c|mg2_c|pi_c : Magnesium (Mg+2) ABC transporter (ubtake, periplasm)
1721 : LPLIPAL1G120pp : 1agpg120_p|h2o_p : ddca_p|g3pg_p|h_p : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C12:0) (periplasm)
1722 : MGSA : dhap_c : mthgxl_c|pi_c : Methylglyoxal synthase
1723 : MI1PP : h2o_c|mi1p__D_c : inost_c|pi_c : Myo-inositol 1-phosphatase
1724 : MICITDr : 2mcacn_c|h2o_c : micit_c : 2-methylisocitrate dehydratase
1725 : MCOATA : ACP_c|malcoa_c : coa_c|malACP_c : Malonyl-CoA-ACP transacylase
1726 : MCPST : cyan_c|mercppyr_c : h_c|pyr_c|tcynt_c : 3-mercaptopyruvate sulfurtransferase
1727 : MINCYCtex : mincyc_e : mincyc_p : Minocycline transport via diffusion (extracellular to periplasm)
1728 : LPLIPAL1G140pp : 1agpg140_p|h2o_p : g3pg_p|h_p|ttdca_p : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C14:0) (periplasm)
1729 : MINCYCtpp : h_p|mincyc_p : h_c|mincyc_e : Minocycline transport via TolC system
1730 : MCTP1App : murein5p5p_p : ala__D_p|murein5px4p_p : Murein crosslinking transpeptidase 1A:(A2pm->D-ala) (periplasm)
1731 : MINOHPtexi : minohp_e : minohp_p : Myo-inositol phosphate transport via diffusion (extracellular to periplasm)
1732 : MCTP1Bpp : murein5p5p_p : alaala_p|murein5px3p_p : Murein crosslinking transpeptidase 1B:(A2pm->A2pm) (periplasm)
1733 : LPLIPAL1G141pp : 1agpg141_p|h2o_p : g3pg_p|h_p|ttdcea_p : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C14:1) (periplasm)
1734 : MCTP2App : murein5p5p5p_p : ala__D_p|murein5px4px4p_p : Murein crosslinking transpeptidase 1A:(A2pm->D-ala) (periplasm)
1735 : MDDCP1pp : h2o_p|murein5px4p_p : ala__D_p|murein4px4p_p : Murein D,D-carboxypeptidase (murein5px4p) (periplasm)
1736 : MDDCP2pp : h2o_p|murein5px4px4p_p : ala__D_p|murein4px4px4p_p : Murein D,D-carboxypeptidase (murein5px4px4p) (periplasm)
1737 : MDDCP3pp : h2o_p|murein5p5p_p : ala__D_p|murein5p4p_p : Murein D,D-carboxypeptidase (murein5p5p) (periplasm)
1738 : MLDCP1App : h2o_p|murein5px4p_p : alaala_p|murein3px4p_p : Murein L,D-carboxypeptidase (murein5px4p) (periplasm)
1739 : MLDCP1Bpp : h2o_p|murein4p4p_p : ala__D_p|murein4p3p_p : Murein L,D-carboxypeptidase (murein4p4p) (periplasm)
1740 : MLDCP2App : h2o_p|murein5p5p_p : alaala_p|murein5p3p_p : Murein L,D-carboxypeptidase (murein5p5p) (periplasm)
1741 : MLDCP2Bpp : h2o_p|murein4p3p_p : ala__D_p|murein3p3p_p : Murein L,D-carboxypeptidase (murein4p3p) (periplasm)
1742 : MLDCP3App : h2o_p|murein5px3p_p : alaala_p|murein3px3p_p : Murein L,D-carboxypeptidase (murein5px3p) (periplasm)
1743 : MLDEP1pp : h2o_p|murein3px3p_p : murein3p3p_p : Murein L,D-endopeptidase (murein3px3p) (periplasm)
1744 : MDDCP4pp : h2o_p|murein5p4p_p : ala__D_p|murein4p4p_p : Murein D,D-carboxypeptidase (murein5p4p) (periplasm)
1745 : MDDCP5pp : h2o_p|murein5p3p_p : ala__D_p|murein4p3p_p : Murein D,D-carboxypeptidase (murein5p3p) (periplasm)
1746 : LPLIPAL1G160pp : 1agpg160_p|h2o_p : g3pg_p|h_p|hdca_p : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C16:0) (periplasm)
1747 : MDDEP1pp : h2o_p|murein4px4p_p : murein4p4p_p : Murein D,D-endopeptidase (murein4px4p) (periplasm)
1748 : MDDEP2pp : h2o_p|murein3px4p_p : murein4p3p_p : Murein D,D-endopeptidase (murein3px4p) (periplasm)
1749 : MLDEP2pp : h2o_p|murein5px3p_p : murein5p3p_p : Murein L,D-endopeptidase (murein5px3p) (periplasm)
1750 : MLTG1 : h2o_c|malttr_c : glc__D_c|malt_c : Maltodextrin glucosidase (maltotriose)
1751 : MLTG2 : h2o_c|maltttr_c : glc__D_c|malttr_c : Maltodextrin glucosidase (maltotetraose)
1752 : MDDEP3pp : h2o_p|murein5px4p_p : murein5p4p_p : Murein D,D-endopeptidase (murein5px4p) (periplasm)
1753 : MDDEP4pp : h2o_p|murein4px4px4p_p : murein4px4p4p_p : Murein D,D-endopeptidase (murein4px4px4p) (periplasm)
1754 : LPLIPAL1G161pp : 1agpg161_p|h2o_p : g3pg_p|h_p|hdcea_p : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C16:1) (periplasm)
1755 : MDH : mal__L_c|nad_c : h_c|nadh_c|oaa_c : Malate dehydrogenase
1756 : MLTG3 : h2o_c|maltpt_c : glc__D_c|maltttr_c : Maltodextrin glucosidase (maltopentaose)
1757 : MLTG4 : h2o_c|malthx_c : glc__D_c|maltpt_c : Maltodextrin glucosidase (maltohexaose)
1758 : MDH2 : mal__L_c|q8_c : oaa_c|q8h2_c : Malate dehydrogenase (ubiquinone 8 as acceptor)
1759 : LPLIPAL1G180pp : 1agpg180_p|h2o_p : g3pg_p|h_p|ocdca_p : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C18:0) (periplasm)
1760 : MDH3 : mal__L_c|mqn8_c : mql8_c|oaa_c : Malate dehydrogenase (menaquinone 8 as acceptor)
1761 : MLTG5 : h2o_c|malthp_c : glc__D_c|malthx_c : Maltodextrin glucosidase (maltoheptaose)
1762 : MLTGY1pp : murein4p4p_p : anhgm4p_p : Murein lytic transglycosylase (murein4p4p) (periplasm)
1763 : MLTGY2pp : murein4p3p_p : anhgm3p_p|anhgm4p_p : Murein lytic transglycosylase (murein4p3p) (periplasm)
1764 : MLTGY3pp : murein3p3p_p : anhgm3p_p : Murein lytic transglycosylase (murein3p3p) (periplasm)
1765 : MLTGY4pp : murein4px4p4p_p : anhgm4p_p|murein4px4p_p : Murein lytic transglycosylase (murein4px4p4p) (periplasm)
1766 : ME1 : mal__L_c|nad_c : co2_c|nadh_c|pyr_c : Malic enzyme (NAD)
1767 : ME2 : mal__L_c|nadp_c : co2_c|nadph_c|pyr_c : Malic enzyme (NADP)
1768 : MECDPDH5 : 2mecdp_c|flxr_c|h_c : flxso_c|h2mb4p_c|h2o_c : 2C-methyl-D-erythritol 2,4 cyclodiphosphate dehydratase
1769 : MECDPS : 2p4c2me_c : 2mecdp_c|cmp_c : 2-C-methyl-D-erythritol 2,4-cyclodiphosphate synthase
1770 : MLTP1 : maltpt_c|pi_c : g1p_c|maltttr_c : Maltodextrin phosphorylase (maltopentaose)
1771 : MLTP2 : malthx_c|pi_c : g1p_c|maltpt_c : Maltodextrin phosphorylase (maltohexaose)
1772 : MLTP3 : malthp_c|pi_c : g1p_c|malthx_c : Maltodextrin phosphorylase (maltoheptaose)
1773 : MMCD : h_c|mmcoa__S_c : co2_c|ppcoa_c : Methylmalonyl-CoA decarboxylase
1774 : MMETt2pp : h_p|mmet_p : h_c|mmet_c : S-methylmethionine permease (periplasm)
1775 : LPLIPAL1G181pp : 1agpg181_p|h2o_p : g3pg_p|h_p|ocdcea_p : Lysophospholipase L1 (2-acylglycerophosphoglycerol, n-C18:1) (periplasm)
1776 : MMETtex : mmet_e : mmet_p : S-methyl-L-methionine transport via diffusion (extracellular to periplasm)
1777 : MMM : succoa_c : mmcoa__S_c : Methylmalonyl-CoA mutase
1778 : MOADSUx : iscssh_c|moadamp_c|nadh_c : amp_c|iscs_c|moadcosh_c|nad_c : MoaD sulfuration (nadh, assumed)
1779 : MOAT : ckdo_c|lipidA_c : cmp_c|h_c|kdolipid4_c : 3-deoxy-D-manno-octulosonic acid transferase
1780 : MN2t3pp : h_p|mn2_c : h_c|mn2_p : Manganese (Mn+2) transport out via proton antiport (periplasm)
1781 : LPLIPAL2A120 : 2ddecg3p_c|h2o_c : ddca_c|glyc3p_c|h_c : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C12:0)
1782 : MN2tpp : mn2_p : mn2_c : Manganese transport in via permease (no H+)
1783 : MOAT2 : ckdo_c|kdolipid4_c : cmp_c|h_c|kdo2lipid4_c : 3-deoxy-D-manno-octulosonic acid transferase
1784 : LPLIPAL2A140 : 2tdecg3p_c|h2o_c : glyc3p_c|h_c|ttdca_c : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C14:0)
1785 : MOAT3C : ckdo_c|phphhlipa_c : cmp_c|h_c|kphphhlipa_c : 3-deoxy-D-manno-octulosonic acid transferase III (LPS core biosynthesis)
1786 : MN6PP : h2o_c|man6p_c : man_c|pi_c : Mannose 6-phosphate phosphatase
1787 : LPLIPAL2A141 : 2tdec7eg3p_c|h2o_c : glyc3p_c|h_c|ttdcea_c : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C14:1)
1788 : MNLptspp : mnl_p|pep_c : mnl1p_c|pyr_c : Mannitol transport via PEP:Pyr PTS (periplasm)
1789 : MOBDabcpp : atp_c|h2o_c|mobd_p : adp_c|h_c|mobd_c|pi_c : Molybdate transport via ABC system (periplasm)
1790 : MOBDtex : mobd_e : mobd_p : Molybdate transport via diffusion (extracellular to periplasm)
1791 : LPLIPAL2A160 : 2hdecg3p_c|h2o_c : glyc3p_c|h_c|hdca_c : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C16:0)
1792 : MOCDS : ctp_c|h_c|moco_c : mococdp_c|ppi_c : Molybdopterin cytidine dinucleotide synthase
1793 : MOCOS : h_c|mobd_c|mptamp_c : amp_c|cu2_c|h2o_c|moco_c : Molybdenum cofactor synthase
1794 : MOGDS : gtp_c|h_c|moco_c : mocogdp_c|ppi_c : Molybdopterin guanine dinucleotide synthase
1795 : MOHMT : 3mob_c|h2o_c|mlthf_c : 2dhp_c|thf_c : 3-methyl-2-oxobutanoate hydroxymethyltransferase
1796 : MOX : mal__L_c|o2_c : h2o2_c|oaa_c : Malate oxidase
1797 : MPTAT : atp_c|h_c|mpt_c : mptamp_c|ppi_c : Molybdopterin adenylyltransferase
1798 : MPTG : uaagmda_c : h_c|murein5p5p_p|udcpdp_c : Murein polymerizing transglycosylase
1799 : MNLtex : mnl_e : mnl_p : Mannitol transport via diffusion (extracellular to periplasm)
1800 : MNNH : mana_c : 2ddglcn_c|h2o_c : D-mannonate hydrolyase
1801 : MNt2pp : h_p|mn2_p : h_c|mn2_c : Manganese (Mn+2) transport in via proton symport (periplasm)
1802 : MNtex : mn2_e : mn2_p : Manganese (Mn+2) transport via diffusion (extracellular to periplasm)
1803 : NDPK6 : atp_c|dudp_c : adp_c|dutp_c : Nucleoside-diphosphate kinase (ATP:dUDP)
1804 : MPTG2 : murein5p5p_p|uaagmda_c : h_c|murein5p5p5p_p|udcpdp_c : Murein polymerizing transglycosylase 2 (three linked units)
1805 : MPTS : cpmp_c|cu2_c|moadcosh_c : h_c|moadcoo_c|mpt_c : Molybdopterin synthase
1806 : MPTSS : atp_c|h_c|moadcoo_c : moadamp_c|ppi_c : Molybdopterin synthase sulfurylase
1807 : MSAR : h_c|msa_c|nadph_c : 3hpp_c|nadp_c : Malonic semialdehyde reductase
1808 : NDPK7 : atp_c|dcdp_c : adp_c|dctp_c : Nucleoside-diphosphate kinase (ATP:dCDP)
1809 : NDPK8 : atp_c|dadp_c : adp_c|datp_c : Nucleoside-diphosphate kinase (ATP:dADP)
1810 : LPLIPAL2A161 : 2hdec9eg3p_c|h2o_c : glyc3p_c|h_c|hdcea_c : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C16:1)
1811 : NH4tex : nh4_e : nh4_p : Ammonia transport via diffusion (extracellular to periplasm)
1812 : NH4tpp : nh4_p : nh4_c : Ammonia reversible transport (periplasm)
1813 : NHFRBO : h_c|nadh_c|no_c : h2o_c|n2o_c|nad_c : NADH:flavorubredoxin oxidoreductase
1814 : MSO3abcpp : atp_c|h2o_c|mso3_p : adp_c|h_c|mso3_c|pi_c : Methanesulfonate transport via ABC system (periplasm)
1815 : MSO3tex : mso3_e : mso3_p : Methanesulfonate transport via diffusion (extracellular to periplasm)
1816 : MTAN : 5mta_c|h2o_c : 5mtr_c|ade_c : Methylthioadenosine nucleosidase
1817 : MTHFC : h2o_c|methf_c : 10fthf_c|h_c : Methenyltetrahydrofolate cyclohydrolase
1818 : MTHFD : mlthf_c|nadp_c : methf_c|nadph_c : Methylenetetrahydrofolate dehydrogenase (NADP)
1819 : MTHFR2 : h_c|mlthf_c|nadh_c : 5mthf_c|nad_c : 5,10-methylenetetrahydrofolate reductase (NADH)
1820 : NI2abcpp : atp_c|h2o_c|ni2_c : adp_c|h_c|ni2_p|pi_c : Nickle (Ni+2) ABC transporter (periplasm)
1821 : NI2t3pp : h_p|ni2_c : h_c|ni2_p : Nickle (Ni+2) transport out via proton antiport (periplasm)
1822 : MTHTHFSs : h2o_c|mdhdhf_c : mththf_c : (2R,4S)-2-methyl-2,3,3,4-tetrahydroxytetrahydrofuran synthesis (spontaneous)
1823 : MTRPOX : Nmtrp_c|h2o_c|o2_c : fald_c|h2o2_c|trp__L_c : N-methyltryptophan oxidase
1824 : N2Otex : n2o_e : n2o_p : Nitrious oxide transport via diffusion (extracellular to periplasm)
1825 : NI2tex : ni2_e : ni2_p : Nickel transport via diffusion (extracellular to periplasm)
1826 : LPLIPAL2A180 : 2odecg3p_c|h2o_c : glyc3p_c|h_c|ocdca_c : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C18:0)
1827 : NI2tpp : ni2_p : ni2_c : Nickel (+2) transport in via permease (no H+)
1828 : NI2uabcpp : atp_c|h2o_c|ni2_p : adp_c|h_c|ni2_c|pi_c : Nickel transport via ABC system (uptake, periplasm)
1829 : N2Otpp : n2o_p : n2o_c : Nitrious oxide transport (diffusion)
1830 : NACODA : acg5sa_c|h2o_c : ac_c|glu5sa_c : N-acetylornithine deacetylase
1831 : NACtex : nac_e : nac_p : Nicotinic acid transport via diffusion (extracellular to periplasm)
1832 : NACtpp : nac_p : nac_c : Nicotinic acid uptake (periplasm)
1833 : NADDP : h2o_c|nad_c : amp_c|h_c|nmn_c : NAD diphosphatase
1834 : NADH10 : h_c|mqn8_c|nadh_c : mql8_c|nad_c : NADH dehydrogenase (menaquinone-8 & 0 protons)
1835 : NADH16pp : h_c|nadh_c|q8_c : h_p|nad_c|q8h2_c : NADH dehydrogenase (ubiquinone-8 & 3 protons) (periplasm)
1836 : NMNAT : atp_c|h_c|nmn_c : nad_c|ppi_c : Nicotinamide-nucleotide adenylyltransferase
1837 : NMNDA : h2o_c|nmn_c : nh4_c|nicrnt_c : Nicotinamide-nucleotide amidase
1838 : NMNN : h2o_c|nmn_c : h_c|ncam_c|r5p_c : NMN nucleosidase
1839 : NMNPtpp : nmn_p : nmn_c : NMN permease (periplasm)
1840 : NADH17pp : h_c|mqn8_c|nadh_c : h_p|mql8_c|nad_c : NADH dehydrogenase (menaquinone-8 & 3 protons) (periplasm)
1841 : NADH18pp : 2dmmq8_c|h_c|nadh_c : 2dmmql8_c|h_p|nad_c : NADH dehydrogenase (demethylmenaquinone-8 & 3 protons) (periplasm)
1842 : NMNt7pp : h2o_c|nmn_p : h_c|ncam_c|r5p_c : NMN transport via NMN glycohydrolase (periplasm)
1843 : LPLIPAL2A181 : 2odec11eg3p_c|h2o_c : glyc3p_c|h_c|ocdcea_c : Lysophospholipase L2 (2-acylglycerophosphotidate, n-C18:1)
1844 : NMNtex : nmn_e : nmn_p : NMN transport via diffusion (extracellular to periplasm)
1845 : NNAM : h2o_c|ncam_c : nac_c|nh4_c : Nicotinamidase
1846 : NADH5 : h_c|nadh_c|q8_c : nad_c|q8h2_c : NADH dehydrogenase (ubiquinone-8 )
1847 : NADH9 : 2dmmq8_c|h_c|nadh_c : 2dmmql8_c|nad_c : NADH dehydrogenase (demethylmenaquinone-8 & 0 protons)
1848 : NADK : atp_c|nad_c : adp_c|h_c|nadp_c : NAD kinase
1849 : NNATr : atp_c|h_c|nicrnt_c : dnad_c|ppi_c : Nicotinate-nucleotide adenylyltransferase
1850 : NNDMBRT : dmbzid_c|nicrnt_c : 5prdmbz_c|h_c|nac_c : Nicotinate-nucleotide dimethylbenzimidazole phosphoribosyltransferase
1851 : NADN : h2o_c|nad_c : adprib_c|h_c|ncam_c : NAD nucleosidase
1852 : LPLIPAL2ATE120 : 2agpe120_c|pg120_c : apg120_c|g3pe_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C12:0)
1853 : NADPHQR2 : h_c|nadph_c|q8_c : nadp_c|q8h2_c : NADPH Quinone Reductase (Ubiquinone-8)
1854 : NADPHQR3 : h_c|mqn8_c|nadph_c : mql8_c|nadp_c : NADPH Quinone Reductase (Menaquinone-8)
1855 : NNDPR : h_c|prpp_c|quln_c : co2_c|nicrnt_c|ppi_c : Nicotinate-nucleotide diphosphorylase (carboxylating)
1856 : NO2t2rpp : h_p|no2_p : h_c|no2_c : Nitrite transport in via proton symport, reversible (periplasm)
1857 : NO2tex : no2_e : no2_p : Nitrite transport via diffusion (extracellular to periplasm)
1858 : NADPHQR4 : 2dmmq8_c|h_c|nadph_c : 2dmmql8_c|nadp_c : NADPH Quinone Reductase (2-Demethylmenaquinone-8)
1859 : NO3R1bpp : no3_p|q8h2_c : h2o_p|no2_p|q8_c : Nitrate reductase (Ubiquinol-8)
1860 : NADPPPS : h2o_c|nadp_c : nad_c|pi_c : NADP phosphatase
1861 : LPLIPAL2ATE140 : 2agpe140_c|pg140_c : apg140_c|g3pe_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C14:0)
1862 : NADS1 : atp_c|dnad_c|nh4_c : amp_c|h_c|nad_c|ppi_c : NAD synthase (nh3)
1863 : NADTRHD : nad_c|nadph_c : nadh_c|nadp_c : NAD transhydrogenase
1864 : NAMNPP : atp_c|h2o_c|nac_c|prpp_c : adp_c|nicrnt_c|pi_c|ppi_c : Nicotinic acid mononucleotide pyrophosphorylase
1865 : NAt3_1p5pp : h_p|na1_c : h_c|na1_p : Sodium proton antiporter (H:NA is 1.5) (periplasm)
1866 : NO3R1pp : h_c|no3_c|q8h2_c : h2o_c|h_p|no2_c|q8_c : Nitrate reductase (Ubiquinol-8) (periplasm)
1867 : NO3R2bpp : mql8_c|no3_p : h2o_p|mqn8_c|no2_p : Nitrate reductase (Menaquinol-8) (periplasm)
1868 : NO3R2pp : h_c|mql8_c|no3_c : h2o_c|h_p|mqn8_c|no2_c : Nitrate reductase (Menaquinol-8) (periplasm)
1869 : NO3t7pp : no2_c|no3_p : no2_p|no3_c : Nitrate transport in via nitrite antiport (periplasm)
1870 : NO3tex : no3_e : no3_p : Nitrate transport via diffusion (extracellular to periplasm)
1871 : NODOx : nadh_c|no_c|o2_c : h_c|nad_c|no3_c : Nitric oxide dioxygenase
1872 : NAt3_2pp : h_p|na1_c : h_c|na1_p : Sodium proton antiporter (H:NA is 2) (periplasm)
1873 : NAt3pp : h_p|na1_c : h_c|na1_p : Sodium transport out via proton antiport (cytoplasm to periplasm)
1874 : NODOy : nadph_c|no_c|o2_c : h_c|nadp_c|no3_c : Nitric oxide dioxygenase
1875 : NAtex : na1_e : na1_p : Sodium transport via diffusion (extracellular to periplasm)
1876 : LPLIPAL2ATE141 : 2agpe141_c|pg141_c : apg141_c|g3pe_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C14:1)
1877 : NDPK1 : atp_c|gdp_c : adp_c|gtp_c : Nucleoside-diphosphate kinase (ATP:GDP)
1878 : NDPK2 : atp_c|udp_c : adp_c|utp_c : Nucleoside-diphosphate kinase (ATP:UDP)
1879 : NOVBCNtex : novbcn_e : novbcn_p : Novobiocin transport via diffusion (extracellular to periplasm)
1880 : NOVBCNtpp : h_p|novbcn_p : h_c|novbcn_e : Novobiocin transport via TolC system
1881 : NOtex : no_e : no_p : Nitric oxide transport via diffusion (extracellular to periplasm)
1882 : NDPK3 : atp_c|cdp_c : adp_c|ctp_c : Nucleoside-diphosphate kinase (ATP:CDP)
1883 : NOtpp : no_p : no_c : NO transport (diffusion)
1884 : NDPK4 : atp_c|dtdp_c : adp_c|dttp_c : Nucleoside-diphosphate kinase (ATP:dTDP)
1885 : LPLIPAL2ATE160 : 2agpe160_c|pg160_c : apg160_c|g3pe_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C16:0)
1886 : NDPK5 : atp_c|dgdp_c : adp_c|dgtp_c : Nucleoside-diphosphate kinase (ATP:dGDP)
1887 : NTD1 : dump_c|h2o_c : duri_c|pi_c : 5'-nucleotidase (dUMP)
1888 : NTD10 : h2o_c|xmp_c : pi_c|xtsn_c : 5'-nucleotidase (XMP)
1889 : NTD10pp : h2o_p|xmp_p : pi_p|xtsn_p : 5'-nucleotidase (XMP)
1890 : LPLIPAL2ATE161 : 2agpe161_c|pg161_c : apg161_c|g3pe_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C16:1)
1891 : NTD11 : h2o_c|imp_c : ins_c|pi_c : 5'-nucleotidase (IMP)
1892 : NTD11pp : h2o_p|imp_p : ins_p|pi_p : 5'-nucleotidase (IMP)
1893 : NTD12 : dimp_c|h2o_c : din_c|pi_c : 5'-nucleotidase (dIMP)
1894 : NTD12pp : dimp_p|h2o_p : din_p|pi_p : 5'-nucleotidase (dIMP) (periplasm)
1895 : NTD1pp : dump_p|h2o_p : duri_p|pi_p : 5'-nucleotidase (dUMP)
1896 : NTD2 : h2o_c|ump_c : pi_c|uri_c : 5'-nucleotidase (UMP)
1897 : URIC : h2o_c|o2_c|urate_c : alltn_c|co2_c|h2o2_c : Uricase
1898 : NTD2pp : h2o_p|ump_p : pi_p|uri_p : 5'-nucleotidase (UMP)
1899 : LPLIPAL2ATE180 : 2agpe180_c|pg180_c : apg180_c|g3pe_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C18:0)
1900 : NTD3 : dcmp_c|h2o_c : dcyt_c|pi_c : 5'-nucleotidase (dCMP)
1901 : NTD3pp : dcmp_p|h2o_p : dcyt_p|pi_p : 5'-nucleotidase (dCMP)
1902 : LPLIPAL2ATE181 : 2agpe181_c|pg181_c : apg181_c|g3pe_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoethanolamine, n-C18:1)
1903 : NTD4 : cmp_c|h2o_c : cytd_c|pi_c : 5'-nucleotidase (CMP)
1904 : NTD4pp : cmp_p|h2o_p : cytd_p|pi_p : 5'-nucleotidase (CMP)
1905 : NTD9pp : gmp_p|h2o_p : gsn_p|pi_p : 5'-nucleotidase (GMP)
1906 : NTP1 : atp_c|h2o_c : adp_c|h_c|pi_c : Nucleoside-triphosphatase (ATP)
1907 : NTP10 : h2o_c|itp_c : h_c|idp_c|pi_c : Nucleoside-triphosphatase (ITP)
1908 : NTD5 : dtmp_c|h2o_c : pi_c|thymd_c : 5'-nucleotidase (dTMP)
1909 : LPLIPAL2ATG120 : 2agpg120_c|pg120_c : apg120_c|g3pg_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C12:0)
1910 : NTD5pp : dtmp_p|h2o_p : pi_p|thymd_p : 5'-nucleotidase (dTMP)
1911 : NTP11 : ditp_c|h2o_c : didp_c|h_c|pi_c : Nucleoside-triphosphatase (dITP)
1912 : NTP12 : h2o_c|xtp_c : h_c|pi_c|xdp_c : Nucleoside-triphosphatase (XTP)
1913 : NTD6 : damp_c|h2o_c : dad_2_c|pi_c : 5'-nucleotidase (dAMP)
1914 : LPLIPAL2ATG140 : 2agpg140_c|pg140_c : apg140_c|g3pg_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C14:0)
1915 : NTD6pp : damp_p|h2o_p : dad_2_p|pi_p : 5'-nucleotidase (dAMP)
1916 : NTD7 : amp_c|h2o_c : adn_c|pi_c : 5'-nucleotidase (AMP)
1917 : NTP3 : gtp_c|h2o_c : gdp_c|h_c|pi_c : Nucleoside-triphosphatase (GTP)
1918 : NTP3pp : gtp_p|h2o_p : gdp_p|h_p|pi_p : Nucleoside-triphosphatase (GTP) (periplasm)
1919 : NTD7pp : amp_p|h2o_p : adn_p|pi_p : 5'-nucleotidase (AMP)
1920 : NTP5 : ctp_c|h2o_c : cdp_c|h_c|pi_c : Nucleoside-triphosphatase (CTP)
1921 : LPLIPAL2ATG141 : 2agpg141_c|pg141_c : apg141_c|g3pg_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C14:1)
1922 : NTPP1 : dgtp_c|h2o_c : dgmp_c|h_c|ppi_c : Nucleoside triphosphate pyrophosphorylase (dgtp)
1923 : NTPP10 : ditp_c|h2o_c : dimp_c|h_c|ppi_c : Nucleoside triphosphate pyrophosphorylase (ditp)
1924 : NTD8 : dgmp_c|h2o_c : dgsn_c|pi_c : 5'-nucleotidase (dGMP)
1925 : NTD8pp : dgmp_p|h2o_p : dgsn_p|pi_p : 5'-nucleotidase (dGMP)
1926 : NTD9 : gmp_c|h2o_c : gsn_c|pi_c : 5'-nucleotidase (GMP)
1927 : NTPP11 : h2o_c|xtp_c : h_c|ppi_c|xmp_c : Nucleoside triphosphate pyrophosphorylase (xtp)
1928 : NTPP2 : gtp_c|h2o_c : gmp_c|h_c|ppi_c : Nucleoside triphosphate pyrophosphorylase (gtp)
1929 : NTPP3 : dctp_c|h2o_c : dcmp_c|h_c|ppi_c : Nucleoside triphosphate pyrophosphorylase (dctp)
1930 : NTPP4 : ctp_c|h2o_c : cmp_c|h_c|ppi_c : Nucleoside triphosphate pyrophosphorylase (ctp)
1931 : NTPP5 : datp_c|h2o_c : damp_c|h_c|ppi_c : Nucleoside triphosphate pyrophosphorylase (datp)
1932 : OPMEACPS : gmeACP_c|h_c|malACP_c : ACP_c|co2_c|opmeACP_c : 3-Oxo-pimeloyl-[ACP] methyl ester synthase
1933 : LPLIPAL2ATG160 : 2agpg160_c|pg160_c : apg160_c|g3pg_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C16:0)
1934 : ORNDC : h_c|orn_c : co2_c|ptrc_c : Ornithine Decarboxylase
1935 : ORNabcpp : atp_c|h2o_c|orn_p : adp_c|h_c|orn_c|pi_c : Ornithine transport via ABC system (periplasm)
1936 : NTPP6 : atp_c|h2o_c : amp_c|h_c|ppi_c : Nucleoside triphosphate pyrophosphorylase (atp)
1937 : NTPP7 : dttp_c|h2o_c : dtmp_c|h_c|ppi_c : Nucleoside triphosphate pyrophosphorylase (dttp)
1938 : NTPP8 : h2o_c|utp_c : h_c|ppi_c|ump_c : Nucleoside triphosphate pyrophosphorylase (utp)
1939 : ORNtex : orn_e : orn_p : Ornithine transport via diffusion (extracellular to periplasm)
1940 : LPLIPAL2ATG161 : 2agpg161_c|pg161_c : apg161_c|g3pg_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C16:1)
1941 : OROTt2_2pp : h_p|orot_p : h_c|orot_c : Orotate transport via proton symport (2 H) (periplasm)
1942 : OROTtex : orot_e : orot_p : Orotate transport via diffusion (extracellular to periplasm)
1943 : ORPT : orot5p_c|ppi_c : orot_c|prpp_c : Orotate phosphoribosyltransferase
1944 : NTPP9 : h2o_c|itp_c : h_c|imp_c|ppi_c : Nucleoside triphosphate pyrophosphorylase (itp)
1945 : NTPTP1 : dgtp_c|h2o_c : dgsn_c|pppi_c : Nucleoside triphosphate tripolyhydrolase
1946 : NTPTP2 : gtp_c|h2o_c : gsn_c|pppi_c : Nucleoside triphosphate tripolyhydrolase
1947 : OXAMTC : oxur_c|pi_c : cbp_c|oxam_c : Oxamate transcarbamoylase
1948 : LPLIPAL2ATG180 : 2agpg180_c|pg180_c : apg180_c|g3pg_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C18:0)
1949 : OXCDC : h_c|oxalcoa_c : co2_c|forcoa_c : Oxalyl-CoA decarboxylase
1950 : OXCOAHDH : 2oxpaccoa_c|h2o_c|nadp_c : 3oxdhscoa_c|h_c|nadph_c : Oxepin-CoA hydrolase/ 3-oxo-5,6-dehydrosuberyl-CoA semialdehyde dehydrogenase (NADP+)
1951 : NTRIR2x : h_c|nadh_c|no2_c : h2o_c|nad_c|nh4_c : Nitrite Reductase (NADH)
1952 : NTRIR3pp : h_p|no2_p|q8h2_c : h2o_p|nh4_p|q8_c : Nitrite Reductase (Ubiquinole-8, periplasm)
1953 : NTRIR4pp : h_p|mql8_c|no2_p : h2o_p|mqn8_c|nh4_p : Nitrite Reductase (Menaquinole-8, periplasm)
1954 : OXDHCOAT : 3oxdhscoa_c|coa_c : 23dhacoa_c|accoa_c : 3-oxo-5,6-dehydrosuberyl-CoA thiolase
1955 : P5CD : 1pyr5c_c|h2o_c|nad_c : glu__L_c|h_c|nadh_c : 1-pyrroline-5-carboxylate dehydrogenase
1956 : O16A4COLIPAabctex : atp_c|h2o_c|o16a4colipa_p : adp_c|h_c|o16a4colipa_e|pi_c : O16 antigen (x4) core oligosaccharide lipid A transport via ABC system (periplasm to extracellular)
1957 : LPLIPAL2ATG181 : 2agpg181_c|pg181_c : apg181_c|g3pg_c : Lysophospholipase L2 (acyltransferase, 2-acyl-glycerophosphoglycerol, n-C18:1)
1958 : O16A4Lpp : colipa_p|o16a4und_p : h_p|o16a4colipa_p|udcpdp_p : O16 anitgen (x4) ligase (periplasm)
1959 : P5CR : 1pyr5c_c|h_c|nadph_c : nadp_c|pro__L_c : Pyrroline-5-carboxylate reductase
1960 : PA120abcpp : atp_c|h2o_c|pa120_c : adp_c|h_c|pa120_p|pi_c : Phosphatidate transport via ABC system (n-C12:0, periplasm)
1961 : PA140abcpp : atp_c|h2o_c|pa140_c : adp_c|h_c|pa140_p|pi_c : Phosphatidate transport via ABC system (n-C14:0, periplasm)
1962 : PA141abcpp : atp_c|h2o_c|pa141_c : adp_c|h_c|pa141_p|pi_c : Phosphatidate transport via ABC system (n-C14:1, periplasm)
1963 : O16AP1pp : o16aund_p : h_p|o16a2und_p|udcpdp_p : O16 antigen polymerase (periplasm)
1964 : O16AP2pp : o16a2und_p|o16aund_p : h_p|o16a3und_p|udcpdp_p : O16 antigen polymerase (periplasm)
1965 : O16AP3pp : o16a3und_p|o16aund_p : h_p|o16a4und_p|udcpdp_p : O16 antigen polymerase (periplasm)
1966 : O16AT : accoa_c|ragund_c : aragund_c|coa_c : Rhamanosyl-N-acetylglucosamyl-undecaprenyl diphosphate O-acetyltransferase (LPS O16 antigen biosynthesis)
1967 : O16AUNDtpp : o16aund_c : o16aund_p : O16 antigen (flippase, cytoplasm to periplasm)
1968 : PA160abcpp : atp_c|h2o_c|pa160_c : adp_c|h_c|pa160_p|pi_c : Phosphatidate transport via ABC system (n-C16:0, periplasm)
1969 : LPLIPAL2E120 : 2agpe120_c|h2o_c : ddca_c|g3pe_c|h_c : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C12:0)
1970 : PA161abcpp : atp_c|h2o_c|pa161_c : adp_c|h_c|pa161_p|pi_c : Phosphatidate transport via ABC system (n-C16:1, periplasm)
1971 : PA180abcpp : atp_c|h2o_c|pa180_c : adp_c|h_c|pa180_p|pi_c : Phosphatidate transport via ABC system (n-C18:0, periplasm)
1972 : O16GALFT : garagund_c|udpgalfur_c : gfgaragund_c|h_c|udp_c : Galactofuranosyltransferase (LPS O16 antigen biosynthesis)
1973 : O16GLCT1 : aragund_c|udpg_c : garagund_c|h_c|udp_c : Glucosyltransferase I (LPS O16 antigen biosynthesis)
1974 : O16GLCT2 : gfgaragund_c|udpg_c : h_c|o16aund_c|udp_c : Glucosyltransferase II (LPS O16 antigen biosynthesis)
1975 : PA181abcpp : atp_c|h2o_c|pa181_c : adp_c|h_c|pa181_p|pi_c : Phosphatidate transport via ABC system (n-C18:1, periplasm)
1976 : LPLIPAL2E140 : 2agpe140_c|h2o_c : g3pe_c|h_c|ttdca_c : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C14:0)
1977 : PACALDt2rpp : h_p|pacald_p : h_c|pacald_c : Phenylacetaldehyde reversible transport via proton symport (periplasm)
1978 : PACALDtex : pacald_e : pacald_p : Phenethylacetaldehyde transport via diffusion (extracellular to periplasm)
1979 : PACCOAE : h_c|nadph_c|o2_c|phaccoa_c : h2o_c|nadp_c|rephaccoa_c : Ring 1,2-phenylacetyl-CoA epoxidase (NADPH)
1980 : O2Stex : o2s_e : o2s_p : Superoxide anion transport via diffusion (extracellular to periplasm)
1981 : O2tex : o2_e : o2_p : Oxygen transport via diffusion (extracellular to periplasm)
1982 : O2tpp : o2_p : o2_c : O2 transport via diffusion (periplasm)
1983 : OAADC : h_c|oaa_c : co2_c|pyr_c : Oxaloacetate decarboxylase
1984 : PACCOAL : atp_c|coa_c|pac_c : amp_c|phaccoa_c|ppi_c : Phenylacetate-CoA ligase
1985 : OBTFL : 2obut_c|coa_c : for_c|ppcoa_c : 2-Oxobutanoate formate lyase
1986 : LPLIPAL2E141 : 2agpe141_c|h2o_c : g3pe_c|h_c|ttdcea_c : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C14:1)
1987 : OCBT : cbp_c|orn_c : citr__L_c|h_c|pi_c : Ornithine carbamoyltransferase
1988 : OCDCAtexi : ocdca_e : ocdca_p : Octadecanoate transport via facilitated irreversible diffusion (extracellular to periplasm)
1989 : PANTS : ala_B_c|atp_c|pant__R_c : amp_c|h_c|pnto__R_c|ppi_c : Pantothenate synthase
1990 : PAPA120 : h2o_c|pa120_c : 12dgr120_c|pi_c : Phosphatidate phosphatase (n-C12:0)
1991 : PAPA120pp : h2o_p|pa120_p : 12dgr120_p|pi_p : Phosphatidate phosphatase (periplasmic, n-C12:0)
1992 : PAPA140 : h2o_c|pa140_c : 12dgr140_c|pi_c : Phosphatidate phosphatase (n-C14:0)
1993 : OCDCEAtexi : ocdcea_e : ocdcea_p : Octadecenoate (n-C18:1) transport via facilitated irreversible diffusion (extracellular to periplasm)
1994 : OCTAtex : octa_e : octa_p : Octanoate transport via diffusion (extracellular to periplasm)
1995 : OCTDPS : frdp_c|ipdp_c : octdp_c|ppi_c : Octaprenyl pyrophosphate synthase
1996 : OCTNLL : atp_c|h_c|octa_c : amp_c|octapb_c|ppi_c : Octanoate non-lipoylated apo domain ligase
1997 : PAPA140pp : h2o_p|pa140_p : 12dgr140_p|pi_p : Phosphatidate phosphatase (periplasmic, n-C14:0)
1998 : LPLIPAL2E160 : 2agpe160_c|h2o_c : g3pe_c|h_c|hdca_c : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C16:0)
1999 : PAPA141 : h2o_c|pa141_c : 12dgr141_c|pi_c : Phosphatidate phosphatase (n-C14:1)
2000 : PAPA141pp : h2o_p|pa141_p : 12dgr141_p|pi_p : Phosphatidate phosphatase (periplasmic, n-C14:1)
2001 : OGMEACPD : hgmeACP_c : egmeACP_c|h2o_c : 3-Oxo-glutaryl-[ACP] methyl ester dehydratase
2002 : OGMEACPR : h_c|nadph_c|ogmeACP_c : hgmeACP_c|nadp_c : 3-Oxo-glutaryl-[ACP] methyl ester reductase
2003 : LPLIPAL2E161 : 2agpe161_c|h2o_c : g3pe_c|h_c|hdcea_c : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C16:1)
2004 : OGMEACPS : h_c|malACP_c|malcoame_c : co2_c|coa_c|ogmeACP_c : 3-Oxo-glutaryl-[ACP] methyl ester synthase
2005 : OHPBAT : glu__L_c|ohpb_c : akg_c|phthr_c : O-Phospho-4-hydroxy-L-threonine:2-oxoglutarate aminotransferase
2006 : PAPA160 : h2o_c|pa160_c : 12dgr160_c|pi_c : Phosphatidate phosphatase (n-C16:0)
2007 : PAPA160pp : h2o_p|pa160_p : 12dgr160_p|pi_p : Phosphatidate phosphatase (periplasmic, n-C16:0)
2008 : PAPA161 : h2o_c|pa161_c : 12dgr161_c|pi_c : Phosphatidate phosphatase (n-C16:1)
2009 : LPLIPAL2E180 : 2agpe180_c|h2o_c : g3pe_c|h_c|ocdca_c : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C18:0)
2010 : PAPA161pp : h2o_p|pa161_p : 12dgr161_p|pi_p : Phosphatidate phosphatase (periplasmic, n-C16:1)
2011 : PAPA180 : h2o_c|pa180_c : 12dgr180_c|pi_c : Phosphatidate phosphatase (n-C18:0)
2012 : PAPA180pp : h2o_p|pa180_p : 12dgr180_p|pi_p : Phosphatidate phosphatase (periplasmic, n-C18:0)
2013 : OHPHM : 2ohph_c|amet_c : 2omph_c|ahcys_c|h_c : 2-octaprenyl-6-hydroxyphenol methylase
2014 : OMBZLM : 2ombzl_c|amet_c : 2ommbl_c|ahcys_c|h_c : 2-Octaprenyl-6-methoxy-benzoquinol methylase
2015 : OMCDC : 3c4mop_c|h_c : 4mop_c|co2_c : 2-Oxo-4-methyl-3-carboxypentanoate decarboxylation
2016 : PAPA181 : h2o_c|pa181_c : 12dgr181_c|pi_c : Phosphatidate phosphatase (n-C18:1)
2017 : PAPA181pp : h2o_p|pa181_p : 12dgr181_p|pi_p : Phosphatidate phosphatase (periplasmic, n-C18:1)
2018 : OMMBLHX : 2ommbl_c|o2_c : 2omhmbl_c : 2-Octaprenyl-3-methyl-6-methoxy-1,4-benzoquinol hydroxylase
2019 : LPLIPAL2E181 : 2agpe181_c|h2o_c : g3pe_c|h_c|ocdcea_c : Lysophospholipase L2 (2-acylglycerophosphoethanolamine, n-C18:1)
2020 : OMMBLHX3 : 2ommbl_c|atp_c|h2o_c|nad_c : 2omhmbl_c|adp_c|h_c|nadh_c|pi_c : 2-Octaprenyl-3-methyl-6-methoxy-1,4-benzoquinol hydroxylase (anaerobic)
2021 : PAPPT3 : udcpp_c|ugmda_c : uagmda_c|ump_c : Phospho-N-acetylmuramoyl-pentapeptide-transferase (meso-2,6-diaminopimelate)
2022 : PAPSR : paps_c|trdrd_c : h_c|pap_c|so3_c|trdox_c : Phosphoadenylyl-sulfate reductase (thioredoxin)
2023 : OMPDC : h_c|orot5p_c : co2_c|ump_c : Orotidine-5'-phosphate decarboxylase
2024 : PAPSR2 : grxrd_c|paps_c : grxox_c|h_c|pap_c|so3_c : Phosphoadenylyl-sulfate reductase (glutaredoxin)
2025 : PDE1 : camp_c|h2o_c : amp_c|h_c : 3',5'-cyclic-nucleotide phosphodiesterase
2026 : PDE4 : 35cgmp_c|h2o_c : gmp_c|h_c : 3',5'-cyclic-nucleotide phosphodiesterase
2027 : OMPHHX : 2omph_c|o2_c : 2ombzl_c : 2-octaprenyl-6-methoxyphenol hydroxylase
2028 : OMPHHX3 : 2omph_c|atp_c|h2o_c|nad_c : 2ombzl_c|adp_c|h_c|nadh_c|pi_c : 2-octaprenyl-6-methoxyphenol hydroxylase (anaerobic)
2029 : LPLIPAL2G120 : 2agpg120_c|h2o_c : ddca_c|g3pg_c|h_c : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C12:0)
2030 : OP4ENH : h2o_c|op4en_c : 4h2opntn_c : 2-oxopent-4-enoate hydratase
2031 : OPHBDC : 3ophb_c|h_c : 2oph_c|co2_c : Octaprenyl-hydroxybenzoate decarboxylase
2032 : PDH : coa_c|nad_c|pyr_c : accoa_c|co2_c|nadh_c : Pyruvate dehydrogenase
2033 : PDX5PO2 : nad_c|pdx5p_c : h_c|nadh_c|pydx5p_c : Pyridoxine 5'-phosphate oxidase (anaerboic
2034 : PDX5POi : o2_c|pdx5p_c : h2o2_c|pydx5p_c : Pyridoxine 5'-phosphate oxidase
2035 : PDX5PS : dxyl5p_c|nad_c|phthr_c : co2_c|h2o_c|h_c|nadh_c|pdx5p_c|pi_c : Pyridoxine 5'-phosphate synthase
2036 : OPHHX : 2oph_c|o2_c : 2ohph_c : 2-Octaprenylphenol hydroxylase
2037 : OPHHX3 : 2oph_c|atp_c|h2o_c|nad_c : 2ohph_c|adp_c|h_c|nadh_c|pi_c : 2-Octaprenylphenol hydroxylase (anaerobic)
2038 : OPMEACPD : hpmeACP_c : epmeACP_c|h2o_c : 3-Oxo-pimeloyl-[ACP] methyl ester dehydratase
2039 : OPMEACPR : h_c|nadph_c|opmeACP_c : hpmeACP_c|nadp_c : 3-Oxo-pimeloyl-[ACP] methyl ester reductase
2040 : PDXPP : h2o_c|pdx5p_c : pi_c|pydxn_c : Pyridoxine 5-phosphate phosphatase
2041 : LPLIPAL2G140 : 2agpg140_c|h2o_c : g3pg_c|h_c|ttdca_c : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C14:0)
2042 : PE120abcpp : atp_c|h2o_c|pe120_c : adp_c|h_c|pe120_p|pi_c : Phosphatidylethanolamine transport via ABC system (n-C12:0, periplasm)
2043 : PE140abcpp : atp_c|h2o_c|pe140_c : adp_c|h_c|pe140_p|pi_c : Phosphatidylethanolamine transport via ABC system (n-C14:0, periplasm)
2044 : LPLIPAL2G141 : 2agpg141_c|h2o_c : g3pg_c|h_c|ttdcea_c : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C14:1)
2045 : PE141abcpp : atp_c|h2o_c|pe141_c : adp_c|h_c|pe141_p|pi_c : Phosphatidylethanolamine transport via ABC system (n-C14:1, periplasm)
2046 : PG120abcpp : atp_c|h2o_c|pg120_c : adp_c|h_c|pg120_p|pi_c : Phosphatidylglycerol transport via ABC system (n-C12:0, periplasm)
2047 : PG140abcpp : atp_c|h2o_c|pg140_c : adp_c|h_c|pg140_p|pi_c : Phosphatidylglycerol transport via ABC system (n-C14:0, periplasm)
2048 : LPLIPAL2G160 : 2agpg160_c|h2o_c : g3pg_c|h_c|hdca_c : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C16:0)
2049 : PG141abcpp : atp_c|h2o_c|pg141_c : adp_c|h_c|pg141_p|pi_c : Phosphatidylglycerol transport via ABC system (n-C14:1, periplasm)
2050 : PG160abcpp : atp_c|h2o_c|pg160_c : adp_c|h_c|pg160_p|pi_c : Phosphatidylglycerol transport via ABC system (n-C16:0, periplasm)
2051 : PG161abcpp : atp_c|h2o_c|pg161_c : adp_c|h_c|pg161_p|pi_c : Phosphatidylglycerol transport via ABC system (n-C16:1, periplasm)
2052 : PE160abcpp : atp_c|h2o_c|pe160_c : adp_c|h_c|pe160_p|pi_c : Phosphatidylethanolamine transport via ABC system (n-C16:0, periplasm)
2053 : PE161abcpp : atp_c|h2o_c|pe161_c : adp_c|h_c|pe161_p|pi_c : Phosphatidylethanolamine transport via ABC system (n-C16:1, periplasm)
2054 : PG180abcpp : atp_c|h2o_c|pg180_c : adp_c|h_c|pg180_p|pi_c : Phosphatidylglycerol transport via ABC system (n-C18:0, periplasm)
2055 : LPLIPAL2G161 : 2agpg161_c|h2o_c : g3pg_c|h_c|hdcea_c : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C16:1)
2056 : PG181abcpp : atp_c|h2o_c|pg181_c : adp_c|h_c|pg181_p|pi_c : Phosphatidylglycerol transport via ABC system (n-C18:1, periplasm)
2057 : PE180abcpp : atp_c|h2o_c|pe180_c : adp_c|h_c|pe180_p|pi_c : Phosphatidylethanolamine transport via ABC system (n-C18:0, periplasm)
2058 : PE181abcpp : atp_c|h2o_c|pe181_c : adp_c|h_c|pe181_p|pi_c : Phosphatidylethanolamine transport via ABC system (n-C18:1, periplasm)
2059 : PEAMNOpp : h2o_p|o2_p|peamn_p : h2o2_p|nh4_p|pacald_p : Phenethylamine oxidase
2060 : PEAMNtex : peamn_e : peamn_p : Phenethylamine transport via diffusion (extracellular to periplasm)
2061 : PGAMT : gam1p_c : gam6p_c : Phosphoglucosamine mutase
2062 : PGCD : 3pg_c|nad_c : 3php_c|h_c|nadh_c : Phosphoglycerate dehydrogenase
2063 : PGI : g6p_c : f6p_c : Glucose-6-phosphate isomerase
2064 : LPLIPAL2G180 : 2agpg180_c|h2o_c : g3pg_c|h_c|ocdca_c : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C18:0)
2065 : PGK : 3pg_c|atp_c : 13dpg_c|adp_c : Phosphoglycerate kinase
2066 : PGL : 6pgl_c|h2o_c : 6pgc_c|h_c : 6-phosphogluconolactonase
2067 : PGLYCP : 2pglyc_c|h2o_c : glyclt_c|pi_c : Phosphoglycolate phosphatase
2068 : PGM : 2pg_c : 3pg_c : Phosphoglycerate mutase
2069 : PGMT : g1p_c : g6p_c : Phosphoglucomutase
2070 : PGP120abcpp : atp_c|h2o_c|pgp120_c : adp_c|h_c|pgp120_p|pi_c : Phosphatidylglycerophosphate transport via ABC system (n-C12:0, periplasm)
2071 : PGP140abcpp : atp_c|h2o_c|pgp140_c : adp_c|h_c|pgp140_p|pi_c : Phosphatidylglycerophosphate transport via ABC system (n-C14:0, periplasm)
2072 : PERD : 4per_c|nad_c : h_c|nadh_c|ohpb_c : Erythronate 4-phosphate (4per) dehydrogenase
2073 : PETNT161pp : lipa_p|pe161_p : 12dgr161_p|enlipa_p : Phosphoethanolamine transferase (c-C16:1)
2074 : PETNT181pp : lipa_p|pe181_p : 12dgr181_p|enlipa_p : Phosphoethanolamine transferase (c-C16:1)
2075 : PFK : atp_c|f6p_c : adp_c|fdp_c|h_c : Phosphofructokinase
2076 : PFK_2 : atp_c|tag6p__D_c : adp_c|h_c|tagdp__D_c : Phosphofructokinase
2077 : PFK_3 : atp_c|s7p_c : adp_c|h_c|s17bp_c : Phosphofructokinase (s7p)
2078 : PFL : coa_c|pyr_c : accoa_c|for_c : Pyruvate formate lyase
2079 : PGP141abcpp : atp_c|h2o_c|pgp141_c : adp_c|h_c|pgp141_p|pi_c : Phosphatidylglycerophosphate transport via ABC system (n-C14:1, periplasm)
2080 : PGP160abcpp : atp_c|h2o_c|pgp160_c : adp_c|h_c|pgp160_p|pi_c : Phosphatidylglycerophosphate transport via ABC system (n-C16:0, periplasm)
2081 : PGP161abcpp : atp_c|h2o_c|pgp161_c : adp_c|h_c|pgp161_p|pi_c : Phosphatidylglycerophosphate transport via ABC system (n-C16:1, periplasm)
2082 : LPLIPAL2G181 : 2agpg181_c|h2o_c : g3pg_c|h_c|ocdcea_c : Lysophospholipase L2 (2-acylglycerophosphoglycerol, n-C18:1)
2083 : PGP180abcpp : atp_c|h2o_c|pgp180_c : adp_c|h_c|pgp180_p|pi_c : Phosphatidylglycerophosphate transport via ABC system (n-C18:0, periplasm)
2084 : PGP181abcpp : atp_c|h2o_c|pgp181_c : adp_c|h_c|pgp181_p|pi_c : Phosphatidylglycerophosphate transport via ABC system (n-C18:1, periplasm)
2085 : PLIPA1E181pp : h2o_p|pe181_p : 2agpe181_p|h_p|ocdcea_p : Phospholipase A1 (phosphatidylethanolamine, n-C18:1) (periplasm)
2086 : PGPP120 : h2o_c|pgp120_c : pg120_c|pi_c : Phosphatidylglycerol phosphate phosphatase (n-C14:0)
2087 : LSERDHr : nadp_c|ser__L_c : 2amsa_c|h_c|nadph_c : L-serine dehydrogenase
2088 : PGPP120pp : h2o_p|pgp120_p : pg120_p|pi_p : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C14:0)
2089 : PGPP140 : h2o_c|pgp140_c : pg140_c|pi_c : Phosphatidylglycerol phosphate phosphatase (n-C14:0)
2090 : PLIPA1G120pp : h2o_p|pg120_p : 2agpg120_p|ddca_p|h_p : Phospholipase A1 (phosphatidylglycerol, n-C12:0) (periplasm)
2091 : PLIPA1G140pp : h2o_p|pg140_p : 2agpg140_p|h_p|ttdca_p : Phospholipase A1 (phosphatidylglycerol, n-C14:0) (periplasm)
2092 : PLIPA1G141pp : h2o_p|pg141_p : 2agpg141_p|h_p|ttdcea_p : Phospholipase A1 (phosphatidylglycerol, n-C14:1) (periplasm)
2093 : PLIPA1G160pp : h2o_p|pg160_p : 2agpg160_p|h_p|hdca_p : Phospholipase A1 (phosphatidylglycerol, n-C16:0) (periplasm)
2094 : PLIPA1G161pp : h2o_p|pg161_p : 2agpg161_p|h_p|hdcea_p : Phospholipase A1 (phosphatidylglycerol, n-C16:1) (periplasm)
2095 : PGPP140pp : h2o_p|pgp140_p : pg140_p|pi_p : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C14:0)
2096 : PGPP141 : h2o_c|pgp141_c : pg141_c|pi_c : Phosphatidylglycerol phosphate phosphatase (n-C14:1)
2097 : PGPP141pp : h2o_p|pgp141_p : pg141_p|pi_p : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C14:1)
2098 : PLIPA1G180pp : h2o_p|pg180_p : 2agpg180_p|h_p|ocdca_p : Phospholipase A1 (phosphatidylglycerol, n-C18:0) (periplasm)
2099 : PLIPA1G181pp : h2o_p|pg181_p : 2agpg181_p|h_p|ocdcea_p : Phospholipase A1 (phosphatidylglycerol, n-C18:1) (periplasm)
2100 : PLIPA2A120pp : h2o_p|pa120_p : 1ddecg3p_p|ddca_p|h_p : Phospholipase A2 (phosphatidate, n-C12:0) (periplasm)
2101 : PLIPA2A140pp : h2o_p|pa140_p : 1tdecg3p_p|h_p|ttdca_p : Phospholipase A2 (phosphatidate, n-C14:0) (periplasm)
2102 : PGPP160 : h2o_c|pgp160_c : pg160_c|pi_c : Phosphatidylglycerol phosphate phosphatase (n-C16:0)
2103 : PGPP160pp : h2o_p|pgp160_p : pg160_p|pi_p : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C16:0)
2104 : PGPP161 : h2o_c|pgp161_c : pg161_c|pi_c : Phosphatidylglycerol phosphate phosphatase (n-C16:1)
2105 : PLIPA2A141pp : h2o_p|pa141_p : 1tdec7eg3p_p|h_p|ttdcea_p : Phospholipase A2 (phosphatidate, n-C14:1) (periplasm)
2106 : LYSDC : h_c|lys__L_c : 15dap_c|co2_c : Lysine decarboxylase
2107 : PLIPA2A160pp : h2o_p|pa160_p : 1hdecg3p_p|h_p|hdca_p : Phospholipase A2 (phosphatidate, n-C16:0) (periplasm)
2108 : PLIPA2A161pp : h2o_p|pa161_p : 1hdec9eg3p_p|h_p|hdcea_p : Phospholipase A2 (phosphatidate, n-C16:1) (periplasm)
2109 : PLIPA2A180pp : h2o_p|pa180_p : 1odecg3p_p|h_p|ocdca_p : Phospholipase A2 (phosphatidate, n-C18:0) (periplasm)
2110 : PLIPA2A181pp : h2o_p|pa181_p : 1odec11eg3p_p|h_p|ocdcea_p : Phospholipase A2 (phosphatidate, n-C18:1) (periplasm)
2111 : PGPP161pp : h2o_p|pgp161_p : pg161_p|pi_p : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C16:1)
2112 : PGPP180 : h2o_c|pgp180_c : pg180_c|pi_c : Phosphatidylglycerol phosphate phosphatase (n-C18:0)
2113 : PGPP180pp : h2o_p|pgp180_p : pg180_p|pi_p : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C18:0)
2114 : PGPP181 : h2o_c|pgp181_c : pg181_c|pi_c : Phosphatidylglycerol phosphate phosphatase (n-C18:1)
2115 : PGPP181pp : h2o_p|pgp181_p : pg181_p|pi_p : Phosphatidylglycerol phosphate phosphatase (periplasm, n-C18:1)
2116 : PLIPA2E120pp : h2o_p|pe120_p : 1agpe120_p|ddca_p|h_p : Phospholipase A2 (phosphatidylethanolamine, n-C12:0) (periplasm)
2117 : LYSTRS : atp_c|lys__L_c|trnalys_c : amp_c|lystrna_c|ppi_c : Lysyl-tRNA synthetase
2118 : PLIPA2E140pp : h2o_p|pe140_p : 1agpe140_p|h_p|ttdca_p : Phospholipase A2 (phosphatidylethanolamine, n-C14:0) (periplasm)
2119 : PLIPA2E141pp : h2o_p|pe141_p : 1agpe141_p|h_p|ttdcea_p : Phospholipase A2 (phosphatidylethanolamine, n-C14:1) (periplasm)
2120 : PGSA120 : cdpdddecg_c|glyc3p_c : cmp_c|h_c|pgp120_c : Phosphatidylglycerol synthase (n-C12:0)
2121 : PGSA140 : cdpdtdecg_c|glyc3p_c : cmp_c|h_c|pgp140_c : Phosphatidylglycerol synthase (n-C14:0)
2122 : LYSabcpp : atp_c|h2o_c|lys__L_p : adp_c|h_c|lys__L_c|pi_c : L-lysine transport via ABC system (periplasm)
2123 : PGSA141 : cdpdtdec7eg_c|glyc3p_c : cmp_c|h_c|pgp141_c : Phosphatidylglycerol synthase (n-C14:1)
2124 : PGSA160 : cdpdhdecg_c|glyc3p_c : cmp_c|h_c|pgp160_c : Phosphatidylglycerol synthase (n-C16:0)
2125 : PGSA161 : cdpdhdec9eg_c|glyc3p_c : cmp_c|h_c|pgp161_c : Phosphatidylglycerol synthase (n-C16:1)
2126 : PGSA180 : cdpdodecg_c|glyc3p_c : cmp_c|h_c|pgp180_c : Phosphatidylglycerol synthase (n-C18:0)
2127 : PGSA181 : cdpdodec11eg_c|glyc3p_c : cmp_c|h_c|pgp181_c : Phosphatidylglycerol synthase (n-C18:1)
2128 : PHEMEabcpp : atp_c|h2o_c|pheme_c : adp_c|h_c|pheme_p|pi_c : Protoheme transport via ABC system (periplasm)
2129 : PLIPA2E160pp : h2o_p|pe160_p : 1agpe160_p|h_p|hdca_p : Phospholipase A2 (phosphatidylethanolamine, n-C16:0) (periplasm)
2130 : PLIPA2E161pp : h2o_p|pe161_p : 1agpe161_p|h_p|hdcea_p : Phospholipase A2 (phosphatidylethanolamine, n-C16:1) (periplasm)
2131 : PLIPA2E180pp : h2o_p|pe180_p : 1agpe180_p|h_p|ocdca_p : Phospholipase A2 (phosphatidylethanolamine, n-C18:0) (periplasm)
2132 : PLIPA2E181pp : h2o_p|pe181_p : 1agpe181_p|h_p|ocdcea_p : Phospholipase A2 (phosphatidylethanolamine, n-C18:1) (periplasm)
2133 : PLIPA2G120pp : h2o_p|pg120_p : 1agpg120_p|ddca_p|h_p : Phospholipase A2 (phosphatidylglycerol, n-C12:0) (periplasm)
2134 : PLIPA2G140pp : h2o_p|pg140_p : 1agpg140_p|h_p|ttdca_p : Phospholipase A2 (phosphatidylglycerol, n-C14:0) (periplasm)
2135 : PLIPA2G141pp : h2o_p|pg141_p : 1agpg141_p|h_p|ttdcea_p : Phospholipase A2 (phosphatidylglycerol, n-C14:1) (periplasm)
2136 : PLIPA2G160pp : h2o_p|pg160_p : 1agpg160_p|h_p|hdca_p : Phospholipase A2 (phosphatidylglycerol, n-C16:0) (periplasm)
2137 : PLIPA2G161pp : h2o_p|pg161_p : 1agpg161_p|h_p|hdcea_p : Phospholipase A2 (phosphatidylglycerol, n-C16:1) (periplasm)
2138 : PLIPA2G180pp : h2o_p|pg180_p : 1agpg180_p|h_p|ocdca_p : Phospholipase A2 (phosphatidylglycerol, n-C18:0) (periplasm)
2139 : PHEMEtiex : pheme_p : pheme_e : Protoheme transport irreversible out via diffusion (periplasm to extracellular)
2140 : PHETA1 : akg_c|phe__L_c : glu__L_c|phpyr_c : Phenylalanine transaminase
2141 : PHETRS : atp_c|phe__L_c|trnaphe_c : amp_c|phetrna_c|ppi_c : Phenylalanyl-tRNA synthetase
2142 : PLIPA2G181pp : h2o_p|pg181_p : 1agpg181_p|h_p|ocdcea_p : Phospholipase A2 (phosphatidylglycerol, n-C18:1) (periplasm)
2143 : LYSt2pp : h_p|lys__L_p : h_c|lys__L_c : L-lysine transport in via proton symport (periplasm)
2144 : PMANM : man1p_c : man6p_c : Phosphomannomutase
2145 : PMDPHT : 5aprbu_c|h2o_c : 4r5au_c|pi_c : Pyrimidine phosphatase
2146 : PMEACPE : h2o_c|pmeACP_c : meoh_c|pimACP_c : Pimeloyl-[ACP] methyl ester esterase
2147 : PHEt2rpp : h_p|phe__L_p : h_c|phe__L_c : L-phenylalanine reversible transport via proton symport (periplasm)
2148 : PHEtex : phe__L_e : phe__L_p : L-phenylalanine transport via diffusion (extracellular to periplasm)
2149 : PHYTSpp : h2o_p|minohp_p : inost_p|pi_p : Phytase (periplasm)
2150 : PIt2rpp : h_p|pi_p : h_c|pi_c : Phosphate reversible transport via symport (periplasm)
2151 : PMPK : 4ampm_c|atp_c : 2mahmp_c|adp_c : Phosphomethylpyrimidine kinase
2152 : PNTK : atp_c|pnto__R_c : 4ppan_c|adp_c|h_c : Pantothenate kinase
2153 : PItex : pi_e : pi_p : Phosphate transport via diffusion (extracellular to periplasm)
2154 : LYSt3pp : h_p|lys__L_c : h_c|lys__L_p : L-lysine transport out via proton antiport (cytoplasm to periplasm)
2155 : PIuabcpp : atp_c|h2o_c|pi_p : adp_c|h_c|pi_c : Phosphate transport via ABC system (uptake, periplasm)
2156 : PLIPA1A120pp : h2o_p|pa120_p : 2ddecg3p_p|ddca_p : Phospholipase A1 (phosphatidate, n-C12:0) (periplasm)
2157 : PLIPA1A140pp : h2o_p|pa140_p : 2tdecg3p_p|ttdca_p : Phospholipase A1 (phosphatidate, n-C14:0) (periplasm)
2158 : PLIPA1A141pp : h2o_p|pa141_p : 2tdec7eg3p_p|ttdcea_p : Phospholipase A1 (phosphatidate, n-C14:1) (periplasm)
2159 : PLIPA1A160pp : h2o_p|pa160_p : 2hdecg3p_p|hdca_p : Phospholipase A1 (phosphatidate, n-C16:0) (periplasm)
2160 : PNTOt4pp : na1_p|pnto__R_p : na1_c|pnto__R_c : Pantothenate sodium symporter (periplasm)
2161 : PNTOtex : pnto__R_e : pnto__R_p : Pantothenate transport via diffusion (extracellular to periplasm)
2162 : POAACR : nadh_c|poaac_c : 3amac_c|h2o_c|nad_c : Peroxyaminoacrylate reductase
2163 : POR5 : coa_c|flxso_c|pyr_c : accoa_c|co2_c|flxr_c|h_c : Pyruvate synthase
2164 : POX : h2o_c|pyr_c|q8_c : ac_c|co2_c|q8h2_c : Pyruvate oxidase
2165 : PPA : h2o_c|ppi_c : h_c|pi_c : Inorganic diphosphatase
2166 : PPA2 : h2o_c|pppi_c : h_c|pi_c|ppi_c : Inorganic triphosphatase
2167 : PPAKr : adp_c|ppap_c : atp_c|ppa_c : Propionate kinase
2168 : PLIPA1A161pp : h2o_p|pa161_p : 2hdec9eg3p_p|hdcea_p : Phospholipase A1 (phosphatidate, n-C16:1) (periplasm)
2169 : PLIPA1A180pp : h2o_p|pa180_p : 2odecg3p_p|ocdca_p : Phospholipase A1 (phosphatidate, n-C18:0) (periplasm)
2170 : PLIPA1A181pp : h2o_p|pa181_p : 2odec11eg3p_p|ocdcea_p : Phospholipase A1 (phosphatidate, n-C18:1) (periplasm)
2171 : PPALtex : ppal_e : ppal_p : Propanal transport via diffusion (extracellular to periplasm)
2172 : PPALtpp : ppal_c : ppal_p : Propanal transport via channel (periplasm)
2173 : PLIPA1E120pp : h2o_p|pe120_p : 2agpe120_p|ddca_p|h_p : Phospholipase A1 (phosphatidylethanolamine, n-C12:0) (periplasm)
2174 : PPAt4pp : na1_p|ppa_p : na1_c|ppa_c : Na+/Propionate symporter (periplasm)
2175 : PPAtex : ppa_e : ppa_p : Propionate transport via diffusion
2176 : PPBNGS : 5aop_c : h2o_c|h_c|ppbng_c : Porphobilinogen synthase
2177 : PPC : co2_c|h2o_c|pep_c : h_c|oaa_c|pi_c : Phosphoenolpyruvate carboxylase
2178 : PLIPA1E140pp : h2o_p|pe140_p : 2agpe140_p|h_p|ttdca_p : Phospholipase A1 (phosphatidylethanolamine, n-C14:0) (periplasm)
2179 : PLIPA1E141pp : h2o_p|pe141_p : 2agpe141_p|h_p|ttdcea_p : Phospholipase A1 (phosphatidylethanolamine, n-C14:1) (periplasm)
2180 : PLIPA1E160pp : h2o_p|pe160_p : 2agpe160_p|h_p|hdca_p : Phospholipase A1 (phosphatidylethanolamine, n-C16:0) (periplasm)
2181 : PLIPA1E161pp : h2o_p|pe161_p : 2agpe161_p|h_p|hdcea_p : Phospholipase A1 (phosphatidylethanolamine, n-C16:1) (periplasm)
2182 : PLIPA1E180pp : h2o_p|pe180_p : 2agpe180_p|h_p|ocdca_p : Phospholipase A1 (phosphatidylethanolamine, n-C18:0) (periplasm)
2183 : PPCDC : 4ppcys_c|h_c : co2_c|pan4p_c : Phosphopantothenoylcysteine decarboxylase
2184 : PPCK : atp_c|oaa_c : adp_c|co2_c|pep_c : Phosphoenolpyruvate carboxykinase
2185 : PYDXtex : pydx_e : pydx_p : Pyridoxal transport via diffusion (extracellular)
2186 : PPCSCT : ppcoa_c|succ_c : ppa_c|succoa_c : Propanoyl-CoA: succinate CoA-transferase
2187 : PPGPPDP : h2o_c|ppgpp_c : gdp_c|ppi_c : Guanosine-3',5'-bis(diphosphate) 3'-diphosphatase
2188 : PPK2 : atp_c|ppi_c : adp_c|pppi_c : Polyphosphate kinase
2189 : PPK : atp_c|pi_c : adp_c|ppi_c : Polyphosphate kinase
2190 : PPM : r1p_c : r5p_c : Phosphopentomutase
2191 : PPM2 : 2dr1p_c : 2dr5p_c : Phosphopentomutase 2 (deoxyribose)
2192 : PPNCL2 : 4ppan_c|ctp_c|cys__L_c : 4ppcys_c|cmp_c|h_c|ppi_c : Phosphopantothenate-cysteine ligase
2193 : PPND : nad_c|pphn_c : 34hpp_c|co2_c|nadh_c : Prephenate dehydrogenase
2194 : PPNDH : h_c|pphn_c : co2_c|h2o_c|phpyr_c : Prephenate dehydratase
2195 : PPPGO : o2_c|pppg9_c : h2o_c|ppp9_c : Protoporphyrinogen oxidase (aerobic)
2196 : PPPGO3 : fum_c|pppg9_c : ppp9_c|succ_c : Protoporphyrinogen oxidase (anaerobic)
2197 : PPPNDO : h_c|nadh_c|o2_c|pppn_c : cechddd_c|nad_c : Phenylpropanoate Dioxygenase
2198 : PPPNt2rpp : h_p|pppn_p : h_c|pppn_c : 3-phenylpropionate transport via proton symport, reversible (periplasm)
2199 : PPPNtex : pppn_e : pppn_p : 3-phenylpropionate transport via diffusion (extracellular to periplasm)
2200 : PPS : atp_c|h2o_c|pyr_c : amp_c|h_c|pep_c|pi_c : Phosphoenolpyruvate synthase
2201 : PPTHpp : h2o_p|ppt_p : h2_p|pi_p : Phosphonate hydrogenase (periplasm)
2202 : PPTtex : ppt_e : ppt_p : Phosphonate transport via diffusion (extracellular to periplasm)
2203 : PRAGSr : atp_c|gly_c|pram_c : adp_c|gar_c|h_c|pi_c : Phosphoribosylglycinamide synthase
2204 : PRAIS : atp_c|fpram_c : adp_c|air_c|h_c|pi_c : Phosphoribosylaminoimidazole synthase
2205 : PRAIi : pran_c : 2cpr5p_c : Phosphoribosylanthranilate isomerase (irreversible)
2206 : PRAMPC : h2o_c|prbamp_c : prfp_c : Phosphoribosyl-AMP cyclohydrolase
2207 : PRASCSi : 5aizc_c|asp__L_c|atp_c : 25aics_c|adp_c|h_c|pi_c : Phosphoribosylaminoimidazolesuccinocarboxamide synthase
2208 : PRATPP : h2o_c|prbatp_c : h_c|ppi_c|prbamp_c : Phosphoribosyl-ATP pyrophosphatase
2209 : PRFGS : atp_c|fgam_c|gln__L_c|h2o_c : adp_c|fpram_c|glu__L_c|h_c|pi_c : Phosphoribosylformylglycinamidine synthase
2210 : PRMICI : prfp_c : prlp_c : 1-(5-phosphoribosyl)-5-[(5-phosphoribosylamino)methylideneamino)imidazole-4-carboxamide isomerase
2211 : PROD2 : fad_c|pro__L_c : 1pyr5c_c|fadh2_c|h_c : Proline dehydrogenase
2212 : PROGLYabcpp : atp_c|h2o_c|progly_p : adp_c|h_c|pi_c|progly_c : L-Prolinylglycine (Pro-Gly) transport via ABC system (periplasm)
2213 : PROGLYtex : progly_e : progly_p : L-Prolinylglycine transport via diffusion (extracellular to periplasm)
2214 : PROTRS : atp_c|pro__L_c|trnapro_c : amp_c|ppi_c|protrna_c : Prolyl-tRNA synthetase
2215 : PROabcpp : atp_c|h2o_c|pro__L_p : adp_c|h_c|pi_c|pro__L_c : L-proline transport via ABC system (periplasm)
2216 : PROt2rpp : h_p|pro__L_p : h_c|pro__L_c : L-proline reversible transport via proton symport (periplasm)
2217 : PROt4pp : na1_p|pro__L_p : na1_c|pro__L_c : Na+/Proline-L symporter (periplasm)
2218 : PROtex : pro__L_e : pro__L_p : L-proline transport via diffusion (extracellular to periplasm)
2219 : PRPPS : atp_c|r5p_c : amp_c|h_c|prpp_c : Phosphoribosylpyrophosphate synthetase
2220 : PSCLYSt2pp : h_p|psclys_p : h_c|psclys_c : Psicoselysine transport via proton symport (periplasm)
2221 : PSCLYStex : psclys_e : psclys_p : Psicoselysine transporter via diffusion (extracellular)
2222 : PSCVT : pep_c|skm5p_c : 3psme_c|pi_c : 3-phosphoshikimate 1-carboxyvinyltransferase
2223 : PSD120 : h_c|ps120_c : co2_c|pe120_c : Phosphatidylserine decarboxylase (n-C12:0)
2224 : RNTR4c2 : flxr_c|h_c|utp_c : dutp_c|flxso_c|h2o_c : Ribonucleoside-triphosphate reductase (UTP) (flavodoxin)
2225 : RPE : ru5p__D_c : xu5p__D_c : Ribulose 5-phosphate 3-epimerase
2226 : RPI : r5p_c : ru5p__D_c : Ribose-5-phosphate isomerase
2227 : RZ5PP : 5prdmbz_c|h2o_c : pi_c|rdmbzi_c : Alpha-ribazole 5-phosphate phosphatase
2228 : S2FE2SR : 2fe1s_c|atp_c|h2o_c|sufbcd_c|sufsesh_c : adp_c|h_c|pi_c|sufbcd_2fe2s_c|sufse_c : SUF [2Fe-2S] regeneration
2229 : S2FE2SS : atp_c|fadh2_c|fe2_c|h2o_c|sufbcd_c|sufsesh_c : adp_c|fad_c|h_c|pi_c|sufbcd_2fe2s_c|sufse_c : SUF [2Fe-2S] Synthesis
2230 : S2FE2SS2 : atp_c|fadh2_c|fe2_c|h2o_c|sufbcd_2fe2s_c|sufsesh_c : adp_c|fad_c|h_c|pi_c|sufbcd_2fe2s2_c|sufse_c : SUF [2Fe-2S] Synthesis II
2231 : PSD140 : h_c|ps140_c : co2_c|pe140_c : Phosphatidylserine decarboxylase (n-C14:0)
2232 : PSD141 : h_c|ps141_c : co2_c|pe141_c : Phosphatidylserine decarboxylase (n-C14:1)
2233 : S2FE2ST : h_c|sufbcd_2fe2s_c : 2fe2s_c|sufbcd_c : SUF [2Fe-2S] Transfer
2234 : S4FE4SR : fadh2_c|h_c|sufbcd_2fe2s2_c : fad_c|sufbcd_4fe4s_c : SUF [4Fe-4S] Reduction
2235 : PYDXtpp : pydx_p : pydx_c : Pyridoxal import
2236 : S4FE4ST : h_c|sufbcd_4fe4s_c : 4fe4s_c|sufbcd_c : SUF [4Fe-4S] Transfer
2237 : S7PI : s7p_c : gmhep7p_c : Sedoheptulose 7-phosphate isomerase
2238 : SADH : h2o_c|h_c|sucarg_c : co2_c|nh4_c|sucorn_c : Succinylarginine dihydrolase
2239 : PSD160 : h_c|ps160_c : co2_c|pe160_c : Phosphatidylserine decarboxylase (n-C16:0)
2240 : PYK : adp_c|h_c|pep_c : atp_c|pyr_c : Pyruvate kinase
2241 : PSD161 : h_c|ps161_c : co2_c|pe161_c : Phosphatidylserine decarboxylase (n-C16:1)
2242 : SADT2 : atp_c|gtp_c|h2o_c|so4_c : aps_c|gdp_c|pi_c|ppi_c : Sulfate adenyltransferase
2243 : PYNP2r : pi_c|uri_c : r1p_c|ura_c : Pyrimidine-nucleoside phosphorylase (uracil)
2244 : SARCOX : h2o_c|o2_c|sarcs_c : fald_c|gly_c|h2o2_c : Sarcosine oxidase
2245 : SBTPD : nad_c|sbt6p_c : f6p_c|h_c|nadh_c : Sorbitol-6-phosphate dehydrogenase
2246 : SBTptspp : pep_c|sbt__D_p : pyr_c|sbt6p_c : D-sorbitol transport via PEP:Pyr PTS (periplasm)
2247 : SBTtex : sbt__D_e : sbt__D_p : D-sorbitol transport via diffusion (extracellular to periplasm)
2248 : PSD180 : h_c|ps180_c : co2_c|pe180_c : Phosphatidylserine decarboxylase (n-C18:0)
2249 : PSD181 : h_c|ps181_c : co2_c|pe181_c : Phosphatidylserine decarboxylase (n-C18:1)
2250 : SCYSDS : cys__L_c|sufse_c : ala__L_c|sufsesh_c : SUF Cysteine desulfuration
2251 : PYROX : h_c|nadh_c|o2_c|ura_c : nad_c|uracp_c : Pyrimidine oxygenase
2252 : SDPDS : h2o_c|sl26da_c : 26dap_LL_c|succ_c : Succinyl-diaminopimelate desuccinylase
2253 : SDPTA : akg_c|sl26da_c : glu__L_c|sl2a6o_c : Succinyldiaminopimelate transaminase
2254 : SELCYSS : selnp_c|sertrna_sec_c : h_c|pi_c|sectrna_c : Selenocysteine synthase
2255 : SELGTHR : gthrd_c|h_c|slnt_c : dgslnt_c|gthox_c|h2o_c : Selenate glutathione reductase
2256 : SELGTHR2 : dgslnt_c|h_c|nadph_c : gslnt_c|gthrd_c|nadp_c : Selenate glutathione reductase II
2257 : SELGTHR3 : gslnt_c|nadph_c : gthrd_c|nadp_c|seln_c : Selenate glutathione reductase III
2258 : PSERT : 3php_c|glu__L_c : akg_c|pser__L_c : Phosphoserine transaminase
2259 : PSERtex : pser__L_e : pser__L_p : Phospho-L-serine transport via diffusion (extracellular to periplasm)
2260 : PSP_L : h2o_c|pser__L_c : pi_c|ser__L_c : Phosphoserine phosphatase (L-serine)
2261 : PSP_Lpp : h2o_p|pser__L_p : pi_p|ser__L_p : Phospho-L-serine phosphatase (periplasmic)
2262 : PSSA120 : cdpdddecg_c|ser__L_c : cmp_c|h_c|ps120_c : Phosphatidylserine syntase (n-C12:0)
2263 : SELNPS : atp_c|h2o_c|seln_c : amp_c|pi_c|selnp_c : Selenophosphate synthase
2264 : PYRt2rpp : h_p|pyr_p : h_c|pyr_c : Pyruvate reversible transport via proton symport (periplasm)
2265 : SELR : mql8_c|sel_c : h2o_c|mqn8_c|slnt_c : Selenate reductase
2266 : SELtex : sel_e : sel_p : Selenate transport via diffusion (extracellular to periplasm)
2267 : SELtpp : h_p|sel_p : h_c|sel_c : Selenate transport via proton symport (periplasm)
2268 : PSSA140 : cdpdtdecg_c|ser__L_c : cmp_c|h_c|ps140_c : Phosphatidylserine syntase (n-C14:0)
2269 : PSSA141 : cdpdtdec7eg_c|ser__L_c : cmp_c|h_c|ps141_c : Phosphatidylserine syntase (n-C14:1)
2270 : SEPHCHCS : akg_c|h_c|ichor_c : 2sephchc_c|co2_c : 2-succinyl-5-enolpyruvyl-6-hydroxy-3-cyclohexene-1-carboxylate synthase
2271 : PSSA160 : cdpdhdecg_c|ser__L_c : cmp_c|h_c|ps160_c : Phosphatidylserine syntase (n-C16:0)
2272 : SERASr : atp_c|h_c|ser__L_c : ppi_c|seramp_c : (L-seryl)adenylate synthase
2273 : PYRtex : pyr_e : pyr_p : Pyruvate transport via diffusion (extracellular to periplasm)
2274 : SERAT : accoa_c|ser__L_c : acser_c|coa_c : Serine O-acetyltransferase
2275 : PSSA161 : cdpdhdec9eg_c|ser__L_c : cmp_c|h_c|ps161_c : Phosphatidylserine syntase (n-C16:1)
2276 : PSSA180 : cdpdodecg_c|ser__L_c : cmp_c|h_c|ps180_c : Phosphatidylserine syntase (n-C18:0)
2277 : PSSA181 : cdpdodec11eg_c|ser__L_c : cmp_c|h_c|ps181_c : Phosphatidylserine syntase (n-C18:1)
2278 : PTA2 : pi_c|ppcoa_c : coa_c|ppap_c : Phosphate acetyltransferase
2279 : PTAr : accoa_c|pi_c : actp_c|coa_c : Phosphotransacetylase
2280 : SERD_D : ser__D_c : nh4_c|pyr_c : D-serine deaminase
2281 : SERD_L : ser__L_c : nh4_c|pyr_c : L-serine deaminase
2282 : PTHRpp : h2o_p|thrp_p : pi_p|thr__L_p : Phospho-L-threonine phosphatase (periplasmic)
2283 : PTPATi : atp_c|h_c|pan4p_c : dpcoa_c|ppi_c : Pantetheine-phosphate adenylyltransferase
2284 : SERTRS : atp_c|ser__L_c|trnaser_c : amp_c|ppi_c|sertrna_c : Seryl-tRNA synthetase
2285 : PTRCORNt7pp : orn_c|ptrc_p : orn_p|ptrc_c : Putrescine/ornithine antiporter (periplasm)
2286 : QMO2 : o2_c|q8h2_c : h_c|o2s_c|q8_c : Quinol monooxygenase (Ubiquinol-8)
2287 : PTRCTA : akg_c|ptrc_c : 4abutn_c|glu__L_c : Putrescine Transaminase
2288 : SERTRS2 : atp_c|ser__L_c|trnasecys_c : amp_c|ppi_c|sertrna_sec_c : Seryl-tRNA synthetase (selenocystein)
2289 : SERt2rpp : h_p|ser__L_p : h_c|ser__L_c : L-serine reversible transport via proton symport (periplasm)
2290 : SERt4pp : na1_p|ser__L_p : na1_c|ser__L_c : L-serine via sodium symport (periplasm)
2291 : SERtex : ser__L_e : ser__L_p : L-serine transport via diffusion (extracellular to periplasm)
2292 : SFGTHi : Sfglutth_c|h2o_c : for_c|gthrd_c|h_c : S-Formylglutathione hydralase
2293 : SGDS : h2o_c|sucglu_c : glu__L_c|succ_c : Succinylglutamate desuccinylase
2294 : SGSAD : h2o_c|nad_c|sucgsa_c : h_c|nadh_c|sucglu_c : Succinylglutamic semialdehyde dehydrogenase
2295 : PTRCabcpp : atp_c|h2o_c|ptrc_p : adp_c|h_c|pi_c|ptrc_c : Putrescine transport via ABC system (periplasm)
2296 : PTRCt2pp : h_p|ptrc_p : h_c|ptrc_c : Putrescine transport in via proton symport
2297 : PTRCtex : ptrc_e : ptrc_p : Putrescine transport via diffusion (extracellular to periplasm)
2298 : SHCHCS3 : 2sephchc_c : 2shchc_c|pyr_c : 2-succinyl-6-hydroxy-2,4-cyclohexadiene 1-carboxylate synthase
2299 : QMO3 : mql8_c|o2_c : h_c|mqn8_c|o2s_c : Quinol monooxygenase (menaquinol 8)
2300 : SHCHD2 : dscl_c|nad_c : h_c|nadh_c|scl_c : Sirohydrochlorin dehydrogenase (NAD)
2301 : SHCHF : fe2_c|scl_c : h_c|sheme_c : Sirohydrochlorin ferrochelatase
2302 : PUNP1 : adn_c|pi_c : ade_c|r1p_c : Purine-nucleoside phosphorylase (Adenosine)
2303 : PUNP2 : dad_2_c|pi_c : 2dr1p_c|ade_c : Purine-nucleoside phosphorylase (Deoxyadenosine)
2304 : SHK3Dr : 3dhsk_c|h_c|nadph_c : nadp_c|skm_c : Shikimate dehydrogenase
2305 : QUIN2tex : quin_e : quin_p : Quinate transport via diffusion (extracellular to periplasm)
2306 : SHKK : atp_c|skm_c : adp_c|h_c|skm5p_c : Shikimate kinase
2307 : SHSL1 : cys__L_c|suchms_c : cyst__L_c|h_c|succ_c : O-succinylhomoserine lyase (L-cysteine)
2308 : SKMt2pp : h_p|skm_p : h_c|skm_c : Shikimate transport in via proton symport (periplasm)
2309 : SKMtex : skm_e : skm_p : Shikimate transport via diffusion (extracellular to periplasm)
2310 : SLNTtex : slnt_e : slnt_p : Selenite transport via diffusion (extracellular to periplasm)
2311 : PUNP3 : gsn_c|pi_c : gua_c|r1p_c : Purine-nucleoside phosphorylase (Guanosine)
2312 : PUNP4 : dgsn_c|pi_c : 2dr1p_c|gua_c : Purine-nucleoside phosphorylase (Deoxyguanosine)
2313 : PUNP5 : ins_c|pi_c : hxan_c|r1p_c : Purine-nucleoside phosphorylase (Inosine)
2314 : PUNP6 : din_c|pi_c : 2dr1p_c|hxan_c : Purine-nucleoside phosphorylase (Deoxyinosine)
2315 : QUIN2tpp : quin_p : quin_c : Quinate transport (periplasm)
2316 : PUNP7 : pi_c|xtsn_c : r1p_c|xan_c : Purine-nucleoside phosphorylase (Xanthosine)
2317 : PYAM5PO : h2o_c|o2_c|pyam5p_c : h2o2_c|nh4_c|pydx5p_c : Pyridoxamine 5'-phosphate oxidase
2318 : SLNTtpp : h_p|slnt_p : h_c|slnt_c : Selenite transport via proton symport (periplasm)
2319 : SO2tex : so2_e : so2_p : SO2 transport via diffusion (extracellular to periplasm)
2320 : SO2tpp : so2_p : so2_c : SO2 transport via diffusion (periplasm)
2321 : SO3tex : so3_e : so3_p : Sulfite transport via diffusion (extracellular to periplasm)
2322 : SO4t2pp : h_p|so4_p : h_c|so4_c : Sulfate transport in via proton symport (periplasm to cytoplasm)
2323 : SO4tex : so4_e : so4_p : Sulfate transport via diffusion (extracellular to periplasm)
2324 : PYDAMK : atp_c|pydam_c : adp_c|h_c|pyam5p_c : Pyridoxamine kinase
2325 : PYDAMtex : pydam_e : pydam_p : Pyridoxamine transport via diffusion (extracellular)
2326 : PYDAMtpp : pydam_p : pydam_c : Pyridoxamine import
2327 : PYDXK : atp_c|pydx_c : adp_c|h_c|pydx5p_c : Pyridoxal kinase
2328 : PYDXNK : atp_c|pydxn_c : adp_c|h_c|pdx5p_c : Pyridoxine kinase
2329 : QUINDH : nad_c|quin_c : 3dhq_c|h_c|nadh_c : Quinate dehydrogenase
2330 : PYDXNtex : pydxn_e : pydxn_p : Pyridoxine transport via diffusion (extracellular)
2331 : PYDXNtpp : pydxn_p : pydxn_c : Pyridoxine import
2332 : SOTA : akg_c|sucorn_c : glu__L_c|sucgsa_c : Succinylornithine transaminase
2333 : SPMDAT1 : accoa_c|spmd_c : N1aspmd_c|coa_c|h_c : Spermidine acetyltransferase
2334 : SPMDAT2 : accoa_c|spmd_c : coa_c|h_c|n8aspmd_c : Spermidine acetyltransferase (N8)
2335 : QULNS : dhap_c|iasp_c : h2o_c|pi_c|quln_c : Quinolinate synthase
2336 : SPMDabcpp : atp_c|h2o_c|spmd_p : adp_c|h_c|pi_c|spmd_c : Spermidine transport via ABC system (periplasm)
2337 : PYDXPP : h2o_c|pydx5p_c : pi_c|pydx_c : Pyridoxal 5-phosphate phosphatase
2338 : R15BPK : atp_c|r15bp_c : adp_c|prpp_c : Ribose-1,5-bisphosphokinase
2339 : SPMDt3pp : h_p|spmd_c : h_c|spmd_p : Spermidine transport out via proton antiport (periplasm)
2340 : SPMDtex : spmd_e : spmd_p : Spermidine transport via diffusion (extracellular to periplasm)
2341 : R1PK : atp_c|r1p_c : adp_c|h_c|r15bp_c : Ribose 1-phosphokinase
2342 : SPMS : ametam_c|ptrc_c : 5mta_c|h_c|spmd_c : Spermidine synthase
2343 : SPODM : h_c|o2s_c : h2o2_c|o2_c : Superoxide dismutase
2344 : THMtex : thm_e : thm_p : Thiamine transport via diffusion (extracellular to periplasm)
2345 : THRA2 : athr__L_c : acald_c|gly_c : L-allo-Threonine Aldolase
2346 : THRA : thr__L_c : acald_c|gly_c : Threonine aldolase
2347 : SPODMpp : h_p|o2s_p : h2o2_p|o2_p : Superoxide dismutase
2348 : SSALx : h2o_c|nad_c|sucsal_c : h_c|nadh_c|succ_c : Succinate-semialdehyde dehydrogenase (NAD)
2349 : THRD : nad_c|thr__L_c : 2aobut_c|h_c|nadh_c : L-threonine dehydrogenase
2350 : R5PP : h2o_c|r5p_c : pi_c|rib__D_c : Ribose 5-phosphate phosphatase
2351 : THRD_L : thr__L_c : 2obut_c|nh4_c : L-threonine deaminase
2352 : THRPtex : thrp_e : thrp_p : Phospho-L-threonine transport via diffusion (extracellular to periplasm)
2353 : THRS : h2o_c|phom_c : pi_c|thr__L_c : Threonine synthase
2354 : THRTRS : atp_c|thr__L_c|trnathr_c : amp_c|ppi_c|thrtrna_c : Threonyl-tRNA synthetase
2355 : THRabcpp : atp_c|h2o_c|thr__L_p : adp_c|h_c|pi_c|thr__L_c : L-threonine transport via ABC system (periplasm)
2356 : THRt2pp : h_p|thr__L_c : h_c|thr__L_p : L-threonine efflux transport via proton antiport (periplasm)
2357 : SSALy : h2o_c|nadp_c|sucsal_c : h_c|nadph_c|succ_c : Succinate-semialdehyde dehydrogenase (NADP)
2358 : SUCASPtpp : asp__L_p|succ_c : asp__L_c|succ_p : Succinate:aspartate antiporter (periplasm)
2359 : SUCBZL : atp_c|coa_c|sucbz_c : amp_c|ppi_c|sbzcoa_c : O-succinylbenzoate-CoA ligase
2360 : SUCBZS : 2shchc_c : h2o_c|sucbz_c : O-succinylbenzoate-CoA synthase
2361 : SUCCt2_2pp : h_p|succ_p : h_c|succ_c : Succinate transport via proton symport (2 H) (periplasm)
2362 : SUCCt2_3pp : h_p|succ_p : h_c|succ_c : Succintate transport via proton symport (3 H) (periplasm)
2363 : SUCCt3pp : h_p|succ_c : h_c|succ_p : Succinate transport out via proton antiport (periplasm)
2364 : SUCCtex : succ_e : succ_p : Succinate transport via diffusion (extracellular to periplasm)
2365 : SUCDi : q8_c|succ_c : fum_c|q8h2_c : Succinate dehydrogenase (irreversible)
2366 : SUCFUMtpp : fum_p|succ_c : fum_c|succ_p : Succinate:fumarate antiporter (periplasm)
2367 : SUCMALtpp : mal__L_p|succ_c : mal__L_c|succ_p : Succinate:malate antiporter (periplasm)
2368 : THRt2rpp : h_p|thr__L_p : h_c|thr__L_c : L-threonine reversible transport via proton symport (periplasm)
2369 : THRt4pp : na1_p|thr__L_p : na1_c|thr__L_c : L-threonine  via sodium symport (periplasm)
2370 : THRtex : thr__L_e : thr__L_p : L-threonine transport via diffusion (extracellular to periplasm)
2371 : THYMt3pp : h_p|thym_c : h_c|thym_p : Thymine transport out via proton antiport (periplasm)
2372 : SUCOAS : atp_c|coa_c|succ_c : adp_c|pi_c|succoa_c : Succinyl-CoA synthetase (ADP-forming)
2373 : R5PPpp : h2o_p|r5p_p : pi_p|rib__D_p : Ribose 5-phosphate phosphatase
2374 : SUCRtex : sucr_e : sucr_p : Sucrose transport transport via diffusion (extracellular to periplasm)
2375 : SUCTARTtpp : succ_c|tartr__D_p : succ_p|tartr__D_c : Succinate:D-tartrate antiporter (periplasm)
2376 : THYMtex : thym_e : thym_p : Thymine transport via diffusion (extracellular to periplasm)
2377 : THZPSN3 : atp_c|dhgly_c|dxyl5p_c|h_c|iscssh_c|nadph_c : 4mpetz_c|amp_c|co2_c|h2o_c|iscs_c|nadp_c|ppi_c : Thiazole phosphate synthesis
2378 : R5Ptex : r5p_e : r5p_p : Ribose 5-phosphate transport via diffusion (extracellular to periplasm)
2379 : TKT1 : r5p_c|xu5p__D_c : g3p_c|s7p_c : Transketolase
2380 : SUCptspp : pep_c|sucr_p : pyr_c|suc6p_c : Sucrose transport via PEP:Pyr  (periplasm)
2381 : RBFK : atp_c|ribflv_c : adp_c|fmn_c|h_c : Riboflavin kinase
2382 : SULFACabcpp : atp_c|h2o_c|sulfac_p : adp_c|h_c|pi_c|sulfac_c : Sulfoacetate transport via ABC system (periplasm)
2383 : TKT2 : e4p_c|xu5p__D_c : f6p_c|g3p_c : Transketolase
2384 : RBFSa : 4r5au_c|db4p_c : dmlz_c|h2o_c|pi_c : Riboflavin synthase
2385 : TMAOR1 : h_c|mql8_c|tmao_c : h2o_c|mqn8_c|tma_c : Trimethylamine N-oxide reductase (menaquinol 8)
2386 : TMAOR1pp : h_p|mql8_c|tmao_p : h2o_p|mqn8_c|tma_p : Trimethylamine N-oxide reductase (menaquinol 8) (periplasm)
2387 : TMAOR2 : 2dmmql8_c|h_c|tmao_c : 2dmmq8_c|h2o_c|tma_c : Trimethylamine N-oxide reductase (demethylmenaquinol 8)
2388 : TMAOR2pp : 2dmmql8_c|h_p|tmao_p : 2dmmq8_c|h2o_p|tma_p : Trimethylamine N-oxide reductase (demethylmenaquinol 8) (periplasm)
2389 : TMAOtex : tmao_e : tmao_p : Trimethylamine N-oxide transport via diffusion (extracellular to periplasm)
2390 : SULFACtex : sulfac_e : sulfac_p : Sulfoaceate transport via diffusion (extracellular to periplasm)
2391 : SULR : h_c|nadph_c|so3_c : h2o_c|h2s_c|nadp_c : Sulfite reductase (NADPH2)
2392 : SULabcpp : atp_c|h2o_c|so4_p : adp_c|h_c|pi_c|so4_c : Sulfate transport via ABC system (periplasm)
2393 : T2DECAI : tdec2eACP_c : cdec3eACP_c : Trans-2-decenoyl-ACP isomerase
2394 : TAGURr : altrn_c|nad_c : h_c|nadh_c|tagur_c : Tagaturonate reductase
2395 : TALA : g3p_c|s7p_c : e4p_c|f6p_c : Transaldolase
2396 : TARTD : tartr__L_c : h2o_c|oaa_c : L(+)-tartrate dehydratase
2397 : TARTRDtex : tartr__D_e : tartr__D_p : D-tartrate transport via diffusion (extracellular to periplasm)
2398 : TMAtex : tma_e : tma_p : Trimethylamine transport via diffusion (extracellular to periplasm)
2399 : TMDK1 : atp_c|thymd_c : adp_c|dtmp_c|h_c : Thymidine kinase (ATP:thymidine)
2400 : TMDPP : pi_c|thymd_c : 2dr1p_c|thym_c : Thymidine phosphorylase
2401 : TMDS : dump_c|mlthf_c : dhf_c|dtmp_c : Thymidylate synthase
2402 : TARTRt7pp : succ_c|tartr__L_p : succ_p|tartr__L_c : Tartrate/succinate antiporter (periplasm)
2403 : TARTRtex : tartr__L_e : tartr__L_p : Tartrate transport via diffusion (extracellular to periplasm)
2404 : TMK : atp_c|thm_c : adp_c|h_c|thmmp_c : Thiamine kinase
2405 : RBFSb : dmlz_c : 4r5au_c|ribflv_c : Riboflavin synthase
2406 : TMPK : atp_c|thmmp_c : adp_c|thmpp_c : Thiamine-phosphate kinase
2407 : TMPPP : 2mahmp_c|4mpetz_c|h_c : ppi_c|thmmp_c : Thiamine-phosphate diphosphorylase
2408 : TARTt2_3pp : h_p|tartr__D_p : h_c|tartr__D_c : D-tartrate transport via proton symport (3 H) (periplasm)
2409 : TAUDO : akg_c|o2_c|taur_c : aacald_c|co2_c|h_c|so3_c|succ_c : Taurine dioxygenase
2410 : RBK : atp_c|rib__D_c : adp_c|h_c|r5p_c : Ribokinase
2411 : TAURabcpp : atp_c|h2o_c|taur_p : adp_c|h_c|pi_c|taur_c : Taurine transport via ABC system (periplasm)
2412 : TAURtex : taur_e : taur_p : Taurine transport via diffusion (extracellular to periplasm)
2413 : TPI : dhap_c : g3p_c : Triose-phosphate isomerase
2414 : RBK_L1 : atp_c|rbl__L_c : adp_c|h_c|ru5p__L_c : L-ribulokinase (L-ribulose)
2415 : TCYNTtex : tcynt_e : tcynt_p : Thiocyanate transport via diffusion (extracellular to periplasm)
2416 : TDP : h2o_c|thmpp_c : h_c|pi_c|thmmp_c : Thiamin pyrophosphatase
2417 : TDPADGAT : accoa_c|dtdp4addg_c : coa_c|dtdp4aaddg_c|h_c : DTDP-4-amino-4,6-dideoxy-D-glucose acetyltransferase
2418 : TDPAGTA : dtdp4d6dg_c|glu__L_c : akg_c|dtdp4addg_c : DTDP-4-amino-4,6-dideoxy-D-glucose transaminase
2419 : TDPDRE : dtdp4d6dg_c : dtdp4d6dm_c : DTDP-4-dehydrorhamnose 3,5-epimerase
2420 : TDPDRR : dtdp4d6dm_c|h_c|nadph_c : dtdprmn_c|nadp_c : DTDP-4-dehydrorhamnose reductase
2421 : TPRDCOAS : atp_c|dpcoa_c : 2tpr3dpcoa_c|ade_c : Triphosphoribosyl-dephospho-CoA synthase
2422 : TRDR : h_c|nadph_c|trdox_c : nadp_c|trdrd_c : Thioredoxin reductase (NADPH)
2423 : TRE6PH : h2o_c|tre6p_c : g6p_c|glc__D_c : Trehalose-6-phosphate hydrolase
2424 : TRE6PP : h2o_c|tre6p_c : pi_c|tre_c : Trehalose-phosphatase
2425 : TDPGDH : dtdpglu_c : dtdp4d6dg_c|h2o_c : DTDPglucose 4,6-dehydratase
2426 : TDSK : atp_c|lipidAds_c : adp_c|h_c|lipidA_c : Tetraacyldisaccharide 4'kinase
2427 : TRE6PS : g6p_c|udpg_c : h_c|tre6p_c|udp_c : Alpha,alpha-trehalose-phosphate synthase (UDP-forming)
2428 : RBP4E : ru5p__L_c : xu5p__D_c : L-ribulose-phosphate 4-epimerase
2429 : TREH : h2o_c|tre_c : glc__D_c : Alpha,alpha-trehalase
2430 : TREHpp : h2o_p|tre_p : glc__D_p : Alpha,alpha-trehalase (periplasm)
2431 : TREptspp : pep_c|tre_p : pyr_c|tre6p_c : Trehalose transport via PEP:Pyr PTS (periplasm)
2432 : TDSR1 : dsbcox_p|dsbdrd_c : dsbcrd_p|dsbdox_c : Thiol:disulfide reductase (DsbC)
2433 : TDSR2 : dsbdrd_c|dsbgox_p : dsbdox_c|dsbgrd_p : Thiol:disulfide reductase (DsbG)
2434 : TGBPA : tagdp__D_c : dhap_c|g3p_c : Tagatose-bisphosphate aldolase
2435 : THD2pp : h_p|nadh_c|nadp_c : h_c|nad_c|nadph_c : NAD(P) transhydrogenase (periplasm)
2436 : THDPS : h2o_c|succoa_c|thdp_c : coa_c|sl2a6o_c : Tetrahydrodipicolinate succinylase
2437 : THFAT : h2o_c|methf_c : 5fthf_c|h_c : Tetrahydrofolate aminomethyltransferase
2438 : THIORDXi : h2o2_c|trdrd_c : h2o_c|trdox_c : Hydrogen peroxide reductase (thioredoxin)
2439 : THMDt2pp_copy1 : h_p|thymd_p : h_c|thymd_c : Thymidine transport in via proton symport (periplasm)
2440 : TREtex : tre_e : tre_p : Trehalose transport via diffusion (extracellular to periplasm)
2441 : TRPAS2 : h2o_c|trp__L_c : indole_c|nh4_c|pyr_c : Tryptophanase (L-tryptophan)
2442 : TRPS1 : 3ig3p_c|ser__L_c : g3p_c|h2o_c|trp__L_c : Tryptophan synthase (indoleglycerol phosphate)
2443 : TRPS2 : indole_c|ser__L_c : h2o_c|trp__L_c : Tryptophan synthase (indole)
2444 : TRPS3 : 3ig3p_c : g3p_c|indole_c : Tryptophan synthase (indoleglycerol phosphate)
2445 : TRPTRS : atp_c|trnatrp_c|trp__L_c : amp_c|ppi_c|trptrna_c : Tryptophanyl-tRNA synthetase
2446 : THMDt2pp_copy2 : h_p|thymd_p : h_c|thymd_c : Thymidine transport in via proton symport (periplasm)
2447 : THMDtex : thymd_e : thymd_p : Thymidine transport via diffusion (extracellular to periplasm)
2448 : TRPt2rpp : h_p|trp__L_p : h_c|trp__L_c : L-tryptophan reversible transport via proton symport (periplasm)
2449 : REPHACCOAI : rephaccoa_c : 2oxpaccoa_c : Ring 1,2-epoxyphenylacetyl-CoA isomerase (oxepin-CoA forming)
2450 : TRPtex : trp__L_e : trp__L_p : L-tryptophan transport via diffusion (extracellular to periplasm)
2451 : TRSARr : 2h3oppan_c|h_c|nadh_c : glyc__R_c|nad_c : Tartronate semialdehyde reductase
2452 : TSULabcpp : atp_c|h2o_c|tsul_p : adp_c|h_c|pi_c|tsul_c : Thiosulfate transport via ABC system (periplasm)
2453 : TSULtex : tsul_e : tsul_p : Thiosulfate transport via diffusion (extracellular to periplasm)
2454 : TTDCAtexi : ttdca_e : ttdca_p : Tetradecanoate transport via facilitated irreversible diffusion (extracellular to periplasm)
2455 : TTDCEAtexi : ttdcea_e : ttdcea_p : Tetradecenoate transport via facilitated irreversible diffusion (extracellular to periplasm)
2456 : TTRCYCtex : ttrcyc_e : ttrcyc_p : Tetracycline transport via diffusion (extracellular to periplasm)
2457 : THMabcpp : atp_c|h2o_c|thm_p : adp_c|h_c|pi_c|thm_c : Thiamine transport via ABC system (periplasm)
2458 : TYMtex : tym_e : tym_p : Tyramine transport via diffusion (extracellular to periplasm)
2459 : TYRL : amet_c|nadph_c|tyr__L_c : 4crsol_c|dad_5_c|dhgly_c|h_c|met__L_c|nadp_c : Tyrosine lyase
2460 : TYROXDApp : h2o_p|o2_p|tym_p : 4hoxpacd_p|h2o2_p|nh4_p : Tyramine:oxygen oxidoreductase(deaminating)(flavin-containing) (periplasm)
2461 : TYRPpp : h2o_p|tyrp_p : pi_p|tyr__L_p : Phospho-L-tyrosine phosphatase (periplasmic)
2462 : TYRPtex : tyrp_e : tyrp_p : Phopho-L-tyrosine transport via diffusion (extracellular to periplasm)
2463 : TYRTA : akg_c|tyr__L_c : 34hpp_c|glu__L_c : Tyrosine transaminase
2464 : TYRTRS : atp_c|trnatyr_c|tyr__L_c : amp_c|ppi_c|tyrtrna_c : Tyrosyl-tRNA synthetase
2465 : TYRt2rpp : h_p|tyr__L_p : h_c|tyr__L_c : L-tyrosine reversible transport via proton symport (periplasm)
2466 : TYRtex : tyr__L_e : tyr__L_p : L-tyrosine transport via diffusion (extracellular to periplasm)
2467 : ThDPAT : adp_c|h_c|thmpp_c : athtp_c|pi_c : ThDP adenylyl transferase
2468 : U23GAAT : 3hmrsACP_c|u3hga_c : ACP_c|h_c|u23ga_c : UDP-3-O-(3-hydroxymyristoyl)glucosamine acyltransferase
2469 : UAAGDS : 26dap__M_c|atp_c|uamag_c : adp_c|h_c|pi_c|ugmd_c : UDP-N-acetylmuramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimelate synthetase
2470 : UACGALPpp : h2o_p|udpacgal_p : acgal1p_p|h_p|ump_p : UDP-N-acetyl-D-galactosamine pyrophosphohydrolase (periplasm)
2471 : TTRCYCtpp : h_p|ttrcyc_p : h_c|ttrcyc_e : Tetracycline transport via TolC system
2472 : TUNGSabcpp : atp_c|h2o_c|tungs_p : adp_c|h_c|pi_c|tungs_c : Tungstate transport via ABC system (periplasm)
2473 : TUNGStex : tungs_e : tungs_p : Tungstate transport via diffusion (extracellular to periplasm)
2474 : URIH : h2o_c|uri_c : rib__D_c|ura_c : Uridine hydrolase
2475 : URIK2 : gtp_c|uri_c : gdp_c|h_c|ump_c : Uridine kinase (GTP:Uridine)
2476 : UACGAMPpp : h2o_p|uacgam_p : acgam1p_p|h_p|ump_p : UDP-N-acetyl-D-glucosamine pyrophosphohydrolase (periplasm)
2477 : UACGAMtex : uacgam_e : uacgam_p : UDP-N-acetyl-D-glucosamine transport via diffusion (extracellular to periplasm)
2478 : URIt2pp_copy1 : h_p|uri_p : h_c|uri_c : Uridine transport in via proton symport (periplasm)
2479 : UACMAMO : h2o_c|nad_c|uacmam_c : h_c|nadh_c|uacmamu_c : UDP-N-acetyl-D-mannosamine oxidoreductase
2480 : UAG2E : uacgam_c : uacmam_c : UDP-N-acetylglucosamine 2-epimerase
2481 : UAGAAT : 3hmrsACP_c|uacgam_c : ACP_c|u3aga_c : UDP-N-acetylglucosamine acyltransferase
2482 : URIt2pp_copy2 : h_p|uri_p : h_c|uri_c : Uridine transport in via proton symport (periplasm)
2483 : URItex : uri_e : uri_p : Uridine transport via diffusion (extracellular to periplasm)
2484 : USHD : h2o_c|u23ga_c : h_c|lipidX_c|ump_c : UDP-sugar hydrolase
2485 : UAGCVT : pep_c|uacgam_c : pi_c|uaccg_c : UDP-N-acetylglucosamine 1-carboxyvinyltransferase
2486 : VALTA : akg_c|val__L_c : 3mob_c|glu__L_c : Valine transaminase
2487 : UAGDP : acgam1p_c|h_c|utp_c : ppi_c|uacgam_c : UDP-N-acetylglucosamine diphosphorylase
2488 : RFAMPtex : rfamp_e : rfamp_p : Rifampin transport via diffusion (extracellular to periplasm)
2489 : UAGPT3 : uacgam_c|uagmda_c : h_c|uaagmda_c|udp_c : UDP-N-acetylglucosamine-N-acetylmuramyl-(pentapeptide)pyrophosphoryl-undecaprenol N-acetylglucosamine transferase
2490 : UAMAGS : atp_c|glu__D_c|uama_c : adp_c|h_c|pi_c|uamag_c : UDP-N-acetylmuramoyl-L-alanyl-D-glutamate synthetase
2491 : UAMAS : ala__L_c|atp_c|uamr_c : adp_c|h_c|pi_c|uama_c : UDP-N-acetylmuramoyl-L-alanine synthetase
2492 : VALTRS : atp_c|trnaval_c|val__L_c : amp_c|ppi_c|valtrna_c : Valyl-tRNA synthetase
2493 : VALabcpp : atp_c|h2o_c|val__L_p : adp_c|h_c|pi_c|val__L_c : L-valine transport via ABC system (periplasm)
2494 : VALt2rpp : h_p|val__L_p : h_c|val__L_c : L-valine reversible transport via proton symport (periplasm)
2495 : VALtex : val__L_e : val__L_p : L-valine transport via diffusion (extracellular to periplasm)
2496 : RFAMPtpp : h_p|rfamp_p : h_c|rfamp_e : Rifampin transport via TolC system
2497 : VPAMTr : 3mob_c|ala__L_c : pyr_c|val__L_c : Valine-pyruvate aminotransferase
2498 : WCOS : h_c|mptamp_c|tungs_c : amp_c|cu2_c|h2o_c|wco_c : Tungsten pterin cofactor synthase
2499 : UAPGR : h_c|nadph_c|uaccg_c : nadp_c|uamr_c : UDP-N-acetylenolpyruvoylglucosamine reductase
2500 : UDCPDP : h2o_c|udcpdp_c : h_c|pi_c|udcpp_c : Undecaprenyl-diphosphatase
2501 : UDCPDPS : frdp_c|ipdp_c : ppi_c|udcpdp_c : Undecaprenyl diphosphate synthase
2502 : X5PL3E : xu5p__L_c : ru5p__L_c : L-xylulose 5-phosphate 3-epimerase
2503 : RHAT1 : dtdprmn_c|kphphhlipa_c : dtdp_c|h_c|icolipa_c : Rhamnosyltransferase I (LPS core biosynthesis)
2504 : XAND : h2o_c|nad_c|xan_c : h_c|nadh_c|urate_c : Xanthine dehydrogenase
2505 : XANt2pp : h_p|xan_p : h_c|xan_c : Xanthine transport in via proton symport (periplasm)
2506 : UDCPDPpp : h2o_p|udcpdp_p : h_p|pi_p|udcpp_p : Undecaprenyl-diphosphatase (periplasm)
2507 : UDCPPtppi : udcpp_p : udcpp_c : Undecaprenyl phosphate transport (cytoplasm to periplasm)
2508 : RHCCE : rhcys_c : dhptd_c|hcys__L_c : S-ribosylhomocysteine cleavage enzyme
2509 : UDPACGALtex : udpacgal_e : udpacgal_p : UDP-N-acetyl-D-galactosamine transport via diffusion (extracellular to periplasm)
2510 : UDPG4E : udpg_c : udpgal_c : UDPglucose 4-epimerase
2511 : UDPGALM : udpgal_c : udpgalfur_c : UDPgalactopyranose mutase
2512 : UDPGALPpp : h2o_p|udpgal_p : gal1p_p|h_p|ump_p : UDPgalactose pyrophosphohydrolase
2513 : UDPGALtex : udpgal_e : udpgal_p : UDPgalactose transport via diffusion (extracellular to periplasm)
2514 : XANtex : xan_e : xan_p : Xanthine transport via diffusion (extracellular to periplasm)
2515 : XANtpp : xan_p : xan_c : Xanthine reversible transport (periplasm)
2516 : XMPtex : xmp_e : xmp_p : XMP transport via diffusion (extracellular to periplasm)
2517 : XPPT : prpp_c|xan_c : ppi_c|xmp_c : Xanthine phosphoribosyltransferase
2518 : XTSNH : h2o_c|xtsn_c : rib__D_c|xan_c : Xanthosine hydrolase
2519 : XTSNt2rpp : h_p|xtsn_p : h_c|xtsn_c : Xanthosine transport via proton symport (periplasm)
2520 : XTSNtex : xtsn_e : xtsn_p : Xanthosine transport via diffusion (extracellular to periplasm)
2521 : XYLI1 : xyl__D_c : xylu__D_c : Xylose isomerase
2522 : XYLI2 : glc__D_c : fru_c : Xylose isomerase
2523 : RIBabcpp : atp_c|h2o_c|rib__D_p : adp_c|h_c|pi_c|rib__D_c : D-ribose transport via ABC system (periplasm)
2524 : XYLK : atp_c|xylu__D_c : adp_c|h_c|xu5p__D_c : Xylulokinase
2525 : XYLK2 : atp_c|xylu__L_c : adp_c|h_c|xu5p__L_c : L-xylulokinase
2526 : UDPGD : h2o_c|nad_c|udpg_c : h_c|nadh_c|udpglcur_c : UDPglucose 6-dehydrogenase
2527 : RIBtex : rib__D_e : rib__D_p : Ribose transport via diffusion (extracellular to periplasm)
2528 : UDPGDC : nad_c|udpglcur_c : co2_c|nadh_c|udpLa4o_c : UDP-glucuronate C-4'' decarboxylase
2529 : UDPGLCURtex : udpglcur_e : udpglcur_p : UDP-D-glucuronate transport via diffusion (extracellular to periplasm)
2530 : XYLUt2pp : h_p|xylu__L_p : h_c|xylu__L_c : L-xylulose transport in via proton symport (periplasm)
2531 : UDPGPpp : h2o_p|udpg_p : g1p_p|h_p|ump_p : UDPglucose pyrophosphohydrolase
2532 : XYLUtex : xylu__L_e : xylu__L_p : L-xylulose transport via diffusion (extracellular to periplasm)
2533 : RMI : rmn_c : rml_c : L-rhamnose isomerase
2534 : XYLabcpp : atp_c|h2o_c|xyl__D_p : adp_c|h_c|pi_c|xyl__D_c : D-xylose transport via ABC system (periplasm)
2535 : XYLt2pp : h_p|xyl__D_p : h_c|xyl__D_c : D-xylose transport in via proton symport (periplasm)
2536 : UDPGtex : udpg_e : udpg_p : UDPglucose transport via diffusion (extracellular to periplasm)
2537 : UDPKAAT : glu__L_c|udpLa4o_c : akg_c|udpLa4n_c : UDP-4''-ketopentose:UDP-4-amino-4-deoxy-L-arabinose aminotransferase
2538 : XYLtex : xyl__D_e : xyl__D_p : D-xylose transport via diffusion (extracellular to periplasm)
2539 : ZN2abcpp : atp_c|h2o_c|zn2_c : adp_c|h_c|pi_c|zn2_p : Zinc (Zn+2) ABC transporter, efflux (periplasm)
2540 : UGLCURPpp : h2o_p|udpglcur_p : glcur1p_p|h_p|ump_p : UDP-D-glucuronate pyrophosphohydrolase (periplasm)
2541 : RMK : atp_c|rml_c : adp_c|h_c|rml1p_c : Rhamnulokinase
2542 : UGLT : gal1p_c|udpg_c : g1p_c|udpgal_c : UDPglucose--hexose-1-phosphate uridylyltransferase
2543 : ZN2t3pp : h_p|zn2_c : h_c|zn2_p : Zinc (Zn+2) transport out via proton antiport (periplasm)
2544 : ZN2tpp : zn2_p : zn2_c : Zinc transport in via permease (no H+)
2545 : ZNabcpp : atp_c|h2o_c|zn2_p : adp_c|h_c|pi_c|zn2_c : Zinc (Zn+2) transport via ABC system (periplasm)
2546 : Zn2tex : zn2_e : zn2_p : Zinc (Zn+2) transport via diffusion (extracellular to periplasm)
2547 : UGLYCH : h2o_c|h_c|urdglyc_c : co2_c|glx_c|nh4_c : Ureidoglycolate hydrolase
2548 : UGMDDS : alaala_c|atp_c|ugmd_c : adp_c|h_c|pi_c|ugmda_c : UDP-N-acetylmuramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimeloyl-D-alanyl-D-alanine synthetase
2549 : UHGADA : h2o_c|u3aga_c : ac_c|u3hga_c : UDP-3-O-acetylglucosamine deacetylase
2550 : ULA4NFT : 10fthf_c|udpLa4n_c : h_c|thf_c|udpLa4fn_c : UDP-L-Ara4N formyltransferase
2551 : RMNtex : rmn_e : rmn_p : L-rhamnose transport via diffusion (extracellular to periplasm)
2552 : ULA4Ntppi : uLa4n_c : uLa4n_p : Transport (cytoplasm to periplasm)
2553 : UM3PL : LalaDgluMdap_c|atp_c|uamr_c : adp_c|h_c|pi_c|ugmd_c : UDP-N-acetylmuramate:L-alanyl-gamma-D-glutamyl-meso-diaminopimelate ligase
2554 : UM4PCP : h2o_c|um4p_c : ala__D_c|ugmd_c : UDP-N-acetylmuramoyl-L-alanyl-D-gamma-glutamyl-meso-2,6-diaminopimelate-D-alanine L,D-carboxypeptidase
2555 : UM4PL : LalaDgluMdapDala_c|atp_c|uamr_c : adp_c|h_c|pi_c|um4p_c : UDP-N-acetylmuramate:L-alanyl-gamma-D-glutamyl-meso-diaminopimelate-D-alanine ligase
2556 : UMPK : atp_c|ump_c : adp_c|udp_c : UMP kinase
2557 : UMPtex : ump_e : ump_p : UMP transport via diffusion (extracellular to periplasm)
2558 : UPLA4FNF : h2o_c|uLa4fn_c : for_c|uLa4n_c : Undecaprenyl phosphate-L-Ara4FN formylase
2559 : RMNtpp : h_p|rmn_p : h_c|rmn_c : L-rhamnose transport via proton symport (periplasm)
2560 : UPLA4FNT : udcpp_c|udpLa4fn_c : uLa4fn_c|udp_c : Undecaprenyl phosphate-L-Ara4FN transferase
2561 : UPP3MT : amet_c|uppg3_c : ahcys_c|dscl_c|h_c : Uroporphyrinogen methyltransferase
2562 : UPP3S : hmbil_c : h2o_c|uppg3_c : Uroporphyrinogen-III synthase
2563 : RMPA : rml1p_c : dhap_c|lald__L_c : Rhamnulose-1-phosphate aldolase
2564 : UPPDC1 : h_c|uppg3_c : co2_c|cpppg3_c : Uroporphyrinogen decarboxylase (uroporphyrinogen III)
2565 : UPPRT : prpp_c|ura_c : ppi_c|ump_c : Uracil phosphoribosyltransferase
2566 : RNDR1 : adp_c|trdrd_c : dadp_c|h2o_c|trdox_c : Ribonucleoside-diphosphate reductase (ADP)
2567 : URACPAH : h2o_c|uracp_c : cbm_c|h_c|poaac_c : Peroxyureidoacrylate hydrolase
2568 : URAt2pp_copy1 : h_p|ura_p : h_c|ura_c : Uracil transport in via proton symport (periplasm)
2569 : RNDR1b : adp_c|grxrd_c : dadp_c|grxox_c|h2o_c : Ribonucleoside-diphosphate reductase (ADP) (glutaredoxin)
2570 : URAt2pp_copy2 : h_p|ura_p : h_c|ura_c : Uracil transport in via proton symport (periplasm)
2571 : URAtex : ura_e : ura_p : Uracil transport via diffusion (extracellular to periplasm)
2572 : RNDR2 : gdp_c|trdrd_c : dgdp_c|h2o_c|trdox_c : Ribonucleoside-diphosphate reductase (GDP)
2573 : URDGLYCD : nad_c|urdglyc_c : h_c|nadh_c|oxur_c : Ureidoglycolate dehydrogenase
2574 : UREAtex : urea_e : urea_p : Urea transport via diffusion (extracellular to periplasm)
2575 : RNDR2b : gdp_c|grxrd_c : dgdp_c|grxox_c|h2o_c : Ribonucleoside-diphosphate reductase (GDP) (glutaredoxin)
2576 : UREAtpp : urea_p : urea_c : Urea transport via facilitate diffusion (periplasm)
2577 : RNDR3 : cdp_c|trdrd_c : dcdp_c|h2o_c|trdox_c : Ribonucleoside-diphosphate reductase (CDP)
2578 : RNDR3b : cdp_c|grxrd_c : dcdp_c|grxox_c|h2o_c : Ribonucleoside-diphosphate reductase (CDP) (glutaredoxin)
2579 : RNDR4 : trdrd_c|udp_c : dudp_c|h2o_c|trdox_c : Ribonucleoside-diphosphate reductase (UDP)
2580 : RNDR4b : grxrd_c|udp_c : dudp_c|grxox_c|h2o_c : Ribonucleoside-diphosphate reductase (UDP) (glutaredoxin)
2581 : RNTR1c2 : atp_c|flxr_c|h_c : datp_c|flxso_c|h2o_c : Ribonucleoside-triphosphate reductase (ATP) (flavodoxin)
2582 : RNTR2c2 : flxr_c|gtp_c|h_c : dgtp_c|flxso_c|h2o_c : Ribonucleoside-triphosphate reductase (GTP) (flavodoxin)
2583 : RNTR3c2 : ctp_c|flxr_c|h_c : dctp_c|flxso_c|h2o_c : Ribonucleoside-triphosphate reductase (CTP) (flavodoxin)
```