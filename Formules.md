# Caractéristiques de base

Nom Complet | _code_
--- | ---
Seuil Technologique | _seuilBase_
Dommage Spatial | _dmgSpaBase_
Dommage Planétaire | _dmgPlaBase_
Protection | _protecBase_
Fiablitité | _fiabBase_
Coût Métaux | _metBase_
Coût Minéraux | _minBase_
Coût Organiques | _orgBase_
Coût Centaures | _cenBase_
Tonnage | _tonBase_

Nom Complet | _Code_
--- | ---
Capacité Production de Vaisseaux | _prodScBase_
Capacité Production de Métaux | _prodMetBase_
Capacité Production de Minéraux | _prodMinBase_
Capacité Production de Fibres | _prodOrgBase_
Propulsion | _propBase_
Capacité Réparation de Vaisseaux | _repaScBase_
Génération de points de recherche | _prodRechBase_
Tonnage Maximum (Nacelle) | _structureBase_
Portée Radar | _detectionBase_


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