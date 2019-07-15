# Wissenschaftliches arbeiten und guter wissenschaftlicher Stil

In diesem Dokument sammle ich die häufigsten Fehler, die mir bei wissenschaftlichen Arbeiten unter die Nase kommen und leite daraus Tipps und Regeln ab. Damit soll dieses Dokument dem Leser helfen, nicht selbst in die schlimmsten Fallen zu tappen. Ich empfehle für das Anfertigen wissenschaftlicher Arbeiten die Verwendung von Latex.

## Typische Fehler

- Leider neigen viele Menschen zu sehr langen Sätzen. Dabei verliert sich gelegentlich der Sinn der Aussage oder man verliert den Leser. Die Themen, die wir in der Wissenschaft behandeln sind kompliziert genug. Daher sollte man so einfach wie möglich schreiben.
- Bilder werden nicht mit einem Satz eingeleitet und darunter fest eingefügt. Stattdessen sollte man Latex das Setzen des Bilds überlassen und das Bild in einem Absatz erwähnen und beschreiben.
    - Bilderwähnungen gehören nicht in Klammern. Bilder sind wichtig und verdienen es vollständig in Sätze mit eingebaut zu werden.




## Allgemeine Tipps und Regeln:

1. **Kiss - Keep it simple stupid**
2. **Schreibe einfache, kurze Sätze**
    - Im Zweifel sind statt einem Satz zwei Sätze zu schreiben.
3. **Wer a) sagt, muss auch b) sagen**
    - Es gibt kein Kapitel 1.1 ohne ein Kapitel 1.2.
4. **Verwende keine Klammern**
    - Entweder eine Sache ist wichtig und muss in den Text oder sie ist unwichtig und kann weggelassen werden.
5. **Benutze niemals Synonyme**
    - Ist ein Ding ein Ding, dann bleibt es ein Ding bis zum Ende der Arbeit.
6. **Nutze das Glossar**
    - Spezielle Wörter und verschieden definierte Begriffe werden im Glossar festgelegt. 
    - Dadurch schafft man Eindeutigkeit in der Arbeit 
6. **Abkürzungen ***müssen*** eingeführt werden**
    - Abkürzungen müssen vorher im Text eingeführt werden und gehören außerdem ins Abkürzungsverzeichnis.
    - Das betrifft keine allgemeingültigen Abkürzungen, die man im Duden findet, wie: etc., u.a. ff., S., d.h., ...
    - Bsp.: Die elektromagnetische Verträglichkeit (EMV) lässt sich nicht durch die EMV, also sich selbst, erklären.
7. **Keine Randbemerkungen, keine Fußnoten**
    - In naturwissenschaftlichen und technischen Arbeiten werden Randbemerkungen und Fußnoten nicht gern gesehen. Stattdessen sollte man sauber mit \cite{} zitieren.
8. **Viele Bilder und Diagramme**
    - Menschen können Bilder besonders gut verstehen, daher ist es sinnvoll möglichst viele *aussagekräftige* Bilder und Diagramme in einer Abschlussarbeit unterzubringen. Eine gute Abschlussarbeit kann man wie ein Bilderbuch durchblättern und dabei die wichtigsten Erkenntnisse der Arbeit erfassen.
9. **Keine akausalen Beschreibungen**
    - ***NICHT***: Die Wäsche wurde getrocknet, weil sie zuvor gewaschen wurde. Das war nötig, weil sie verschmutzt war. Die Verschmutzung stammte von einem Fußballspiel.
    - ***SONDERN***: Wegen einem Fußballspiel war die Wäsche verschmutzt. Sie musste daher gewaschen und anschließend getrocknet werden.
10. **Ein Absatz - ein Gedanke**
    - Ein Absatz steht immer für einen zusammengehörigen Gedanken. Daher sollte man nicht 1000 verschiedene Themen in einen Absatz zwängen und nicht in mehreren Absätzen ständig zwischen den immer selben Gedanken springen. Arbeite kausal und strukturiert!
11. **Sei exakt**
    - Vermeide Füllwörter, nichts sagende Wörter, schwammige Begriffe und hohle Phrasen! 
    - Bsp.: anscheinend, etwa, bestimmt, fast, gewiss, selbst, sogenannt, kurze Zeit, sehr genau, 
12. **Saubere Formeln**
    - Formeln und Rechenwege sollten so gestaltet sein, dass man auf Anhieb sieht, wie sie zustande gekommen sind. Auch Randbedingungen wie zum Beispiel `τ = RC` sollten sich in den Formeln und Rechenwegen wiederfinden.
13. **Beispiele erfordern Belege**
    - Beispiele sind besonders wirkungsvoll, wenn man für jedes Beispiel eine eigene Quelle vorweisen kann. (außerdem kann man so schnell viel gute Literatur in die Arbeit bekommen)

## Typische Struktur einer wissenschaftlichen Arbeit in der Elektrotechnik

* Aufgabenstellung
* Sperrvermerk
* Danksagung
* Kurzfassung / Abstract
* Inhaltsverzeichnis
* Abbildungsverzeichnis
* Tabellenverzeichnis
* Glossar
* Abkürzungsverzeichnis
* Symbolverzeichnis
* 1 Einleitung
    * 1.1 Motivation - Warum ist diese Arbeit notwendig? Welches Problem besteht?
    * 1.2 Beschreibung der Ausgangssituation - Welche Situation habe ich an der Arbeitsstelle vorgefunden? Welche Dinge stehen mir zur verfügung
    * 1.3 Zielstellung
* 2 Grundlagen
    * 2.1 Plasma
    * 2.2 Pulsweitenmodulation und Burst
    * 2.3 Bustechnik
    * 2.4 Elektromagnetische Verträglichkeit
* 3 Stand der Technik
    * 3.1 Plasma in Technik und Industrie
    * 3.2 Aktuelle plasmatechnologische Forschungsprojekte
    * 3.3 Konkurrenzprodukte
* 4 Recherche
    * 4.1 Vorhandene Hardware
    * 4.2 Entwicklungsstand des Plascade Systems
    * 4.3 Marktüberblick zu Industriebusschnittstellen
    * 4.4 Eingrenzung der Industriebusschnittstellen
    * 4.5 Leiterplattenbusse an STM32 Mikrocontrollern
* 5 Konzept
    * 5.1 Konzepte für die äußere Schnittstelle
    * 5.2 Auswahl eines Konzepts für die äußere Schnittstelle
    * 5.3 Aufgabenverteilung der Elektronik im Plascade System
    * 5.4 Konzepte für die interne Kommunikation
    * 5.5 Auswahl eines Konzepts für die interne Kommunikation
    * 5.6 Ein Bussystem für die interne Kommunikation
* 6 Hardware
    * 6.1 Kommunikationsplatine
    * 6.2 Steuerplatine
    * 6.3 Busplatine
    * 6.4 Adapterplatine (optisch-elektrisch)
    * 6.5 Leistungsplatine
* 7 Firmware
    * 7.1 Entwicklungswerkzeuge
    * 7.2 Kommunikationsplatine
    * 7.3 Steuerplatine
* 8 Modultest
    * 8.1 Test der Kommunikationsplatine
    * 8.2 Test der Steuerplatine
    * 8.3 Test der Busplatine
    * 8.4 Test der Adapterplatine (optisch-elektrisch)
    * 8.5 Der Prototyp eines Plascade Moduls
* 9 Diskussion
    * 9.1 Fazit
    * 9.2 Fehler und Probleme
    * 9.3 Ausblick


### Aufgabenstellung

An dieser Stelle kann die originale Aufgabenstellung der Praxisstelle angeführt werden.

### Sperrvermerk

Falls die Arbeit Firmengeheimnisse enthält, kann ein Sperrvermerk dafür sorgen, dass eine Arbeit erst zu einem späteren Zeitpunkt für die Öffentlichkeit zugänglich gemacht wird. Ein typischer Zeitraum sind 5 Jahre.

### Danksagung

Bei der Entstehung einer wissenschaftlichen Arbeit sind viel Menschen beteiligt. Daher kann man sich an dieser Stelle bei allen Leuten bedanken, die zum gelingen der Arbeit geholfen haben. Das gilt sowohl fachlich durch Wissensvermittlung und praktische Anleitung, als auch sozial durch die Unterstützung des Partners, der WG oder der Familie. Wenn man es unbedingt möchte, kann man an dieser Stelle auch seinem Goldhamster danken, man sollte aber bedenken, dass dieses Werk noch viele Jahre für viele Menschen zugänglich sein wird. Daher sollte man nicht zu skurril werden.

### Kurzfassung / Abstract

In Kurzfassung und Abstract befindet sich exakt derselbe Text. Die Kurzfassung wird in deutscher Sprache verfasst, das Abstract hingegen in Englisch. In der Wissenschaft wird der Begriff *Abstract* wesentlich häufiger verwendet, als der Begriff *Kurzfassung*

Im Abstract wird die wissenschaftliche Arbeit in 3-4 Sätzen zusammengefasst. In wissenschaftlichen Suchmaschinen entscheiden Wissenschaftler anhand des Titels und des Abstracts, ob sie eine Arbeit lesen oder nicht. Hier heißt es: kurz, knackig und prägnant. 

Im Abstract liegt der Fokus auf der Zielstellung und dem geplanten Prozess. Eine These kann auch Teil des Abstracts sein.

### Inhaltsverzeichnis

Im Inhaltsverzeichnis wird sämtlicher Inhalt nach dem Titelblatt aufgeführt. Der Übersicht halber werden typischerweise nur zwei Gliederungsstufen aufgeführt. Also zum Beispiel: 1, 1.1, 1.2, 2, 2.1, 2.2, 2.3, 3, ...  

Es gibt eine Kontroverse darüber, ob das Inhaltsverzeichnis selbst im Inhaltsverzeichnis aufgeführt werden sollte. Wenn Sie es einfach hineinschreiben, machen Sie erst mal nichts verkehrt.

### Abbildungsverzeichnis

Im Abbildungsverzeichnis stehen die Nummern und Namen all ihrer Abbildungen mit der Seite, auf der sie gefunden werden können. Gute Textverarbeitungsprogramme können Abbildungsverzeichnisse automatisiert anlegen.

### Tabellenverzeichnis

Im Tabellenverzeichnis stehen die Nummern und Namen all ihrer Tabellen mit der Seite, auf der sie gefunden werden können. Gute Textverarbeitungsprogramme können Tabellenverzeichnisse automatisiert anlegen.

### Glossar

Im Glossar stehen alle besonderen Fachwörter dies Sie verwenden mit einer zugehörigen Definition. Das Glossar hat eine besondere Wichtigkeit, weil Sie hier explizit klar machen können, von was Sie sprechen, wenn sie bestimmte Begriffe verwenden. Das ist insbesondere dann wichtig, wenn die Begriffe aus der Fachsprache stammen oder wenn sie in verschiedenen Disziplinen verschiedene Bedeutungen haben. 

### Abkürzungsverzeichnis

Jeder Begriff, den sie Abkürzen möchten, muss bei der Ersterwähnung im Text mindestens ein Mal ausgeschrieben werden. Die Abkürzung wird in Klammern dahinter gesetzt.
Zum Beispiel:

    Die Entladungen kalter Atmosphärendruckplasmen erzeugt Elektromagnetische Störungen (EMS). Diese EMS können zu weiteren Problemen führen. ...

Alle im Text verwendeten Abkürzungen werden zusammen mit ihrem ausgeschriebenem Wort im Abkürzungsverzeichnis festgehalten.

### Symbolverzeichnis

Während einer wissenschaftlichen Arbeit hantiert man oft mit vielen Gleichungen. Im Formelverzeichnis, werden sämtliche verwendeten Formelzeichen mit ihrer zugehörigen Bedeutung aufgelistet. Es empfiehlt sich, die Formelzeichen trotzdem auch immer im Text um die entsprechende Formel zu erklären!

### 1 Einleitung

Hier können ein paar einleitende Worte zur Praxisstelle und ihrem Bezug zum Thema der Arbeit stehen.

#### 1.1 Motivation 

Warum ist diese Arbeit notwendig? Welches Problem besteht? Warum existiert dieses Problem? Was wird mit der Lösung des Problems besser?

#### 1.2 Beschreibung der Ausgangssituation 

Welche Situation habe ich an der Arbeitsstelle vorgefunden? Welche Komponenten/Materialien/Maschinen stehen mir zur Verfügung?

#### 1.3 Zielstellung

Was ist das Ziel meiner Arbeit? Welches Problem soll gelöst werden?

### 2 Grundlagen

Die Grundlagen stehen in einer wissenschaftlichen Arbeit am Anfang. Das liegt daran, dass hier alles steht, was notwendig ist um die nachfolgenden Ausführungen der wissenschaftlichen Arbeit zu begreifen. Stellen Sie sich vor, ihre Großmutter müsste dazu in der Lage sein ihre Arbeit grundlegend zu verstehen. Hier müssen Sie ihr alle Grundlagen erklären, die dazu notwendig sind.

Zitieren sie in diesem Kapitel aus guten Fachbüchern!

### 3 Stand der Forschung und Technik

In diesem Kapitel sollen Sie zeigen, dass sie wissen, wo Technik und Forschung aktuell gerade stehen. Dazu analysieren Sie aktuelle Paper und Patente nach den Technologien, die Sie verwenden und/oder entwickeln wollen.

Außerdem können Sie an dieser Stelle den Markt nach Produkten in diesem Bereich durchsuchen und zum Vergleich heranziehen. Dazu sind leider oft nur Onlinequellen verfügbar.

Zitieren Sie in diesem Kapitel aus möglichst viel aus aktuellen Papern und Patenten. Die neusten auf dem Markt verfügbaren Geräte müssen Sie hier leider oft als Online Zitat angeben. Vermeiden Sie Onlinezitate sonst so gut es geht!

### 4 Recherche (Optional)

Sie können ein separates Kapitel schreiben, in dem Sie transparent machen, nach welchen Kriterien Sie nach Lösungen zu ihrem Problem gesucht haben. Dabei kann die verfügbare Hardware eine wichtige Rolle spielen.

### 5 Konzept (Optional)

Basierend auf ihren Recherchen können Sie ein Konzept erstellen, welches die Lösung ihres Problems vorzeichnet. Darin sollte auf Skizzen Ebene klar die Struktur ihrer ihr Lösung zum Vorschein kommen.

### 6 Hardware

In diesem Kapitel schreiben Sie, welche Hardware Sie verwenden, wie Sie diese konstruiert und zusammengebaut haben. In diesem Kapitel können Sie bereits auf Probleme und Fehler bei der Arbeit mit ihrer Hardware eingehen.

### 7 Firmware / Software

In diesem Kapitel wird die konstruierte Hardware mit Code zum Leben erweckt. Ein Programmablaufplan/Strukturplan, sowie eine detaillierte Beschreibung der wichtigsten/interessantesten Stellen Ihres Codes sind in diesem Abschnitt Pflicht. Auch ihre Entwicklungswerkzeuge sollten Sie kurz erwähnen.

Als Firmware wird übrigens das bezeichnet, was eine Maschine zum arbeiten benötigt, womit der Benutzer typischer Weise aber eher nicht in Berührung kommt (Firmware des WLAN Routers). Software ist hingegen das, was auch direkt vom Benutzer verwendet (Firefox/Chrome/Edge Internetbrowser auf dem Computer).

### 8 Messungen / Modultest

Wissenschaft ist es immer nur dann, wenn man Erkenntnisgewinn hat. Daher ist eine wissenschaftliche Arbeit nur dann wissenschaftlich, wenn man irgendetwas misst. Typischerweise misst man, ob die konstruierte Maschine so funktioniert, wie erwartet. Funktionstests und Messungen jeglicher Art sind das Herzstück Ihrer Arbeit. Zeigen Sie, was Ihre Entwicklung kann!

### 9 Diskussion

In der Diskussion werden die Ergebnisse der Arbeit kurz zusammengefasst. Wissenschaftler, die sich ihre Arbeit ansehen, werden nach dem Titel und dem Abstract direkt die Diskussion lesen. Wenn auch die Diskussion vielversprechend aussieht, wird ihre Arbeit tatsächlich gelesen.

#### 9.1 Fazit

Hier fassen Sie Das Ergebnis Ihrer Arbeit kurz und prägnant zusammen. Im Gegensatz zum Abstract schauen Sie hier maßgeblich auf das Ergebnis. Im Abstract spielt die Zielstellung und der Prozess eine größere Rollen.

#### 9.2 Fehler und Probleme

Dieser Teil wird unsinniger Weise oft ausgelassen. Für nachfolgende Arbeiten ist es aber sehr wichtig zu sehen, welche Fehler und Probleme hat es während der Arbeit gegeben. So kann man verhindern, dass ein zweites Mal ein falscher Ansatz gewählt wird. Auch scheitern ist wissenschaftliches Arbeiten, solang das Scheitern gut dokumentiert und erklärt ist! Nehmen Sie sich Zeit für diesen Absatz.

#### 9.3 Ausblick

Zum Abschluss ihrer Arbeit kommt der Ausblick. Überlegen Sie, welche Schritte als nächstes Folgen sollten. An welcher Stelle kann noch viel heraus geholt werden? Wo kann noch ein gutes Feature eingebaut werden? Auf welche Anwendungsgebiete lässt sich Ihre Entwicklung noch ausweiten? 

Der Ausblick behandelt die mögliche Zukunft und ist daher auch so zu schreiben: "könnte gemacht werden", "ist die Möglichkeit gegeben", ... 

#### Literaturverzeichnis

Im Literaturverzeichnis wird alle Literatur (Bücher, Paper, Patente, Websites, Datenblätter, ...) angeführt, die für das Erstellen der wissenschaftlichen Arbeit notwendig war. Gute Textverarbeitungsprogramme können Literaturverzeichnisse automatisiert anlegen. 

Bei der Verwaltung von Literatur können Programme wie JabRef oder Citavi helfen!

#### Anhang

Im Anhang befinden sich alle Dokumente, die zu groß sind, um sie direkt in der Arbeit unterzubringen. 
Zum Beispiel:

- Schaltpläne
- Boardlayouts
- Programmablaufpläne
- Zeichnungen von erstellten Konstruktionen

Außerdem können im Anhang Dokumente aufgeführt werden, die nur indirekt mit der Arbeit zu tun haben.
Zum Beispiel:

- Auszüge aus wichtigen Datenblättern
- Kalibrierschein von Messgerät A und B
- Verzeichnis des beiliegenden Datenträgers



## Was gehört auf den beiligenden Datenträger

Als beiliegender Datenträger wird eine CD, eine SD-Karte oder ein USB-Stick bezeichnet, welcher wichtige Dokumente der Arbeit in digitaler Form enthält. Diese Daten sind sehr wichtig, um die Arbeit ggf. einfach und schnell fortführen zu können.

- die Abschlussarbeit selbst 
    - als PDF
- Schaltpläne und Boardlayouts 
    - als Quelldaten und
    -  als PDF
- Programmablaufpläne 
    - als PDF
- Konstruktionen 
    - als Quelldaten und 
    - als PDF-Zeichnung
- Literatur, die nicht eindeutig oder nicht ohne Weiteres zugänglich ist
    - Datenblätter
    - Vorträge
    - Poster
    - Interviews
    - ...




# Arbeitsgruppe Laser- und Plasmatechnik

- **Vorsicht [!] :** Wir unterscheiden in unserer Arbeitsgruppe zwischen Gleichgewichts- und Nichtgleichgewichtsplasmen. Die Begriffe thermische und nicht thermische Plasmen sind teils sehr verwirrend und ungenau, daher verwenden wir sie nicht. So ist die Bogenentladung zwar heiß, kann aber nicht zu den Gleichgewichtsplasmen gezählt werden. Das sollte man gut unterscheiden können.
- Die Paschenkurve ist ein wichtiger Graf, der viel zum Verständnis von Plasmaentladungen beiträgt. Diese sollte man gut verstanden haben und erklären können.
