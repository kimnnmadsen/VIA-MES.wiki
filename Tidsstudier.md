# Manuelle tidsstudier

Der er lavet 3 forskellige målinger på [BB-Super](BB-Super) hvor resultatet blev følgende for den sidste måling der var den mest retvisende i forhold til forstyrrelser på linjen og relativ præcis tidtagning:
| Station | Sluttid [sek] | Process Tid [sek] | Transport Tid [sek] | Total Station [sek] |
| ------- | ------------- | ----------------- | ------------------- | ------------------- |
| Front Cover | 14,22 | 2,2 | 12 | 14,22 | 
| iDrill | 36,06 | 10,12 | 11,72 | 21,84 |
| Robot | 135,62 | 85,39 | 14,17 | 99,56 |
| Camera Check | 164,02 | 3,19 | 25,21 | 28,4 | 
| Manuel Back Cover | 180,67 | 6,28 | 10,37 | 16,65 |
| Extract Finished WP | 200 | 7,48 | 11,85 | 19,33 |

I forhold til de målinger der blevet lavet var der omkring 2-3 sekunder på Operationerne Front Cover og Camera Check.
Transport tid mellem de forskellige stationer var omkring 11-13 sekunder. Bortset fra Camera Check på omkring 25 sek hvor den er længere da den kommer fra robotten som har lidt længere route.
De manuelle stationer tog omkring mellem 6 og 7 sekunder alt efter hvor hurtig operatøren var og indlæsnings tiden på HMIet. 
Disse Operationer blev også flyttet til Station 2 og 8 fra 6 og 7, for at optimere i forhold til transport. I det store er det ikke den store ændring da falskehalsen er Robotten men det gav en kortere total tid da transport tiden blev reduceret markant til de 2 manuelle stationer.
Drilling var omkring 10 sekunders Operationstid med drilling for og bag.
Robotten var den aboslut længste på omkring 85 sekunder. Som efterfølgende blev brugt til at definere produktions tiden.

# Sammenligning mellem Manuelle og maskinaflæste
Der hentet data fra MES4 med efterfølgende analyse i forhold til de manuelle tidsstudier
[OrderPosSteps.csv](https://github.com/kimnnmadsen/VIA-MES/files/8561252/OrderPosSteps.csv)

| Station | Process Tid [sek] | - |  Transport Tid [sek] | - | Total Station [sek] | - |
| ------- | ----------------- | - | -------------------- | - | ------------------- | - |
|         | Manuel | Digital | Manuel | Digital | Manuel | Digital |
| Front Cover | 2,22 | 2 | 12 | 12 | 14,22 | 14 |
| Drilling | 10,12 | 8 | 11,72 | 12 | 21,84 | 20 |
| Robot | 85,39 | 84 | 14,17 | 16 | 99,56 | 100 | 
| Camera Check | 3,19 | 1 | 25,21 | 27 | 28,4 | 28 |
| Manuel Back Cover | 6,28 | 6 | 10,37 | 12 | 16,65 | 18 |
| Extract Finished WP | 7,48 | 7 | 11,85 | 12 | 19,33 | 19 |
| Total | 114,68 | 108 | 85,32 | 91 | 200 | 199 |

Der er en lille afvigelse i forhold til det som er målt manuelt og det som systemet har målt, eftersom det er svært at matche hvornår systemet starter sin måling og hvornår man starter den manuelle måling. Total tiden var næsten det sammen med en afvigelse på 1 sek.


| Station | Process Tid [sek] | - |  Transport Tid [sek] | - |
| ------- | ----------------- | - | -------------------- | - |
|         | Før | Tilrettet | Før | Tilrettet |
| Front Cover |  | 2 |  | 12 | | 14 |
| Drilling |  | 8 | | 12 | | 20 |
| Robot |  | 85 | | 16 | | 100 | 
| Camera Check |  | 1 |  | 27 | | 28 |
| Manuel Back Cover |  | 6 | | 12 |
| Extract Finished WP |  | 7 | | 12 |
| Total |  | 109 |  | 91 |

[FESTO-Tidsstudier.xlsx](https://github.com/kimnnmadsen/VIA-MES/files/8562110/FESTO-Tidsstudier.xlsx)

