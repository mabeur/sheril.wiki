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


# Calcul en fonction du niveau

Nom Complet | _Formules_
--- | ---
seuil | _=seuilBase*INT((POWER(niveau;2)+POWER(MAX(modifSeuil;1);2)))_
dmgSpa | _=INT(IF(dmgSpaBase=0;0;dmgSpaBase*Niveau*(LN(1*met+1*min+1*org+0,01*cen)+1)))_
dmgPla | _=INT(IF(dmgPlaBase=0;0;dmgPlaBase*Niveau*(LN(1*met+1*min+1*org+0,01*cen)+1)))_
protec| _=INT(IF(protecBase=0;0;protecBase*Niveau*(LN(1*met+1*min+1*org+0,01*cen)+1)))_
fiab| _=MIN(fiabBase+INT(LN(1+niveau));100)_
met | _=IF(metBase=0;0;INT(LN((1+niveau)))+metBase)_
min | _=IF(minBase=0;0;INT(LN((1+niveau)))+minBase)_
org | _=IF(orgBase=0;0;INT(LN((1+niveau)))+orgBase)_
cen | _=INT(niveau*2+modifSupport)_
ton | _=INT(tonBase+0,1*niveau+modifSupport)_
modifSupport | _=(0,1*prodSc+0,01*prodRech+0,1*prodMet+0,1*prodMin+0,1*prodOrg+0,1*prop+0,1*repaSc+0,1*structure+0,1*detection)/(1+0,01*niveau)_
modifSeuil | _=(1*dmgSpa+1*dmgPla+1*protec+0,01*fiab+0,1*prodSc+0,01*prodRech+0,1*prodMet+0,1*prodMin+0,1*prodOrg+0,1*prop+0,1*repaSc+0,1*structure+0,1*detection)/(1*min+1*met+1*org+0,01*cen+0,005*ton)_

Nom Complet | _Formules (en cours de validation)_
--- | ---
prodSc | _=INT(IF(prodScBase=0;0;prodScBase*niveau*(LN(1*min+1*met+1*org)+1)))_
prodMet | _=INT(IF(prodMetBase=0;0;prodMetBase*niveau*(LN(1*min+1*met+1*org)+1)))_
prodMin | _=INT(IF(prodMinBase=0;0;prodMinBase*niveau*(LN(1*min+1*met+1*org)+1)))_
prodOrg | _=INT(IF(prodOrgBase=0;0;prodOrgBase*niveau*(LN(1*min+1*met+1*org)+1)))_
prop| _=INT(IF(propBase=0;0;prop*niveau*(LN(1*min+1*met+1*org)+1)))_
repaSc | _=INT(IF(repaScBase=0;0;repaScBase*niveau*(LN(1*min+1*met+1*org)+1)))_
prodRech | _=INT(IF(prodRechBase=0;0;prodRech*niveau*(LN(1*min+1*met+1*org)+1)))_
Tonnage Maximum (Nacelle) | _voir tableau spécifique_
Portée Radar | _voir tableau spécifique_