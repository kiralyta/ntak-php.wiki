Namespace of the enums:

``` php
namespace Kiralyta\Ntak\Enums;
```

You can use the ```values()``` static method on any of the enums, in order to get the available values.

### NTAKAmount

| name      | value ***string*** |
| --------  | ---------          |
| DARAB     | darab              |
| LITER     | liter              |
| KILOGRAMM | kilogramm          |
| EGYSEG    | egyseg             |

### NTAKCategory

| name                      | value ***string***                       |
| --------                  | -----------------                        |
| ETEL                      | Étel                                     |
| ALKMENTESITAL_HELYBEN     | Helyben készített alkoholmentes ital     |
| ALKMENTESITAL_NEM_HELYBEN | Nem helyben készített alkoholmentes ital |
| ALKOHOLOSITAL             | Alkoholos Ital                           |
| EGYEB                     | Egyéb                                    |

### NTAKSubcategory

| name                      | value ***string***                              |
| --------                  | ---------                                       |
| REGGELI                   | reggeli                                         |
| SZENDVICS                 | szendvics                                       |
| ELOETEL                   | előétel                                         |
| LEVES                     | leves                                           |
| FOETEL                    | főétel                                          |
| KORET                     | köret                                           |
| SAVANYUSAG_SALATA         | savanyúság/saláta                               |
| KOSTOLO                   | kóstolóétel, kóstolófalat                       |
| PEKSUTEMENY               | péksütemény, pékáru                             |
| DESSZERT                  | desszert                                        |
| SNACK                     | snack                                           |
| FOETEL_KORETTEL           | főétel körettel                                 |
| ETELCSOMAG                | ételcsomag                                      |
| EGYEB                     | egyéb                                           |
| VIZ                       | víz                                             |
| LIMONADE_SZORP_FACSART    | limonádé / szörp / frissen facsart ital         |
| ALKOHOLMENTES_KOKTEL      | alkoholmentes koktél, alkoholmentes kevert ital |
| TEA_FORROCSOKOLADE        | tea, forrócsoki és egyéb tejalapú italok        |
| ITALCSOMAG                | italcsomag                                      |
| KAVE                      | kávé                                            |
| ROSTOS_UDITO              | rostos üdítő                                    |
| SZENSAVAS_UDITO           | szénsavas üdítő                                 |
| SZENSAVMENTES_UDITO       | szénsavmentes üdítő                             |
| KOKTEL                    | koktél, kevert ital                             |
| LIKOR                     | likőr                                           |
| PARLAT                    | párlat                                          |
| SOR                       | sör                                             |
| BOR                       | bor                                             |
| PEZSGO                    | pezsgő                                          |
| SZERVIZDIJ                | szervizdíj                                      |
| BORRAVALO                 | borravaló                                       |
| KISZALLITASI_DIJ          | kiszállítási díj                                |
| NEM_VENDEGLATAS           | nem vendéglátás                                 |
| KORNYEZETBARAT_CSOMAGOLAS | környezetbarát csomagolás                       |
| MUANYAG_CSOMAGOLAS        | műanyag csomagolás                              |
| KEDVEZMENY                | kedvezmény                                      |

### NTAKDayType

| name                 | value ***string***   |
| --------             | -----------------    |
| ADOTT_NAPON_ZARVA    | Adott napon zárva    |
| FORGALOM_NELKULI_NAP | Forgalom nélküli nap |
| NORMAL_NAP           | Normál nap           |

### NTAKOrderType

| name       | value ***string*** |
| --------   | -----------------  |
| NORMAL     | Normál             |
| SZTORNO    | Storno             |
| HELYESBITO | Helyesbítő         |

### NTAKPaymentType

| name        | value ***string*** |
| --------    | -----------------  |
| KESZPENZHUF | Készpénz huf       |
| KESZPENZEUR | Készpénz eur       |
| SZEPKARTYA  | Szépkártya         |
| BANKKARTYA  | Bankkártya         |
| ATUTALAS    | Átutalás           |
| EGYEB       | Egyéb              |
| VOUCHER     | Voucher            |
| SZOBAHITEL  | Szobahitel         |
| KEREKITES   | Kerekítés          |

### NTAKVat

| name  | value ***string*** |
| ----- | -----------------  |
| A_5   | 5%                 |
| B_18  | 18%                |
| C_27  | 27%                |
| D_AJT | Ajt                |
| E_0   | 0%                 |

### NTAKVerifyStatus

| name             | value ***string*** |
| --------         | ---------          |
| BEFOGADVA        | BEFOGADVA          |
| TELJESEN_HIBAS   | TELJESEN_HIBAS     |
| RESZBEN_SIKERES  | RESZBEN_SIKERES    |
| TELJESEN_SIKERES | TELJESEN_SIKERES   |
| UJRA_KULDENDO    | UJRA_KULDENDO      |