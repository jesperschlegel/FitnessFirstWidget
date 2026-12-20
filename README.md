# FitnessFirst Occupancy Widget for iOS
A simple iOS widget that shows the current occupancy of FitnessFirst clubs, directly on your home screen. Stay informed and avoid crowded times effortlessly!

![Widget Screenshot](docs/widget.png)


## Features
- Displays real-time occupancy of your selected FitnessFirst club.
- Fully customizable via Scriptable.
- Lightweight and easy to set up.


## Requirements
- iOS device
- Scriptable app installed


## Installation
1. Install [Scriptable](https://apps.apple.com/us/app/scriptable/id1405459188?uo=4)
2. Add the Widget Script
    - Download the [widget](https://github.com/jesperschlegel/FitnessFirstWidget/blob/main/fitnessFirstWidget.js) and click "Open In Scriptable" ![Download Widget](docs/downloadButton.png)
    - Click on "Add to my Scripts"
3. Find and copy the Club ID for your FitnessFirst location in the table below (last column)
4. Create the Widget on the Home Screen
    - Long press on your home screen and tap Edit Home Screen → + → Scriptable
    - Select the medium widget size
    - Select the script you just added
    - Tap Edit Widget and enter your Club ID as a parameter ![Widget Configuration](docs/widgetConfig.png)

## Bonus
Set the widget option "When Interacting" to "Open URL" and enter `com.netpulse.fitnessfirst://` as the URL, for a click on the widget to open the FitnessFirst-App.

## ⚠️ Disclaimer
This project is not affiliated with, endorsed by, or in any way officially connected to Fitness First or any of its subsidiaries or partners.
All trademarks, brand names, and logos belong to their respective owners.
The widget uses publicly accessible data and is intended for personal and informational use only.
This widget collects anonymous usage statistics.

# Club IDs

| Name                                                    | ID         |
|---------------------------------------------------------|------------|
| Aalen                                                   | 1688438740 |
| Asemissen                                               | 2017435380 |
| Augsburg                                                | 2405742150 |
| Backnang                                                | 1883509840 |
| Bad Berka                                               | 999999999  |
| Bad Boll                                                | 1639731710 |
| Bad Kreuznach                                           | 1606362470 |
| Bad Rappenau                                            | 1895666890 |
| Bergheim                                                | 3228097070 |
| Berlin - Friedrichshain (Ladies)                        | 1331807400 |
| Berlin - Gendarmenmarkt                                 | 1337443440 |
| Berlin - Hellersdorf                                    | 2876964840 |
| Berlin - Hohenschönhausen                               | 2445302340 |
| Berlin - Im Schloss (Ladies)                            | 1331805970 |
| Berlin - Lichterfelde                                   | 2876957230 |
| Berlin - Pankow (Ladies)                                | 1330510340 |
| Berlin - Prager Platz                                   | 2876945680 |
| Berlin - Prenzlauer Berg                                | 1337440790 |
| Berlin - Schöneberg                                     | 2445364210 |
| Berlin - Steglitz                                       | 1337439340 |
| Berlin - Steglitz SSC                                   | 1241680760 |
| Berlin - Wedding                                        | 2447840130 |
| Berlin - Wilmersdorf                                    | 1330880140 |
| Berlin - Zehlendorfer Welle                             | 1338053500 |
| Biberach                                                | 1890996580 |
| Bielefeld - Am Boulevard                                | 1255748020 |
| Bielefeld - Herforder Straße                            | 1416529920 |
| Bietigheim - Bissingen                                  | 1884726910 |
| Blieskastel                                             | 1576472940 |
| Blomberg                                                | 2017439540 |
| Bonn                                                    | 1319906560 |
| Braunschweig                                            | 1430297550 |
| Bremen - Neustadt                                       | 2445486020 |
| Bremen - Süd                                            | 1450517760 |
| Bremen - Überseestadt                                   | 1441439090 |
| Bretten                                                 | 1895671670 |
| Bünde                                                   | 1413034650 |
| Cottbus                                                 | 1426282580 |
| Crailsheim                                              | 1895669100 |
| Darmstadt - Eberstadt                                   | 2141560220 |
| Darmstadt - Eschollbrückerstraße                        | 2159838350 |
| Darmstadt - Hauptbahnhof                                | 2159878580 |
| Darmstadt - Heidelberger Strasse                        | 2298339140 |
| Darmstadt - Kleyerstraße                                | 2130588420 |
| Darmstadt - Ludwigsplatz - Ladies                       | 2141724950 |
| Darmstadt - Mornewegstraße                              | 2158735880 |
| Darmstadt - Neckarstraße                                | 1268658070 |
| Darmstadt - Ostbahnhof                                  | 2158821780 |
| Darmstadt - Pfnorstraße                                 | 2141663170 |
| Datteln                                                 | 1463335190 |
| Detmold                                                 | 2017436370 |
| Dorsten                                                 | 1460068730 |
| Dortmund                                                | 2445876250 |
| Dresden - Altstadt                                      | 1425155790 |
| Dresden - Postplatz                                     | 2447780470 |
| Dresden - Prager Straße                                 | 1274276050 |
| Düsseldorf - Am Seestern                                | 2447783370 |
| Düsseldorf - Düsseltal                                  | 2445923070 |
| Düsseldorf - Holthausen                                 | 1418080850 |
| Düsseldorf - Im Lighthouse                              | 1312263410 |
| Düsseldorf - In der KÖ Galerie                          | 1456156730 |
| Essen - Kettwig                                         | 1254452530 |
| Esslingen - Adenauerbrücke                              | 1884725920 |
| Esslingen - Hengstenberg Areal                          | 1682293180 |
| Esslingen - Im Dick                                     | 1549742170 |
| Ettlingen                                               | 1890994800 |
| Feldbach                                                | 3264946430 |
| Fellbach                                                | 1884717260 |
| Frankfurt - Bockenheim                                  | 2158635620 |
| Frankfurt - Eckenheim                                   | 1291822090 |
| Frankfurt - Industriehof                                | 2158632650 |
| Frankfurt - Konstablerwache                             | 1289843950 |
| Frankfurt - MyZeil                                      | 1297314090 |
| Frankfurt - Opernplatz                                  | 1292694020 |
| Frankfurt - Ostend                                      | 1285922650 |
| Frankfurt - Preungesheim                                | 2407179550 |
| Frankfurt - Rödelheim - Ladies                          | 2159740720 |
| Frankfurt - Sachsenhausen (Ladies)                      | 1249347530 |
| Frankfurt - Westend                                     | 1285865290 |
| Frechen                                                 | 3218988230 |
| Freiburg                                                | 1549475630 |
| Fürstenfeld                                             | 3266575730 |
| Fürth                                                   | 2407178250 |
| Geislingen                                              | 1661288370 |
| Gera                                                    | 2447844360 |
| Giengen                                                 | 1680363620 |
| Gifhorn                                                 | 1449813910 |
| Gleisdorf                                               | 3264991560 |
| Goslar                                                  | 1402628810 |
| Graz                                                    | 3264984180 |
| Griesheim                                               | 2159914070 |
| Groß-Gerau                                              | 2141532870 |
| Gräfenhausen                                            | 2141514170 |
| Göppingen - Am Autohof                                  | 1658010100 |
| Göppingen - City                                        | 1657037530 |
| Göppingen - Stauferpark                                 | 1666302650 |
| Göttingen - An der Uni                                  | 1270047300 |
| Göttingen - Im Carré                                    | 1425678230 |
| Hamburg - Alsterufer                                    | 1210184710 |
| Hamburg - Altona                                        | 1382249270 |
| Hamburg - Bahrenfeld                                    | 2445626240 |
| Hamburg - Eppendorf                                     | 1380428710 |
| Hamburg - Eppendorf Straßenbahnring                     | 1210077860 |
| Hamburg - Harburg Hafen                                 | 1432648510 |
| Hamburg - Harburg Lüneburger Tor                        | 2447822250 |
| Hamburg - Innenstadt Dammtorpark                        | 1210006600 |
| Hamburg - Jungfernstieg                                 | 1376532610 |
| Hamburg - Langenhorn                                    | 2445880970 |
| Hamburg - Niendorf                                      | 1376260040 |
| Hamburg - Rödingsmarkt                                  | 1375550710 |
| Hamburg - St. Georg                                     | 1375487790 |
| Hamburg - Stadthöfe                                     | 1214789660 |
| Hamburg - Stephansplatz                                 | 1384437500 |
| Hamburg - Wandsbek                                      | 1381304420 |
| Hamburg - Winterhude                                    | 1217745570 |
| Hamm                                                    | 1460912610 |
| Hannover - City                                         | 1440050380 |
| Hannover - Georgstraße                                  | 2447826140 |
| Hartberg                                                | 3264965570 |
| Heidenheim - Am Brenzpark                               | 1682600400 |
| Heidenheim - Steinheimer Straße                         | 1895671930 |
| Heilbronn                                               | 2408786580 |
| Hildesheim                                              | 1439644620 |
| Homburg                                                 | 1606418930 |
| Horn                                                    | 2017439250 |
| Hürth                                                   | 3227976180 |
| Idar-Oberstein - Am Festplatz                           | 1572938000 |
| Idar-Oberstein - Am Kreisel                             | 1579541630 |
| Ingolstadt                                              | 2405757110 |
| Kaiserslautern                                          | 1270072180 |
| Kassel                                                  | 1255080510 |
| Kerpen - Sindorf                                        | 3228110140 |
| Kerpen im Erft Karree                                   | 3218974670 |
| Kirn                                                    | 1602430120 |
| Kornwestheim                                            | 1883508710 |
| Köln - Bayenthal                                        | 1312319190 |
| Köln - Belgisches Viertel                               | 3227969380 |
| Köln - Breite Straße                                    | 1312256840 |
| Köln - Deutz                                            | 3227945430 |
| Köln - Ehrenfeld                                        | 1321089840 |
| Köln - Eigelstein-Viertel                               | 1415452200 |
| Köln - Mediapark                                        | 3219284170 |
| Köln - Neu-Weiden - Ladies                              | 3218994020 |
| Köln - Nippes                                           | 3228127150 |
| Köln - Riehl                                            | 3227937930 |
| Köln - Schildergasse                                    | 1317157790 |
| Köln - Sülz                                             | 1312259220 |
| Köln - Weiden-Üsdorf                                    | 3227952150 |
| Köln - Zülpicher Platz                                  | 3228079510 |
| Laatzen                                                 | 1439721570 |
| Laufenburg                                              | 2406515870 |
| Laupheim                                                | 1895674540 |
| Leichlingen                                             | 3228071370 |
| Leipzig - Messehof                                      | 1264196080 |
| Leipzig - Thomaskirche                                  | 2447818860 |
| Lemgo                                                   | 2006688920 |
| Lieboch                                                 | 3264971030 |
| Ludwigsburg                                             | 1884693320 |
| Magdeburg                                               | 1452085070 |
| Magdeburg - Sudenburg                                   | 2447781820 |
| Mainz                                                   | 1270049830 |
| Mannheim - Im Quartier                                  | 1272859330 |
| Mannheim - Neckarau                                     | 1895682580 |
| Mannheim - Sandhofen                                    | 1895675960 |
| Marl                                                    | 1460836050 |
| Merzig - City                                           | 1535834440 |
| Merzig - Saarwiesenring                                 | 1584793770 |
| Mönchengladbach - Eicken                                | 1411679210 |
| Mönchengladbach - Rheydt                                | 2445886010 |
| Mönchengladbach - Rheydt-Pongs                          | 3218999340 |
| Mörfelden-Walldorf                                      | 2141507670 |
| München - Am Marienplatz                                | 1356285290 |
| München - Der Bogen                                     | 1862102410 |
| München - Glockenbach - Female                          | 3356157400 |
| München - Haidhausen                                    | 1363429860 |
| München - Hofstatt                                      | 1218422750 |
| München - Laim                                          | 1356095110 |
| München - Moosach                                       | 2405764950 |
| München - Schwabing                                     | 1357396380 |
| München - Sendling                                      | 2237556420 |
| Münster - Aaseestadt                                    | 1254349140 |
| Münster - Germania Campus                               | 1257174880 |
| Niederaußem                                             | 3218983860 |
| Nordhausen                                              | 999999999  |
| Nürnberg                                                | 2405771120 |
| Oberwart                                                | 3264956000 |
| Offenbach                                               | 2405712540 |
| Paderborn - Innenstadt                                  | 1414223870 |
| Paderborn - Kernstadt                                   | 2447830550 |
| Peggau                                                  | 3264977010 |
| Pforzheim                                               | 1550721450 |
| Pirmasens                                               | 1604389230 |
| Plochingen                                              | 1656812890 |
| Potsdam                                                 | 1252501690 |
| Raunheim - Ladies                                       | 2407189780 |
| Raunheim - Mainspitze                                   | 2407187030 |
| Ravensburg                                              | 1884720530 |
| Regensburg - Kirchmeierstraße                           | 1370526730 |
| Regensburg - Pfaffenstein                               | 1355827140 |
| Rheinstetten                                            | 2408772740 |
| Rodenkirchen-Godorf                                     | 3227959340 |
| Rostock - Innenstadt                                    | 2447834550 |
| Rottenburg                                              | 1895679990 |
| Rösrath                                                 | 3228119090 |
| Saarbrücken                                             | 2406673080 |
| Saarlouis                                               | 1582661160 |
| Sigmaringen                                             | 3149022890 |
| Singen                                                  | 1895686800 |
| Stuttgart - Bad Cannstatt                               | 1550017790 |
| Stuttgart - Hauptstätter Straße                         | 2406731360 |
| Stuttgart - Rotebühl                                    | 1549495970 |
| Stuttgart - Zuffenhausen                                | 1884693470 |
| Süßen                                                   | 1655884420 |
| Trier - Nord                                            | 1606506570 |
| Trier - West                                            | 1606282130 |
| Trier - Zentrum                                         | 1552211670 |
| Uhingen                                                 | 1679595440 |
| Waiblingen                                              | 1875082440 |
| Wangen                                                  | 1884698170 |
| Wedel                                                   | 1450945880 |
| Wernigerode                                             | 1449991020 |
| Wien - Floridsdorf                                      | 2509890090 |
| Wien - Landstraße                                       | 2509875380 |
| Wien - Liesing                                          | 2509898060 |
| Wien - Vösendorf                                        | 2509882760 |
| Wiesbaden - Bahnhofsplatz                               | 1273799520 |
| Wiesbaden - Im Künstlerviertel                          | 2069188770 |
| Winnenden                                               | 1883508530 |
| Wolfenbüttel - City                                     | 1424999990 |
| Wäschenbeuren                                           | 1679008750 |
| Würzburg - Grombühl                                     | 2393935800 |
| Zweibrücken                                             | 1573712750 |
