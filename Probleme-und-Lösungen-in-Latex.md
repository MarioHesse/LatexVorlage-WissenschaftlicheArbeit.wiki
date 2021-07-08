## Dokumentenklasse

* Als Dokumentenklasse empfiehlt sich `scrartcl`. Dabei handelt es sich um eine Dokumentenklasse für Paper, welche speziell für das Deutsche optimiert ist.
* Einbindung im Dokumentenkopf: `\documentclass[12pt,a4paper,parskip=full+]{scrartcl}` 
    * 12pt - Schriftgröße
    * a4paper - Papiergröße A4
    * parskip=full+ - Ein kleiner Abstand nach jedem Absatz erhöht die schnelle Lesbarkeit.


## Absätze

*  Latex erkennt Absätze und teilt sie automatisch auf die Seiten auf. Dazu müssen Absätze besonders gekennzeichnet werden.
* `\par` - Ein Absatz wird immer mit `\par` oder einer Leerzeile abgeschlossen.
* `\\` - Ein Absatz wird nie(!) mit dem `\\` Operator abgeschlossen. Bei `\\` handelt es sich um einen nicht exakt definierter Operator, der in verschiedenen Umgebungen verschiedene Funktionen hat. Latex erkennt keinen Absatz!


## Zeichen


## Neue Seite

* Man benutzt `\clearpage` und `\newpage` ausschließlich, um große Kapitel oder Sonderseiten voneinander zu trennen. Mitten in einem Kapitel sollte man diese Befehle auf keinen Fall verwenden!




## Itemize

* Zeilenabstand einstellen: Mit den folgenden Zeilen im Header kann der Zeilenabstand von itemize Umgebungen auf einen vernünftigen Wert eingestellt werden.
```latex
\usepackage{enumitem}
\setitemize{noitemsep,topsep=0pt,parsep=0pt,partopsep=0pt}
```


## Gleitumgebungen

* unter Gleitumgebungen versteht man in Latex alle beweglichen Objekte wie Bilder, Tabellen, Code Auszüge, etc
* Gleitumgebungen werden prinzipiell mit `{htbp}` (here top bottom page) eingebunden. Latex macht deswegen einen guten Textsatz, weil man ihm die Freiheit lässt, sämtliche Gleitumgebungen frei zu positionieren.
* Gleitumgebungen werden nur im äußersten Notfall mit [H] eingebunden.
    * Gleitumgebungen sollten nicht in Positionen gezwungen werden. Die Positionierung von Gleitumgebungen sollte man Latex überlassen, das ist eine der Sachen, die es wirklich gut kann und für die es geschaffen ist. Man sollte also bei Fließumgebungen wie Bildern und Tabellen immer `[htbp]` statt `[h]` oder `[H]` nutzen. `[H]` sollte sowieso nur in absoluten Ausnahmefällen genutzt werden.
    * Hier noch mal die Bedeutung der Kürzel:
        *  h...here
        *  t...top
        *  b...bottom
        *  p...page

### Bilder

```latex
\begin{figre}[htbp]
% Starte Bildgleitumgebung
    \centering                                                          % Gleitumgebung zentriert ausrichten
    \includegraphics[width=0.5*\linewidth]{Pfad/zum/Bild.jpg}           % Bild aus Datei einfügen
    \caption{Titel des Bilds}                                           % Titel des Bilds
   	{\footnotesize Bild: \glqq Ursprünglicher Bildtitel\grqq{} von Urheber (z.B. Jürgen Knopf) lizensiert unter Lizenz (z.B. CC-BY 2.0)}   % Quellenangabe
    \lable{pic:LinkZumBild}                                             % Link zum Bild \ref{pic:LinkZumBild}
\end{figure}                                                            % Ende Tabellengleitumgebung
```

* Wenn du dich für ein Bild entscheidest, musst du es auch erklären. Die einfache Nennung der abgebildeten Objekte reicht nicht aus.
* Verwende einfache Bilder und Skizzen, die die wichtigen Aspekte klar zur Geltung bringen.


### Tabellen

```latex
\begin{table}[htbp]                         % Starte Tabellengleitumgebung
	\centering                          % Gleitumgebung zentriert ausrichten
	\caption{Titel der Tabelle}         % Titel der Tabelle
	\label{tab:LinkZurTabelle}          % Link zur Tabelle \ref{tab:LinkZurTabelle}
	\begin{tabular}{|l|l|}              % Starte Tabelle: Zwei Spalten mit Vertikalen Strichen (Links, Mitte, Rechts); beide linksbündig
		\hline                                   % Horizontale Linie
		\textbf{Kopf 1}   & \textbf{Kopf 2} \\   % Kopfzeile mit fetter Schrift
        \hline                                           % Horizontale Linie
		Inhalt 1          & Inhalt 2        \\   % Erste Zeile        
		Inhalt 3          & Inhalt 4        \\   % Zweite Zeile
	\end{tabular}                                    % Ende Tabelle
	{\footnotesize Quelle: \glqq Ursprünglicher Titel\grqq{} von Quelle}   % Quellenangabe
\end{table}                                 % Ende Tabellengleitumgebung
```

* Superscript in Tabellen schneidet eine Tabellenlinie 
    * füge am Ende der ersten Zeile folgenden Befehl ein: `\rule{0pt}{2.6ex}`



### Quelltext / Code (Listing)

#### Quelltext einbetten

Möchte man in Latex Quelltext einbetten, kann man die Listings Umgebung verwenden. Dazu muss das folgende Paket in der Präambel eingebunden werden.

```latex
\documentclass[12pt,a4paper,parskip]{scrartcl}
\usepackage[utf8]{inputenc}

\usepackage{listings}			% Paket für das Einbinden von Code

\begin{document}

\begin{lstlisting}[language=c, caption=C Beispiel]
#include <stdio.h>

int main()
{
	printf("hello world!");
	
	return 0;
}
\end{lstlisting}
```

#### Quelltext Highlighting

Möchte man den Quelltext auch mit Farbe optisch hervorheben, muss man einen eigenen Listing Style in der Präambel definieren und als Standard auswählen. Außerdem benötigt man zusätzlich das Paket `xcolor`.

```latex
\documentclass[12pt,a4paper,parskip]{scrartcl}
\usepackage[utf8]{inputenc}

\usepackage{listings}				% Paket für das Einbinden von Code
\usepackage{xcolor}				% Farbpaket

\definecolor{codegreen}{rgb}{0,0.6,0}		% Farbe "codegreen" wird definiert
\definecolor{codegray}{rgb}{0.5,0.5,0.5}	% Farbe "codegrey" wird definiert
\definecolor{codepurple}{rgb}{0.58,0,0.82}	% Farbe "codepurple" wird definiert
\definecolor{backcolour}{rgb}{0.95,0.95,0.92}	% Farbe "backcolour" wird definiert

\lstdefinestyle{mystyle}{			% Definition eines eigenen Listing Styles
	backgroundcolor=\color{backcolour},   	% Hintergrundfarbe
	commentstyle=\color{codegreen},		% Kommentare
	keywordstyle=\color{magenta},		% Schlüsselwörter
	numberstyle=\tiny\color{codegray},	% Zeilennummer
	stringstyle=\color{codepurple},		% Zeichenketten
	basicstyle=\ttfamily\footnotesize,	% Normale Schrift
	breakatwhitespace=true,         	% Umbrechen an Leerzeichen?
	breaklines=true,                 	% Umbrechen des Textes?
	captionpos=b,                    	% Position der Beschriftung (b=bottom, t=top)
	keepspaces=true,                 	% Leerzeichen behalten?
	numbers=left,                    	% Seite der Zeilennummern (l=left, r=right)
	numbersep=5pt,                  	% Abstand der Zeilennummern vom Code
	showspaces=false,                	% Leerzeichen anzeigen?
	showstringspaces=false,			% Leerzeichen in Zeichenketten anzeigen?
	showtabs=false,                  	% Tabs anzeigen?
	tabsize=2				% Tab Länge in Leerzeichen
}

\lstset{style=mystyle}				% Listing Style "mystyle" auswählen

\begin{document}


\begin{lstlisting}[language=c, caption=C Beispiel]
#include <stdio.h>

int main()
{
	printf("hello world!");
	
	return 0;
}
\end{lstlisting}


\end{document}
```


#### Caption soll "Quelltext" statt "Listing" anzeigen

Um die Bezeichnung der Caption anzupassen, muss man in der Präambel lediglich `\lstlistingname` mit "Quelltext" überschreiben. Das macht man am besten gleich nach dem Einbinden des Listing Pakets.

```latex
\usepackage{listings}			% Paket für das Einbinden von Code
\renewcommand{\lstlistingname}{Quelltext}    % Caption von "Listening" auf "Code" ändern
```


## Formeln

* der `\cdot` Operator kann helfen Formeln etwas schöner darzustellen: 
    * Beispiel:
```latex
$\hat U  = U_{0} \cdot  t_{ein} \cdot \sqrt{\dfrac{1}{LC}}$
```
$$\hat U  = U_{0} \cdot  t_{ein} \cdot \sqrt{\dfrac{1}{LC}}$$



## Schusterjungen und Hurenkinder

* Schusterjungen wissen nicht, wo sie hingehen. -> Absätze die am Ende einer Seite mit nur einer Zeile anfangen.
* Hurenkinder wissen nicht, wo sie herkommen -> Absätze die am Anfang einer Seite mit einer Zeile enden.
* Beides kann man in Latex mit folgender Zeile im Header unterdrücken

```latex
\usepackage[defaultlines=4,all]{nowidow} % Schusterjungen und Hurenkinder werden ausgeschlossen
```


## Glossaries

Aufrufen eines Glossareintrags
```latex
\gls{eintrag}
```

Aufrufen eines Glossareintrags im Plural
```latex
\glspl{eintrag}
```

Aufrufen eines Glossareintrags mit individuellem Text
```latex
\glsdisp{eintrag}{individueller Text}
```

Aufrufen eines Glossareintrags wie beim ersten Aufruf (voll ausgeschrieben)
```latex
\glsfirst{eintrag}
```


## Export

* Latex Dokumente können mit dem Programm pandoc in andere Formate übersetzt werden. Unterstützt werden Formate wie `tex`, `docx`, `odt`, `pptx`, `html`, `md`, `textil`, `epub` und weitere. Da `pandoc` nicht alle Latex Pakete unterstüzt, kann es sinnvoll sein, das Latex Dokument vorher mit einem Latex Tool in ein HTML oder E-Book Format zu konvertieren. Das Kommandozeilentool `tex4ebook` leistet dabei beispielsweise gute Dienste.

### Export Beispiele

Das Hauptdokument heißt immer `main.tex`

#### E-Book

```bash
tex4ebook main.tex
```

#### HTML

```bash
tex4ebook main.tex && pandoc *.html -o main.html
```

#### ODT

```bash
tex4ebook main.tex && pandoc main.ebook -o main.odt
```
oder 

```bash
tex4ebook main.tex && pandoc *.html -o main.odt
```
oder
```bash
pandoc main.tex --biblatex --citeproc --bibliography=bib/Literatur.bib  -o main.odt
```


#### DOCX

```bash
tex4ebook main.tex && pandoc main.ebook -o main.docx
```
oder 
```bash
tex4ebook main.tex && pandoc *.html -o main.docx
```
oder 
```bash
pandoc main.tex --biblatex --citeproc --bibliography=bib/Literatur.bib  -o main.docx
```


## Latex Dokumente direkt auf der Konsole kompilieren

```bash
pdflatex main.tex && biber main.bcf && makeglossaries main.glo && pdflatex main.tex
```