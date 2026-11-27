# Germany

Sources of the data in this folder. Credit them when passing the data on.

| File | Source |
| --- | --- |
| `public-holidays.yaml` | Holiday laws of the federal states, Unification Treaty |
| `regions.csv` | Federal Statistical Office of Germany (Destatis), municipality register as of 31 December 2025 and Census 2022; redistribution permitted with attribution |
| `region-profiles.csv` | Bavarian State Office for Statistics, municipalities with Assumption Day (Art. 1 BayFTG). Corpus Christi in Saxony and Thuringia, see below |
| `school-holidays/` | Standing Conference of education ministers (KMK), holiday calendars per school year; each file links its source. Where a state changed its holidays at short notice in 2020/21 or 2021/22, the period links its own source. The Bavarian Frühjahrsferien 2021 were cancelled (BayMBl. 2021 Nr. 53) |

## Corpus Christi in Saxony and Thuringia

`DE-SN-FL` and `DE-TH-FL` are the municipalities with Corpus Christi. In `DE-SN-FT` and `DE-TH-FT` it applies only in some localities, named in the `note` of `region-profiles.csv`.

Saxony: the municipalities listed in the [FronleichnamsVO](https://www.revosax.sachsen.de/vorschrift/4142-FronleichnamsVO), with their territory on 10 June 1995, when the current version came into force. Where a listed municipality became part of another one, only that part (§ 1 Satz 2). Areas that joined a listed municipality later are not included.

| Municipality | Corpus Christi |
| --- | --- |
| Crostwitz, Nebelschütz, Neschwitz, Panschwitz-Kuckau, Puschwitz, Räckelwitz, Ralbitz-Rosenthal, Wittichenau | everywhere |
| Bautzen | Bloaschütz, Bolbritz, Döberkitz, Löschau, Niederuhna, Oberuhna, Salzenforst, Schmochtitz, Temritz |
| Göda | Muschelwitz, Prischwitz, Sollschwitz, Storcha |
| Großdubrau | Sdier, Zschillichau |
| Hoyerswerda | Dörgenhausen |
| Königswartha | all localities except Wartha (joined 2005) |
| Radibor | all localities except Cölln, Großbrösern, Kleinbrösern, Milkwitz, Strohschütz (joined 1998) and Droben, Lippitsch, Milkel, Teicha, Wessel (joined 1999) |

Thuringia: where it was a public holiday in 1994 (§ 10 Abs. 1 ThürFGtG), as listed by the Thuringian interior ministry, "Regelung des Thüringer Feier- und Gedenktagsgesetzes (ThürFGtG) zum Fronleichnamstag (Gemeindeschlüssel)", July 2024.

| Municipality | Corpus Christi |
| --- | --- |
| all 56 municipalities of the Eichsfeld district, Buttlar, Geisa, Schleid | everywhere |
| Südeichsfeld | Heyerode, Hildebrandshausen, Katharinenberg, Lengenfeld unterm Stein |
| Dermbach | Zella, Brunnhartshausen |

Localities from the [Destatis records of territorial changes](https://www.destatis.de/DE/Themen/Laender-Regionen/Regionales/Gemeindeverzeichnis/Namens-Grenz-Aenderung/namens-grenz-aenderung.html), the [register of localities of the Saxon statistics office](https://www.statistik.sachsen.de/download/verzeichnisse/verzeichnis_statistik-sachsen_gemeinden-gemeindeteile.pdf), the [Historisches Ortsverzeichnis von Sachsen](https://hov.isgv.de/) and the [territorial changes of the Thuringian statistics office](https://statistik.thueringen.de/datenbank/gebiet2.asp).
