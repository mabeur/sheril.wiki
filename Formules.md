# Caractéristiques de base

Nom Complet | _code_ | coeff
--- | --- | ---
Seuil Technologique | _seuilBase_ | coeffSeuil = 0
Dommage Spatial | _dmgSpaBase_ | coeffDmgSpa = 1
Dommage Planétaire | _dmgPlaBase_ | coeffDmgPla = 1
Protection | _protecBase_ | coeffProtec = 1
Fiablitité | _fiabBase_ | coeffFiab = 0,01
Coût Métaux | _metBase_ | coeffMet = 1
Coût Minéraux | _minBase_ | coeffMin = 1
Coût Organiques | _orgBase_ | coeffOrg = 1
Coût Centaures | _cenBase_ | coeffCen = 0,01
Tonnage | _tonBase_ | coeffTon = 0,005

Nom Complet | _Code_ | coeff
--- | --- | ---
Capacité Production de Vaisseaux | _prodScBase_ | coeffProdSc = 0,1
Capacité Production de Métaux | _prodMetBase_ | coeffProdMet = 0,1
Capacité Production de Minéraux | _prodMinBase_ | coeffProdMin = 0,1
Capacité Production de Fibres | _prodOrgBase_ | coeffProdOrg = 0,1
Propulsion | _propBase_ | coeffProp = 0,1
Capacité Réparation de Vaisseaux | _repaScBase_ | coeffRepaSc = 0,1
Génération de points de recherche | _prodRechBase_ | coeffProdRech = 0,01
Tonnage Maximum (Nacelle) | _structureBase_ | coeffStructure = 0,1
Portée Radar | _detectionBase_ | coeffDetection = 0,1

# Caractéristiques modifiées
Code | _Formule_
--- | ---
seuilModif | _=seuil x coeffSeuil_
dmgSpaModif | _=dmgSpa x coeffDmgSpa_
dmgPlaModif | _=dmgPla x coeffDmgPla_
protecModif| _=protec x coeffProtec_
fiabModif| _=fiab x coeffFiab_
metModif | _=met x coeffMet_
minModif | _=min x coeffMin_
orgModif | _=org x coeffOrg_
cenModif | _=cen x coeffCen_
tonModif | _=ton x coeffTon_
prodScModif | _=prodSc x coeffProdSc_
prodMetModif | _=prodMet x coeffProdMet_
prodMinModif | _=prodMin x coeffProdMin_
prodOrgModif | _=prodOrg x coeffProdOrg_
propModif | _=prop x coeffProp_
repaScModif | _=repaSc x coeffRepaSc_
prodRechModif | _=prodRech x coeffProdRech_
structureModif | _=structure x coeffStructure_
detectionModif | _=detection x coeffDetection_
resourcesModif | _=metModif +minModif +orgModif + cenModif_
supportModif | _=(prodScModif + +prodRechModif + +prodMetModif + + prodMinModif + prodOrgModif + + propModif + repaScModif + structureModif + detectionModif )_
seuilModif | _=(dmgSpaModif + dmgPlaModif + protecModif + fiabModif + supportModif)/(resourcesModif + tonModif)_

# Calcul en fonction du niveau

Nom Complet | _Formules_
--- | ---
seuil | _=seuilBase x INT((POWER(niveau;2)+POWER(MAX(seuilModif;1);2)))_
dmgSpa | _=INT(IF(dmgSpaBase=0;0;dmgSpaBase x Niveau x (LN(resourcesModif)+1)))_
dmgPla | _=INT(IF(dmgPlaBase=0;0;dmgPlaBase x Niveau x (LN(resourcesModif)+1)))_
protec| _=INT(IF(protecBase=0;0;protecBase x Niveau x (LN(resourcesModif)+1)))_
fiab| _=MIN(fiabBase + INT(LN(1 + niveau));100)_
met | _=IF(metBase=0;0;INT(LN((1 + niveau))) + metBase)_
min | _=IF(minBase=0;0;INT(LN((1 + niveau))) + minBase)_
org | _=IF(orgBase=0;0;INT(LN((1 + niveau))) + orgBase)_
cen | _=INT(niveau x 2 + modifSupport)_
ton | _=INT(tonBase + 0,1 x niveau + supportModif/(1+ 0,01 x niveau))_


Nom Complet | _Formules (en cours de validation)_
--- | ---
prodSc | _=INT(IF(prodScBase=0;0;prodScBase x niveau x (LN(resourcesModif) + 1)))_
prodMet | _=INT(IF(prodMetBase=0;0;prodMetBase x niveau x (LN(resourcesModif) + 1)))_
prodMin | _=INT(IF(prodMinBase=0;0;prodMinBase x niveau x (LN(resourcesModif) + 1)))_
prodOrg | _=INT(IF(prodOrgBase=0;0;prodOrgBase x niveau x (LN(resourcesModif) + 1)))_
prop| _=INT(IF(propBase=0;0;prop x niveau x (LN(resourcesModif) + 1)))_
repaSc | _=INT(IF(repaScBase=0;0;repaScBase x niveau x (LN(resourcesModif) + 1)))_
prodRech | _=INT(IF(prodRechBase=0;0;prodRech x niveau x (LN(resourcesModif) + 1)))_
structure | _voir tableau spécifique_
detection | _voir tableau spécifique_