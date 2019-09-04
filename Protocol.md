## 2019-09-04
**Participants**
- Jan
- Jonathan
- Julian
- Marcel
- Pascal

#### Progress:
- Verifikation genauer angeschaut: 7 Queries sind hinzugekommen, 6 von dem PR hätten wir vor einem Monat ausführen können. Seit dem Alias-PR sind diese unterstützt.
- Query 39: Im Query-Repo, von dem wir geforkt haben, sind kleine Änderungen vorhanden. In Query 39 gibt es einen Faktor 1, der mit einem Aggregations-Wert multipliziert wir. Diese Multiplikation ist nicht im Original-Template zu finden.
- Parallelisierung: Weiterhin wurde sich mit vTune beschäftigt, hier gab es aber keinen großen Fortschritt: Viele Fehlermeldungen.
- Validate-Operator ist einer der teuersten Blöcke im DS-Benchmark. Von Jan angesprochene Validate-Optimierung kann die Performance schon deutlich verbessern.
- JoinPredicateReorderingRule: Estimation von mehreren Prädikaten eines Joins. Starke Performance-Verbesserung für Query 93. Die Regel braucht jedoch Cost Estimation, diese funktioniert aktuell nur für Inner-Equi-Joins.
- JoinOrderBenchmark kann aktuell nicht durchgeführt werden. Dies liegt wahrscheinlich an dem TableGeneratorPR

#### TODOs:
- [ ] Bringen unsere drei Optimierungen bei diesen neuen 7 Queries Performance-Verbesserungen?
- [x] Den Repo-Owner der Queries fragen, was er für Änderungen an den Queries gemacht hat.
- [ ] vTune benötigt mehr Speicher. Dieser wird heute noch bereitgestellt und Julian schaut sich weiterhin die Parallelisierung an.
- [x] Nicht weiter mit Validate beschäftigen
- [x] Fix null-issue im JoinOrderBenchmark, der seit dem TableGenerator-PR vorhanden ist.
- [ ] Fix issue [#1768](https://www.github.com/hyrise/hyrise/issues/1768)
- [ ] abstract_join_ordering_algorithm.cpp, line 54, 82 anpassen: Lässt sich nicht in Kürze lösen
- Präsentation:
  - WITH query in Memoization-Part erwähnen
  - Auf Herausforderungen, jedoch nicht Formatierungs-Probleme eingehen
## 2019-08-28
**Participants**
- Jonathan
- Marcel
- Markus
- Pascal

#### Progress:
- Table Generator PR is merged :tada:
- Q93 konnte optimiert werden auf unter 0,5 Sekunden, betrachtung der Secondary-Prädikate
- OR to UNION Q35 Optimierung

#### TODOs:
- Vortrag:
- 30 Minuten Vortrag
- Zwischenpräsentation ist schon einige Wochen her, wir sollten das Erzielte vom Beginn des Projekts bis zur Zwischenpräsi aufgreifen.
 - TPC-DS allgemein
 - Tooling
 - ...
- sehr kurz auf Schwierigkeiten mit gegebenen Artefakten eingehen
  - use after free
  - wall of shame (45.ans)
- Präsentation soll bis zum 04.09. stehen
- Outline sollte am besten schon in den nächsten Tagen stehen

## 2019-08-21
**Participants**
- Jonathan
- Julian
- Pascal
- Markus
- Jan

#### Progress
- Q93: new join predicate ordering rule
- vtune rumspielen
- feedback Q35 einarbeiten


## 2019-08-14
**Participants**
- MP-Team
- Markus
- Jan

#### Progress
- Q31: Teilbaum-Duplikat-Eliminierung, gelöst im LQP-Translator nach umfangreichen Versuchen auf Optimizer-Rule-Ebene.
- Einarbeitung in Scheduling, Problematik: in einigen Operatoren werden leere Tasks erzeugt, die verarbeitet werden. Wenn der Task ausgeführt wird, returnt dieser sofort (leerer Task). Da diese leeren Tasks auch verarbeitet werden, ist dies unnötiger Overhead.
- Table Generator: Speicherprobleme, Speicher-Bereiche werden nicht vollständig korrekt freigegeben. Aktuell ist unklar, welche Ursache dies hat oder um wie viel Speicher es sich tatsächlich handelt.
- Q35: Umformulierung von OR zu UNION unter Verwendung von UnionPositions, Problematik: Projektion mit UnionPositions liefert falsche Ergebnisse; Zugriff auf eine spezifizierte Spalte resultiert in einem Out-Of-Range-Fehler (ColumnID nicht vorhanden). UnionPositions versucht auf eine Spalte mit ColumnID 2^16 zuzugreifen bei einer Tabelle mit 8 Spalten.

#### Next Tasks: 
- Untersuchen, ob Indexe die Performance verbessern können
- Scheduling: Wie lange laufen die kleinen Tasks überhaupt? Das letzte MP-Projekt hat identifiziert, dass leere Tasks erstellt wurden. Dies wurde bereits behoben. Der nächste Schritt wäre nun, die kleinen Tasks direkt auszuführen.
- Table Generator Memory Issue: psrecord nutzen, um zu schauen, wie sich über die Zeit der Speicherverbrauch verändert hat. Generiere die Daten -> Graph anschauen -> Speicher freigeben -> untersuchen, wie viel Speicher nicht freigegeben wurde.
- Q35: Oben erläuterte Problematik fixen

## 2019-08-07
**Participants**
- MP-Team
- Markus
- Jan

#### Progress
- Q93: disable join ordering rule, try swapping joins; maybe increase cost estimation factor of multi predicate joins?
- parallelization: vtune -> look for low hanging fruit, cost estimation later

## 2019-07-17
**Participants**
- MP-Team
- Markus
- Jan

#### Progress
- Q31: nicht zu viel Zeit in Literaturrecherche stecken
- TODO: Termineinladung schicken / absagen


## 2019-07-03: Midterm Presentation Feedback
- Teilplan wiederverwenden:
  - Hash-Werte für LQP-Teilbäume zu erstellen ist nur der erste Schritt, Hash-Werte sind nicht eindeutig: Wenn Hash-Werte gleich sind, müssen die Teilbäume noch auf Gleichheit geprüft werden
- Duckdb.org: Werte und Pläne mit unseren vergleichen

## 2019-06-26

**Participants**
- MP-Team
- Markus
- Jan
- Moritz

#### Progress
- Submodules (Toolkit)
  - Answer files are not consistent (looking at you, 45.ans)
- Automatic Verification
- Profiling
  - Table Scan, Validate, Hash Join
  - Jan sends us a presentation of the previous Hyrise Master Project
    - TODO: Look at console output
  - Looked into LQP for query 31
    - many redundancies
    - TODO: Do not execute the same Sub-LQP twice
      - Hash LQPs, put them into an unordered map, look if they have already been computed, diamond structure
      - Also useful for TPC-H 15
- Blacklist for File-Based Benchmark
- CNT1, CNT2, CNT3
  - JoinGraphStatisticsCache breaks
    - TODO: Talk to Moritz
    - TODO: Just detect nasty cases, do not implement them
- Tests for the Table Generator
- Blog Article #2 Released
- WITH --> + 3 / 12 Queries
- Intermediary Presentation

## 2019-06-19

**Participants**:
- MP-Team
- Jan

#### Progress
- clarify validation, qualification, verification confusion
- build tpcds-tools from source (in third-party folder, no submodule) using CMake, disable warnings for tpcds tools if FullCI does not build them
- remote debugging: everyone uses gdb over ssh
- tpcds WITH queries don't run because of other problems, WITH might work fine

#### Future Plans
- intermediate presentation on 3rd July 11:00 20min, slides, eg. comparison complexity tpch tpcds



## 2019-06-12

**Participants**:
- MP-Team
- Markus
- Jan

#### Progress
- TODO: query 35 is slow -> try hacky optimization first, then fix SubQueryToJoinRule
- jenkins failed on master -> just random network failure
- TODO: dsdgen as submodule not as binary but with source files and CMakeLists.txt
- TODO: upload 2nd medium article as draft, then request jan's feedback
- 3rd medium article, 2 weeks after 2nd article is fine, first more benchmarks, fix query 35
- TODO: use verification data and queries, sqlite verification with --validate (--verify?) only for queries that run without modification
- validation is not done, qualification = verification

#### Future Plans
- TODO: intermediate presentation, 15 - 20 min, 26.6. 13:00



## 2019-06-05

**Teilnehmer**:
- MP-Team
- Markus
- Jan
- Moritz

#### TOP 1: Fortschritt
- Column Comparison, bereits im Master
- STDDEV: Aktuell verwendete Formel ist ungenau, Implementierung des Welford's Online Algorithm
- File-based Benchmark: Feedback muss eingepflegt werden
- Aliases: Feedback wird aktuell eingepflegt
- Verification: Die Queries, die laut SQLite leere Ergebnisse liefern, sollen mit dem TPC-DS Antwort-Set überprüft werden. Hier reicht es, händisch die relevanten Queries zu prüfuen. Dies muss architektonisch nicht schön sein
- Table Builder: Feedback wird aktuell eingepflegt, sollte bald gemergt werden können.
- Medium Article: Draft ist fertig, Markus und Jan haben zwei kleine Punkte, die noch eingepflegt werden sollen.

#### TOP 2: Messungen
- Wir sollen anfangen Messungen durchzuführen: Erntet die low-hanging fruits!

## 2019-05-29

**Teilnehmer**:
- MP-Team
- Markus
- Jan
- Moritz


#### TOP 1: Repo
* Neues Repo in neuer Org *hyrise-mp*: 
* Altes Repo weitgehend vollständig migriert
→ Pull-Requests können nun gestellt werden


#### TOP 2: Table Builder

* TableBuilder für TPC-DS angepasst
	* NULL value support eingebaut


#### TOP 3: Features

* SQL Parser: `WITH` implementiert
* Aliases fertig
* Standard-Abweichung weitgehend fertig
* Aggregate Sort implementiert

#### TOP 4: Paper durchgearbeitet
* *Why you should run TPC-DS: A workload analysis*, 2007
* Jonathan hat eine Summary erstellt (→ Slack)


#### TOP 5: Queries & Verifikation
* Queries für Scale-Faktor 1 hinterlegen
	*  offizielle Substitution Parameter für Validierung verwenden
	*  Formatiert
* Queries für höhere Scale-Faktoren erstmal nicht einbinden/betrachten
* Verifikation: Query Templates mit offiziellen Substitution Parametern auf Github
	* Tabellen-Generator Seed?


#### Ziele für nächste Woche

* Blog Post #1 fertigstellen
* TableBuilder fertigstellen
* SQL Translator: WITH einbinden
* Aliases

#### Feedback

* PR-Liste im Hyrise-Repo soll aufgeräumt bleiben, nur stellen wenn fertig
	* PRs genau reviewen
* Performance Analyse der 18 Queries, die schon laufen.
	* TPC-DS Query-Laufzeiten von PostgreSQL zu Rate ziehen → Jan fragen

## 2019-05-22

**Teilnehmer**:
- MP-Team
- Jan
- Markus
- Moritz

**TOP 1: Aktuelle Baustellen**

- Eine Column mit verschiedenen Aliases: IDs für Expressions sind nicht wünschenswert. Das Problem soll von hinten angegangen werden: Welche Informationen braucht der Alias-Node, um eine Spalte (z. B. COUNT(*)) als mehrere Spalten darzustellen?
- AggregateResult um ein current_secondary_aggregate zu erweitern ist nicht die eleganteste Lösung. Da jedoch parallel Moritz an einer neuen Implementierung der Aggregate arbeitet, ist es hier nicht sinnvoll weiterhin Zeit in die Implementierung einer eleganteren Lösung zu stecken.
- Ein PR für den TableBuilder soll gestellt werden, auch, wenn die Null-Value-Funktionalität derzeit nicht genutzt wird.
- Julian, Jan und Markus setzen sich zusammen und reden über den Blog-Artikel. Diese Woche soll der erste veröffentlicht werden, in der nächsten Woche der Zweite.

## 2019-05-17

**Teilnehmer:**
- MP-Team
- Jan

**TOP 1: Fortschritt der letzten zwei Wochen**
 - Hyrise-Feature (done): Implementierung File-Based TPC-DS
 - Offline query verification mithilfe von Postgres, händisch
 - Anpassung der Queries: Nicht alle konnten von Postgres verarbeitet werden, deshalb wurden einige wenige Query-Templates leicht verändert --> der aktuelle Query-Satz (99 Q.) kann von Postgres verarbeitet werden
 - Analyse der Queries: Welche können verarbeitet und verifiziert werden? siehe Pipeline
 - SQLite verification (done): Hinzufügen von Inidizes für Primary- und Foreign keys
 - SQLite verification (done): Vergleich Actual table & expected table: Vergleich der Spalten-Namen ist nun case-insensitive
 - Hyrise-Feature (done): `SUBSTR`: remove spaces in column name `SUBSTR(x, y, z)` --> `SUBSTR(x,y,z)`
 - Hyrise-Feature (in progress): Same Aggregation Alias for Different Aggregates (#38): Vermutlich viel Aufwand für wenig Funktionalität
   - Jan: Implementieren, wenn Aufwand gering ist
 - Hyrise-Feature (in progress): `STDDEV_SAMP`
 - Hyrise-Feature (in review): Allow reference to original column name with alias
 - Hyrise-Feature (in progress): Data-Generator --> `TableBuilder` muss angepasst werden, Unterstützung von Null-Values
 - Blog post (done): TPC-DS
   - Jan: Er und Markus geben noch detailliertes Feedback
 - Parser-Intro für Julian von Moritz
 - Parser-Feature (in progress): `WITH`

**TOP 2: Verification**
- TPC-DS bietet Resultset; hierbei muss jedoch jedes Result einer Query manuell angepasst werden (Hauptaufwand). Jedoch gibt es bereits online verfügbare Versionen, in denen die Parameter bereits eingetragen wurden.
   - Jan: Es ist sinnvoll, das zu nutzen.

**TOP 3: PR an `hyrise/hyrise` stellen können**
- Jan: Unser Repo wird Public gemacht
   - [x] README anpassen
   - [x] Viele kleine PRs stellen



## 2019-05-08
**Teilnehmer:**
- Pascal
- Julian
- Marcel
- Moritz

**Themen**
- Ergebnisvalidierung: verwenden **sqlite**, da einfacher, und nicht postgres
- Baustellen: 
  - SQL parser features
  - hyrise features
  - performance
  - correctness
- Ressourcen in Sachen SQL (Empfehlung Moritz): [CMU Database Group, youtube.com](https://www.youtube.com/channel/UCHnBsf2rH-K7pn09rb3qvkA)
- Angebot von Moritz: Gemeinsam ein Feature im SQL Parser implementieren (z.B. `WITH`)



## 2019-05-02
**Teilnehmer:**
- Pascal
- Julian
- Marcel
- Markus
- Jan
- Moritz

**Topics**
- Alibaba hat TPC-DS Zahlen veröffentlicht

- SQL-Queries:
  - Zunächst: SQL-Files einmalig generieren und wiederverwenden.
  - Zu gegebener Zeit vielleicht: *"hardcoded queries"* à la TPC-H zur Beschleunigung
  - Moritz guckt sich 'WITH'-Support an und implementiert es eventuell direkt
- Datengenerierung: Nicht zu viel Zeit investieren!
- Bis zum nächsten Treffen: 
  - [x] _Zahlen_ liefern → Liste:
    - Welche Queries laufen?
    - Query-Performance


## 2019-04-26 #2 - Parallelization / master thesis Leander
Teilnehmer:
- Pascal (Protokollant)
- Jonathan
- Julian
- Marcel
- Markus
- Jan
- Leander
- Toni

#### tools
- see hyrise wiki on performance evaluation
- see Leander's master thesis for more tools
- Intel VTune Amplifier 
- c++filt for demangling
- Intel memory latency checker
- pcm - performance counter monitor



## 2019-04-26 #1
Teilnehmer:
- Pascal (Protokollant)
- Jonathan 
- Julian (Moderator)
- Marcel
- Markus
- Jan

#### Wöchentliches Meetings mit Betreuern
- grundsätzlich mittwochs 10:00 (ab 22.5.)
- am 2.5. um 10:00
- am 8.5. Treffen entfällt
- am 17.5. um 10:00 - Einladung
- 22.5. - Einladung

#### scale factor
- system test for dbgen
- cache binary tables for other tests

#### file based benchmark
- use atom/sublime with multi cursor support to get name and type for all tables

#### TPC-DS paper
- refresh/update data not considered for now
- use existing benchmark runner option --clients to simulate multiple query streams
- final tpc-ds score not that important for us, focus on isolated queries

#### query analysis
- date + 14 days - not important. for tpch: done in query generator

#### Podium
- 1.7. 17:00 HS1
- 5 min pro Projekt
- erste Ergebnisse präsentieren

#### Scrum
- unterstützt explorativen Charakter des Masterprojekts nicht so gut
- Betreuer können nicht die Rolle des product owners übernehmen





## 2019-04-17 #2
Teilnehmer:
- Pascal 
- Jonathan (Moderator)tpcds
- Julian
- Marcel (Protokollant)

#### Rollen während eines Meetings
- Protokollant und Moderator werden spontan vor den einzelnen Meetings festgelegt
- Für das Protokoll wird eine Wiki-Page genutzt, die mit jedem Meeting wächst
- Ein Template wird für jedes Meeting genutzt

#### Wiki
- wir nutzten das Wiki als zentrale Sammelstelle für relevante Links (Kommunikations-Channel, Literaturreferenzen)
- im Wiki wird es einen Bereich geben, in dem TPC-DS-relevante Inhalte verlinkt werden

#### Literatur-Recherche
- bei jedem Sprint soll sich ein Paper angeschaut werden
- potentiell wertvolle Papers sollen direkt im Wiki verlinkt werden. Dies macht es für den nächsten Untersuchenden einfacher, ein Paper auszuwählen.

#### Projekt-Prozess
- wir nutzen Scrum
- Product-Owner: Markus oder Jan
- Scrum-Master: Jonathan
- TODOs, die nicht Code-related sind, werden als Note im Github-Projekt-Board eingetragen.
- wir nutzen 2-Wochen-Sprints. Der aktuelle geht noch bis 03.05.2019
- Freitag ist das Ende der Woche. Sprints enden freitags.
- Wir nutzen GitFlow als Branching-Modell, jedoch ohne den `develop`-Branch
- der sekundäre Name eines Branches bildet sich wie folgt: `(Issue No.)_(Namens-Initialien)_(beschreibender Name)`
- Merges in den Master geschehen ausschließlich per Pull-Requests

#### Regelmäßige Meetings
- Mittwoch, 9:00 - 12:30 Uhr
- Freitag, 9:00 - 15:00 Uhr 

## 2019-04-17 #1 
Teilnehmer:
- MPT (Master-Projekt-Team)
- Markus
- Matthias
- Moritz

#### TPC-DS
- FETCH wird im TPC-DS verwendet. Ist es identisch zu LIMIT? LIMIT war lange eine Erweiterung des SQL Standards und in Hyrise implementiert.
- DB-Dialekt: Postgres (!) oder MySQL (?) verwenden
- Schauen, was der SQL Parser aktuell verarbeiten kann
- Welche Queries werden aktuell unterstüzt?
- Welche Queries benötigen welche Funktionalitäten? Matrix erstellen.
- CSV generieren aus DB-Gen. Dieses generiert uns eine TBL-Datei. Die vom TPC-DS Generator erstellten Tabellen können wir aus Hyrise exportieren in CSV Datei. Somit haben wir 2 CVS Dateien, die gleich sein sollen.
- TPC H Table generator.

#### Orga
- Regelmäßigen Termin finden
- Resourcen definieren
- Ergebnisse dokumentieren
- Regelmäßig Blog füllen
- Wir sollten uns die Blog-Posts anschauen
- Wir probieren, das Wiki für die Protokolle zu nutzen: Markdown

## Kickoff Notes

### Ziele der Veranstaltung

* Zwischenpräsentation
* Endpräsentation: Hoher Stellenwert
* Posts im Hyrise-Blog (ca. alle 2-3 Wochen)
* *Optional:* Erstellung eines Papers

Keine Ausarbeitung!

### Projektfahrplan

1. TPC-DS Benchmark ans Laufen bekommen
2. Spezialisierung vornehmen: z.B. Parallelisierung, SQL, Optimizer...
3. Zwischenpräsentation → Feature-Matrix
4. tbd..

### Tipps

* Dokumentieren, falls man sich vom Standard wegbewegt