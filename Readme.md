<!-- HEADER_START: {"lang": "de"} -->


Dokumentation  

# Daten der Notaufnahmesurveillance

<br> 
<br> 
<br> 

[**Robert Koch-Institut**](https://www.rki.de/), & [**AKTIN-Infrastruktur und das Notaufnahmeregister**](https://www.netzwerk-universitaetsmedizin.de/plattformen/aktin)

<br> 

**Beitragende**   
[Michaela Diercke](https://orcid.org/0000-0002-4678-1813)&sup1;, [Madlen Schranz](https://orcid.org/0000-0002-2426-5770)&sup1;, [Birte Wagner](https://orcid.org/0000-0002-5725-3020)&sup2;, [Alexander Ullrich](https://orcid.org/0000-0002-4894-6124)&sup1;, [Linus Grabenhenrich](https://orcid.org/0000-0002-9300-6625)&sup3;, [Theresa Kocher](https://orcid.org/0000-0001-8958-4150)&sup2;, Felix Walcher&#8308;&#119058;&#8309;, [Wiebke Schirrmeister](https://orcid.org/0000-0003-1861-8741)&#8308;&#119058;&#8309;, [Susanne Drynda](https://orcid.org/0000-0002-5992-7578)&#8310;&#119058;&#8309;, [Ronny Otto](https://orcid.org/0000-0002-5914-1129)&#8308;&#119058;&#8309;, [Saskia Ehrentreich](https://orcid.org/0000-0002-3434-8780)&#8308;&#119058;&#8309;, Rainer Röhrig&#8311;&#119058;&#8309;, [Raphael Majeed](https://orcid.org/0000-0002-8260-8815)&#8311;&#119058;&#8309;, [Jonas Bienzeisler](https://orcid.org/0000-0003-3633-147X)&#8311;&#119058;&#8309;, [Alexander Kombeiz](https://orcid.org/0000-0001-9745-8576)&#8311;&#119058;&#8309;, & [Lukas Triefenbach](https://orcid.org/0000-0003-4124-1989)&#8311;&#119058;&#8309;

&emsp;&emsp;&sup1; [Robert Koch-Institut](https://rki.de/) | [Fachgebiet 32](https://www.rki.de/fg32)  
&emsp;&emsp;&sup2; [Robert Koch-Institut](https://rki.de/) | [Fachgebiet MF 2](https://www.rki.de/mf2)  
&emsp;&emsp;&sup3; [Robert Koch-Institut](https://rki.de/) | [Abteilung MFI](https://www.rki.de/mfi)  
&emsp;&emsp;&#8308; [Otto-von-Guericke-Universität Magdeburg](https://www.ovgu.de/) | [Medizinische Fakultät](https://www.med.ovgu.de/)  
&emsp;&emsp;&#8309; [AKTIN Research Group](https://www.netzwerk-universitaetsmedizin.de/plattformen/aktin)  
&emsp;&emsp;&#8310; [Otto-von-Guericke Universität Magdeburg](https://www.ovgu.de/) | [Medizinische Fakultät](https://www.med.ovgu.de/)  
&emsp;&emsp;&#8311; [Universitätsklinik RWTH Aachen](https://www.ukaachen.de/) | [Institut für medizinische Informatik](https://www.ukaachen.de/kliniken-institute/institut-fuer-medizinische-informatik/imi-home/)

<br> 

**Zitieren**  
<!-- CITATION_START: {"citation_style": "apa", "markdown_style": "plain"} -->
Robert Koch-Institut, & AKTIN-Infrastruktur und das Notaufnahmeregister. (2026). Daten der Notaufnahmesurveillance [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.24683913](https://doi.org/10.5281/zenodo.24683913)
<!-- CITATION_END -->


<br>

**Zusammenfassung**    
Der Datensatz "Daten der Notaufnahmesurveillance" wird durch das Robert Koch-Institut und die Betreiber der AKTIN-Infrastruktur und des Notaufnahmeregisters bereitgestellt. Der Datensatz beinhaltet aggregierte Routinedaten aus deutschen Notaufnahmen zur syndromischen Überwachung von akuten Erkrankungen. Dazu zählen grippeähnliche Erkrankungen (ILI), Coronavirus-Erkrankungen (COVID-19), akute respiratorische Erkrankungen (ARE), schwere akute respiratorische Infektionen (SARI), Respiratorische Synzytial-Virus-Infektionen (RSV) und  gastrointestinale Infektionen (GI) sowie hitzeassoziierte Notaufnahmevorstellungen (HEAT). Dabei werden der relative Anteil dieser Erkrankungen an der Gesamtzahl der Notaufnahmevorstellungen sowie die berechneten Erwartungswerte und Prädiktionsintervalle ausgewiesen. Die Daten sind nach Notaufnahmetypen und Altersgruppen aggregiert. Damit bietet der Datensatz eine wertvolle Ressource für die Forschung im Bereich der Notfallmedizin und der Überwachung akuter Gesundheitsereignisse in Deutschland.

<br>

**Inhaltsverzeichnis**  

<!-- TOC_START: {"heading_depth": 2} -->
  - [Informationen zum Datensatz und Entstehungskontext](#informationen-zum-datensatz-und-entstehungskontext)  
  - [Inhalt und Aufbau des Datensatzes](#inhalt-und-aufbau-des-datensatzes)  
  - [Hinweise zur Nachnutzung der Daten](#hinweise-zur-nachnutzung-der-daten)  
<!-- TOC_END -->

<br>

<!-- HEADER_END -->



## Informationen zum Datensatz und Entstehungskontext  

Der Datensatz "Notaufnahmesurveillance" enthält aggregierte Daten der Routinedokumentation aus einer Auswahl deutscher Notaufnahmen aus der [AKTIN-Infrastruktur](https://www.aktin.org) und bildet die Grundlage für die [Notaufnahmesurveillance](https://www.rki.de/sumo) am RKI.   

### Datenerhebung und Datenverarbeitung  

Die zugrundeliegenden Daten aus der Routinedokumentation von Notaufnahmen werden im Rahmen des Notaufnahmeregisters über die AKTIN-Infrastruktur erhoben, wie in [Brammen et al. 2020](https://doi.org/10.1007/s00063-020-00764-2)  und [Bienzeisler et al. 2025](https://doi.org/10.1038/s41746-025-01481-w) beschrieben, und anschließend dem RKI als tägliche Datenlieferungen über eine SFTP-Server-API täglich bereitgestellt.   

> Brammen, D., Greiner, F., Kulla, M. et al. Das AKTIN-Notaufnahmeregister – kontinuierlich aktuelle Daten aus der Akutmedizin. Med Klin Intensivmed Notfmed 117, 24–33 (2022). DOI: [10.1007/s00063-020-00764-2](https://doi.org/10.1007/s00063-020-00764-2)  

> Bienzeisler, J., Kombeiz, A., Ehrentreich, S. et al. Implementation report on pioneering federated data access for the German National Emergency Department Data Registry. npj Digit. Med. 8, 94 (2025). [https://doi.org/10.1038/s41746-025-01481-w](https://doi.org/10.1038/s41746-025-01481-w)  

Die Verarbeitung, Aufbereitung und automatisierte Qualitätsprüfung sowie die Veröffentlichung der Daten erfolgen durch das [Fachgebiet MF 2 | Fachdaten-Kompetenzzentrum](https://www.rki.de/mf4). Fragen zum Datenmanagement und zur Publikationsinfrastruktur können an das Open Data Team des Fachgebiets MF4 unter [OpenData@rki.de](mailto:opendata@rki.de) gerichtet werden. Die epidemiologisch-fachliche Expertise für die Notaufnahmesurveillance liegt bei dem [Fachgebiet FG 32 | Surveillance und elektronisches Melde- und Informationssystem (DEMIS) | ÖGD-Kontaktstelle](https://www.rki.de/fg32) des RKI, Fragen an das Team der Notaufnahmesurveillance können unter [sumo@rki.de](mailto:sumo@rki.de) gestellt werden. Das Monitoring der Notaufnahme-spezifischen Datenqualität und etwaige Abstimmungen mit den Notaufnahmen erfolgen im AKTIN TDAC. Für den Kontakt und die Koordination der teilnehmenden Notaufnahmen ist das AKTIN-Office verantwortlich. Bei Fragen bitte an [office@aktin.org](mailto:office@aktin.org) wenden.  

### Datengrundlage und Einschlusskriterien  

Für die Berichterstattung der Notaufnahmesurveillance werden Routinedaten aus der AKTIN-Infrastruktur in täglichen Datenlieferungen bereitgestellt. Die Daten enthalten Informationen zu den liefernden Notaufnahmen (inkl. Stufe der Notfallversorgung), den Altersgruppen, dem Vorstellungsgrund, klassifiziert nach *Canadian Emergency Department Information System – Presenting Complaint List (CEDIS-PCL 3.0, [Grafenstein et al. 2008](https://doi.org/10.1017/s1481803500009878 ))*, Diagnosen, codiert nach der *Internationalen Klassifikation der Krankheiten, 10. Revision (International Classification of Diseases, ICD-10, [BfArM 2019](https://klassifikationen.bfarm.de/icd-10-gm/kode-suche/htmlgm2019/index.htm))* sowie Informationen über eine stationäre Aufnahme im Anschluss an den Notaufnahmeaufenthalt.  
Die Auswahl der Notaufnahmen basiert auf der individuellen Bereitschaft zur Teilnahme an der Berichterstattung der Notaufnahmesurveillance. Die Anzahl der einbezogenen Notaufnahmen kann dabei je Syndromdefinition variieren: Voraussetzung für die Berücksichtigung der Notaufnahmen in der Darstellung der jeweiligen Syndrome ist eine Vollständigkeit von mindestens 80 % für Angaben zu jenen Variablen, die Teil der Syndromdefinition sind (bspw. wird für die Aufnahme in die Darstellung des ARE-Syndroms eine Vollständigkeit von mind. 80 % bei Angaben zu ICD-10-Diagnosen oder bei Angaben zu CEDIS-PCL-Vorstellungsgründen vorausgesetzt). Durch Veränderung der Verfügbarkeit der Daten kann es insgesamt zu einer unterschiedlichen Anzahl von Notaufnahmen je Berichtsdatum kommen. Da die Notaufnahmen jeweils unterschiedlich groß sind, kann es bei gleicher Anzahl von Notaufnahmen zu Unterschieden in der Höhe der Fallzahlen zwischen Berichtszeiträumen kommen. In die aktuelle Berichterstattung fließen Daten aus zentralen Notaufnahmen sowie pädiatrischen Notaufnahmen ein. Die unterschiedlichen Versorgungsschwerpunkte der eingeschlossenen Notaufnahmen können ebenfalls zu Variationen in den Fallzahlen führen.   


### Syndromdefinitionen  

Die Syndromdefinitionen für grippeähnliche Erkrankungen (Influenza-like illness, ILI), Coronavirus-Erkrankungen (COVID-19) und Respiratorische Synzytial-Virus-Infektionen (RSV) basieren auf ICD-10-Diagnosen. Die Syndromdefinitionen für akute respiratorische Erkrankungen (ARE) und gastrointestinale Infektionen (GI) basieren auf einer Auswahl von CEDIS-PCL-Vorstellungsgründen und ICD-10-Diagnosen. Zur Definition schwerer akuter respiratorischer Infektionen (SARI) werden ICD-10-Diagnosen in Verbindung mit einer stationären Aufnahme berücksichtigt. Details dazu werden in [Boender et al. 2022](https://doi.org/10.2807/1560-7917.ES.2022.27.27.2100865) und [Baum et al. 2023](https://doi.org/10.1101/2023.11.28.23298985) näher beschrieben.  

>  Boender T. Sonia, Cai Wei, Schranz Madlen, Kocher Theresa, Wagner Birte, Ullrich Alexander, Buda Silke, Zöllner Rebecca, Greiner Felix, Diercke Michaela, Grabenhenrich Linus. Using routine emergency department data for syndromic surveillance of acute respiratory illness, Germany, week 10 2017 until week 10 2021. Euro Surveill. 2022;27(27):pii=2100865. DOI: [10.2807/1560-7917.ES.2022.27.27.2100865](https://doi.org/10.2807/1560-7917.ES.2022.27.27.2100865)  

>  Jonathan Hans Josef Baum, Achim Dörre, Tamara Sonia Boender, Katharina Heldt, Hendrik Wilking, Susanne Drynda, Bernadett Erdmann, Rupert Grashey, Caroline Grupp, Kirsten Habbinga, Eckard Hamelmann, Amrei Heining, Heike Höger-Schmidt, Clemens Kill, Friedrich Reichert, Joachim Riße, Tobias Schilling, AKTIN Research Group, Madlen Schranz. Establishing syndromic surveillance of gastrointestinal infections in emergency departments using routine emergency department data and validating it against laboratory-based surveillance, Germany, January 2019 – June 2023. medRxiv 2023.11.28.23298985. DOI: [10.1101/2023.11.28.23298985](https://doi.org/10.1101/2023.11.28.23298985)  

Die Syndromdefinition zur Abbildung hitzeassoziierter Notaufnahmevorstellungen besteht aus einer Kombination folgender ICD-10-Diagnosen: T67 (Schäden durch Hitze und Sonnenlicht), L55 (Dermatitis solaris acuta), E86 (Volumenmangel), E87.1 (Hypoosmolalität und Hyponatriämie) sowie I99 (Sonstige und nicht näher bezeichnete Krankheiten des Kreislaufsystems). Eine umfangreiche Validierung der Syndromdefinition ist im Rahmen des Forschungsprojekts [KlimaNot](https://doi.org/10.2196/82267) erfolgt, die Ergebnisse werden zeitnah im Rahmen einer Publikation aufgearbeitet. Da es sich bei den hitzeassoziierten Notaufnahmevorstellungen um einen saisonalen Indikator handelt, wird dieser ab Oktober 2026 vorerst nicht mehr berichtet.


### Berechnung des relativen Anteils  

Alle identifizierten Fälle der jeweiligen Syndrome werden als relativer Anteil dargestellt, der Nenner berechnet sich dabei individuell je Syndrom: die Fallzahlen werden anteilig an den Notaufnahmevorstellungen berechnet, die vollständige Angaben zu jenen Variablen haben, die Teil der Syndromdefinition sind (bspw. werden für die Berechnung des relativen Anteils der ARE-Fälle alle Vorstellungen berücksichtigt, die entweder Angaben zur ICD-10-Diagnose oder zum CEDIS-PCL-Vorstellungsgrund haben). Innerhalb der Filterkategorien für Altersgruppe und Notaufnahmetyp ergibt sich der Nenner jeweils aus der gewählten Filterkombination (bspw. werden bei Auswahl der Gruppe "80+" nur Vorstellungen dieser Altersgruppe im Nenner berücksichtigt).   

### Berechnung des Erwartungswertes  
Für jede Syndromdefinition sowie Filtermöglichkeit (Altersgruppe und Notaufnahmetyp) wird ein Erwartungswert des relativen Anteils und ein zugehöriges 80%-Prädiktionsintervall berechnet. Der Erwartungswert wird mit Hilfe eines Negativ-Binomial-Regressionsmodells auf der Zeitreihe der relativen Anteile berechnet und berücksichtigt die jährliche Saisonalität mittels Sinus-/Cosinus-Funktionen. Das Prädiktionsintervall wird wie von [Noufaily 2012](https://doi.org/10.1002/sim.5595) beschrieben, berechnet. Außerdem werden die Daten aus den Pandemiejahren (15.03.2020 bis 05.05.2023) im Regressionsmodell mit einem Gewicht von 10% angepasst. Als Referenzzeitraum für die Berechnung werden die jeweiligen Daten ab 01.01.2019 und bis 365 Tage vor dem aktuellen Berichtsdatum verwendet (bspw. entspricht der Referenzzeitraum am 23.08.2023 dem Zeitraum vom 01.01.2019 bis 23.08.2022). Für die Darstellung der Notaufnahmevorstellungen mit COVID-19 wird aktuell auf die Berechnung eines Erwartungswertes verzichtet, da hierfür gegenwärtig noch nicht genug retrospektive Daten zur Verfügung stehen. Für die Darstellung der hitzeassoziierten Notaufnahmevorstellungen wird ebenfalls kein Erwartungswert berechnet. Aufgrund von Einschränkungen in der Datenqualität wird dieser außerdem erst ab 01.01.2022 dargestellt.  


### Interpretation der Daten  

Die Daten lassen sich nur mit Kenntnis der Prozesse und Strukturen in den jeweiligen Notaufnahmen bzw. in Rücksprache mit den Notaufnahmen sinnvoll interpretieren. Weiterhin ist es bei der Interpretation von Surveillance-Daten wichtig, einige Limitationen zu beachten:

* Die Stichprobe an Notaufnahmen ist nicht repräsentativ für Deutschland.
* Die Anzahl an Notaufnahmen in der Berichterstattung kann sich aufgrund unterschiedlicher Datenverfügbarkeiten und technischer Gegebenheiten ändern.
* Bei den hier dargestellten Daten handelt es sich um Routinedaten, die im Rahmen der Notfallversorgung erhoben werden. Daraus ergeben sich einige Limitationen, die Einfluss auf die Qualität der Berichterstattung haben können:
    * Fehlende Angaben bspw. in Vorstellungsgründen und Diagnosen können zu einer Untererfassung der Fallzahlen führen.
    * In einigen Notaufnahmen werden ICD-10-Diagnosen nicht unmittelbar während der Notaufnahmebehandlung, sondern mit einer Verzögerung von mehreren Tagen codiert. Dies kann sich auf die Fallzahlen in der tagesaktuellen Berichterstattung auswirken.
    * Vorstellungsgründe sind nicht mit klinisch bestätigten Diagnosen gleichzusetzen. Auch bei den vergebenen ICD-10-Diagnosen handelt es sich zunächst oft um Verdachtsdiagnosen, die bspw. noch nicht mit einer Labordiagnostik bestätigt wurden. 
* Veränderungen im Zeitverlauf können neben realen Änderungen der Inanspruchnahme auch verschiedene andere Ursachen haben (bspw. veränderte Dokumentationspraxis oder Versorgungsprozesse). Die vorliegenden Daten können daher nicht ohne vorherige direkte Kommunikation mit den Notaufnahmen interpretiert werden.  

## Inhalt und Aufbau des Datensatzes  

Der Datensatz enthält aggregierte Daten aus der Routinedokumentation aus einer Auswahl deutscher Notaufnahmen. Im Datensatz enthalten sind:  

* Aggregierte Surveillancedaten, stratifiziert nach den Kategorien 'Syndrom', 'Notaufnahmetyp', 'Altersgruppe'  
* Standortdaten aller angeschlossenen Notaufnahmen  
* Übersetzungstabelle der Variablenausprägungen  
* Datenstand Datei zum Import in Zenodo  
* Lizenzdatei  
* Datensatzdokumentation in deutscher Sprache  

Die Daten werden täglich mit Daten bis einschließlich dem Vorvortag aktualisiert. Die Erwartungswerte werden basierend auf verfügbaren Daten bis vor 365 Tagen berechnet.  

### Standortdaten eingeschlossener Notaufnahmen   

Die Datei [`Notaufnahmesurveillance_Standorte.tsv`](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Notaufnahmesurveillance_Standorte.tsv) enthält die Standort- und Metainformationen aller  angeschlossenen Notaufnahmen, wie die IK-Nummer, den Namen, die Koordinaten und das Bundesland sowie die Versorgungsstufe und den Notaufnahmetyp jeder Notaufnahme.  

> [Notaufnahmesurveillance_Standorte.tsv](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Notaufnahmesurveillance_Standorte.tsv)  

#### Variablen und Variablenausprägung  

<!-- DATA_SCHEMA_SPECIFICATION_START: {"id": "Notaufnahmesurveillance_Standorte", "lang": "de"} -->

Die Datei [Notaufnahmesurveillance_Standorte.tsv](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Notaufnahmesurveillance_Standorte.tsv) enthält die in der folgenden Tabelle abgebildeten Variablen und deren Ausprägungen. Ein maschinenlesbares Datenschema ist im [Data Package Standard](https://datapackage.org/) in [tableschema_Notaufnahmesurveillance_Standorte.json](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Metadaten/schemas/tableschema_Notaufnahmesurveillance_Standorte.json) hinterlegt:

<!-- DATA_SCHEMA_TABLE_START -->
| Variable      | Typ    | Ausprägungen                                                                                       | Beschreibung                                                                                                                   |
|:--------------|:-------|:---------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------|
| ik_number     | string |                                                                                                    | ID der Notaufnahme                                                                                                             |
| ed_name       | string |                                                                                                    | Name der Notaufnahme                                                                                                           |
| ed_type       | string | Werte:<br>`central`, `pediatric`                                                                   | Notaufnahmetyp (`central`: Zentrale Notaufnahme, `pediatric`: Kindernotaufnahme)                                               |
| level_of_care | string | Werte:<br>`Basisnotfallversorgung`, `Erweiterte Versorgung`, `Umfassende Versorgung`               | [Versorgungsstufe](https://www.g-ba.de/downloads/62-492-2340/Not-Kra-R_2020-11-20_iK-2020-11-01.pdf) der Notaufnahme (deutsch) |
| state         | string | Werte:<br>`Baden-Württemberg`, `Bayern`, `Berlin`, `Brandenburg`, `Bremen`, `Hamburg`, `Hessen`, … | Bundesland (deutsch)                                                                                                           |
| state_id      | string | Werte:<br>`01`, `02`, `03`, `04`, `05`, `06`, `07`, …                                              | [Länderschlüssel](https://de.wikipedia.org/wiki/Amtlicher_Gemeindeschl%C3%BCssel) des Bundeslandes                             |
| latitude      | number | Werte:<br>`≥0`                                                                                     | Breitengrad des Standorts der Notaufnahme                                                                                      |
| longitude     | number | Werte:<br>`≥0`                                                                                     | Längengrad des Standorts der Notaufnahme                                                                                       |

<!-- DATA_SCHEMA_TABLE_END -->

<!-- DATA_SCHEMA_SPECIFICATION_END -->


### Notaufnahmevorstellungen für ausgewählte Syndromdefinitionen  

Wie im Abschnitt [Syndromdefinitionen](#syndromdefinitionen) beschrieben, werden die Notaufnahmevorstellungen derzeit nach akuten respiratorischen Erkrankungen (ARE), schweren akuten respiratorischen Infektionen (SARI),  grippeähnlichen Erkrankungen (ILI), Coronavirus-Erkrankungen (COVID-19), Respiratorische Synzytial-Virus-Infektionen (RSV) und gastrointestinalen Infektionen (GI) sowie hitzeassoziierten Notaufnahmevorstellungen (HEAT) unterschieden.   


Die Datei [Notaufnahmesurveillance_Zeitreihen_Syndrome.tsv](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Notaufnahmesurveillance_Zeitreihen_Syndrome.tsv) enthält die Anzahl der Notaufnahmevorstellungen und den berechneten Erwartungswert der Anteile der Fälle an den Gesamtvorstellungen für die oben aufgelisteten Syndromdefinitionen.  

> [Notaufnahmesurveillance_Zeitreihen_Syndrome.tsv](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Notaufnahmesurveillance_Zeitreihen_Syndrome.tsv)  

#### Variablen und Variablenausprägung

<!-- DATA_SCHEMA_SPECIFICATION_START: {"id": "Notaufnahmesurveillance_Zeitreihen_Syndrome", "lang": "de"} -->

Die Datei [Notaufnahmesurveillance_Zeitreihen_Syndrome.tsv](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Notaufnahmesurveillance_Zeitreihen_Syndrome.tsv) enthält die in der folgenden Tabelle abgebildeten Variablen und deren Ausprägungen. Ein maschinenlesbares Datenschema ist im [Data Package Standard](https://datapackage.org/) in [tableschema_Notaufnahmesurveillance_Zeitreihen_Syndrome.json](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Metadaten/schemas/tableschema_Notaufnahmesurveillance_Zeitreihen_Syndrome.json) hinterlegt:

<!-- DATA_SCHEMA_TABLE_START -->
| Variable               | Typ     | Ausprägungen                                                         | Beschreibung                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|:-----------------------|:--------|:---------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| date                   | date    | Format:<br>`YYYY-MM-DD`                                              | Datum; JJJJ entspricht dem Jahr, MM dem Monat und TT dem Tag                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ed_type                | string  | Werte:<br>`all`, `central`, `pediatric`                              | Notaufnahmetyp (`all`: alle Notaufnahmen, `central`: Zentrale Notaufnahme, `pediatric`: Kindernotaufnahme)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| age_group              | string  | Werte:<br>`00+`, `0-4`, `5-9`, `10-14`, `15-19`, `20-39`, `40-59`, … | Altersgruppe (`00+`: alle Altersgruppen, `0-4`: 0-4 Jahre, ...)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| syndrome               | string  | Werte:<br>`ARI`, `SARI`, `ILI`, `COVID`, `GI`, `HEAT`, `RSV`         | Syndromdefinitionen für akute respiratorische Erkrankungen (ARE/ARI), schwere akute respiratorische Infektionen (SARI), Respiratorische Synzytial-Virus-Infektionen (RSV) und grippeähnliche Erkrankungen (Influenza-like-illness, ILI), siehe [Boender et al. 2022](https://www.eurosurveillance.org/content/10.2807/1560-7917.ES.2022.27.27.2100865?TRACK=RSS). Für gastrointestinale Infektionen (GI) siehe [Baum et al. 2023](https://doi.org/10.1101/2023.11.28.23298985). Für hitzeassoziierte Notaufnahmevorstellungen siehe [Heimrath et al. 2026](https://doi.org/10.2196/82267). |
| relative_cases         | number  | Werte:<br>`≥0`                                                       | Relativer Anteil der Notaufnahmevorstellungen an diesem Tag mit gegebenem Syndrom an allen Notaufnahmevorstellungen in gegebenen Notaufnahmen von gegebenem Typ                                                                                                                                                                                                                                                                                                                                                                                                                            |
| relative_cases_7day_ma | number  | Werte:<br>`≥0`<br>Fehlende Werte:<br>`NA`                            | Gleitender 7-Tage-Durchschnitt des relativen Anteils von Fällen des Syndroms an den Gesamtvorstellungen                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| expected_value         | number  | Werte:<br>`≥0`<br>Fehlende Werte:<br>`NA`                            | Erwartungswert des relativen Anteils von Fällen des Syndroms an den Gesamtvorstellungen                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| expected_lowerbound    | number  | Werte:<br>`≥0`<br>Fehlende Werte:<br>`NA`                            | Untere Grenze des 80%-Prädiktionsintervalls des Erwartungswerts                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| expected_upperbound    | number  | Werte:<br>`≥0`<br>Fehlende Werte:<br>`NA`                            | Obere Grenze des 80%-Prädiktionsintervalls des Erwartungswerts                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ed_count               | integer | Werte:<br>`≥0`                                                       | Anzahl von eingeschlossenen Notaufnahmen an diesem Tag in den Notaufnahmen vom gegebenen Notaufnahmetyp                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

<!-- DATA_SCHEMA_TABLE_END -->

<!-- DATA_SCHEMA_SPECIFICATION_END -->


### Formatierung der Daten  

Die Notaufnahmesurveillance-Daten sind im Datensatz als Tab-separierte .tsv-Datei enthalten. Der verwendete Zeichensatz der .tsv-Datei ist UTF-8. Trennzeichen der einzelnen Werte ist ein Tab `\t`. Datumsangaben sind im ISO-8601-Standard formatiert.  

* Zeichensatz: UTF-8  
* Datumsformat: ISO 8601  
* .tsv-Trennzeichen: Tab `\t`  


<!-- FOOTER_START: {"lang": "de"} -->

### Metadaten  

Zur Erhöhung der Auffindbarkeit sind die bereitgestellten Daten mit Metadaten beschrieben. Über GitHub Actions werden Metadaten an die entsprechenden Plattformen verteilt. Für jede Plattform existiert eine spezifische Metadatendatei, diese sind im Metadatenordner hinterlegt:  

> [Metadaten/](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/tree/main/Metadaten/) 

Versionierung und DOI-Vergabe erfolgen über [Zenodo.org](https://zenodo.org). Die für den Import in Zenodo bereitgestellten Metadaten sind in der [zenodo.json](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Metadaten/zenodo.json) hinterlegt. Die Dokumentation der einzelnen Metadatenvariablen ist unter [https://developers.zenodo.org/#representation](https://developers.zenodo.org/#representation) nachlesbar.
 
> [Metadaten/zenodo.json](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/Metadaten/zenodo.json)  

In der zenodo.json ist neben dem Publikationsdatum (`"publication_date"`) auch der Datenstand in folgendem Format enthalten (Beispiel):  

```
  "dates": [
    {
      "start": "2023-09-11T15:00:21+02:00",
      "end": "2023-09-11T15:00:21+02:00",
      "type": "Created",
      "description": "Date when the published data was created"
    }
  ],
```    


Zusätzlich beschreiben wir tabellarische Daten mithilfe des [Data Package Standards](https://datapackage.org/).
Ein Data Package ist eine strukturierte Sammlung von Daten und zugehörigen Metadaten, die den Austausch und die Wiederverwendung von Daten erleichtert. Es besteht aus einer datapackage.json-Datei, die zentrale Informationen wie die enthaltenen Ressourcen, ihre Formate und Schema-Definitionen beschreibt.

Der Data Package Standard wird von der [Open Knowledge Foundation](https://okfn.org/) bereitgestellt und ist ein offenes Format, das eine einfache, maschinenlesbare Beschreibung von Datensätzen ermöglicht.

Die Liste der in diesem Repository enthaltenen Daten ist in folgender Datei hinterlegt:

> [datapackage.json](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/tree/main/datapackage.json)

Für tabellarische Daten definieren wir zusätzlich ein [Table Schema](https://datapackage.org/standard/table-schema/), das die Struktur der Tabellen beschreibt, einschließlich Spaltennamen, Datentypen und Validierungsregeln. Diese Schema-Dateien finden sich unter:

> [Metadaten/schemas/](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/tree/main/Metadaten/schemas) 



## Hinweise zur Nachnutzung der Daten  

Offene Forschungsdaten des RKI werden auf [Zenodo.org](http://Zenodo.org/), [GitHub.com](http://GitHub.com/), [OpenCoDE](https://gitlab.opencode.de) und [Edoc.rki.de](http://Edoc.rki.de/) bereitgestellt:  

- [https://zenodo.org/communities/robertkochinstitut](https://zenodo.org/communities/robertkochinstitut)  
- [https://github.com/robert-koch-institut](https://github.com/robert-koch-institut)  
- [https://gitlab.opencode.de/robert-koch-institut](https://gitlab.opencode.de/robert-koch-institut)  
- [https://edoc.rki.de/](https://edoc.rki.de/) 



### Lizenz  

Der Datensatz "Daten der Notaufnahmesurveillance" ist lizenziert unter der [Creative Commons Namensnennung 4.0 International Public License | CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/deed.de).  

Die im Datensatz bereitgestellten Daten sind, unter Bedingung der Namensnennung des Robert Koch-Instituts als Quelle, frei verfügbar. Das bedeutet, dass jede Person das Recht hat, die Daten zu verarbeiten und zu verändern, Derivate des Datensatzes zu erstellen und sie für kommerzielle und nicht kommerzielle Zwecke zu nutzen. Weitere Informationen zur Lizenz finden sich in der [LICENSE](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/LICENSE)- bzw. [LIZENZ](https://github.com/robert-koch-institut/Daten_der_Notaufnahmesurveillance/blob/main/LIZENZ)-Datei des Datensatzes.  
<!-- FOOTER_END -->