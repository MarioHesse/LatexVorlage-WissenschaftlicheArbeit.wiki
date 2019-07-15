# Latex: Probleme und Lösungen


## Dokumentenklasse

* Als Dokumentenklasse empfielt sich `scrartcl`. Dabei handelt es sich um eine Dokumentenklasse für Paper, welche speziell für das Deutsche optimiert ist.
* Einbindung im Dokumentenkopf: `\documentclass[12pt,a4paper,parskip=full+]{scrartcl}` 
    * 12pt - Schriftgröße
    * a4paper - Papiergröße
    * parskip=full+ - Ein kleiner Abstand nach jedem Absatz erhöht die schnelle Lesbarkeit.


## Absätze

*  Latex erkennt Absätze und teilt sie automatisch auf die Seiten auf. Dazu müssen Absätze besonders gekennzeichnet werden.
* `\par` - Ein Absatz wir immer mit `\par` oder einer Leerzeile abgeschlossen.
* `\\` - Ein Absatz wird nie(!) mit dem `\\` Operator abgeschlossen. Bei `\\` handelt es sich um einen nicht exakt definierter Operator, der in verschiedenen Umgebungen verschiedene Funktionen hat. Latex erkennt keinen Absatz!


## Zeichen


## Neue Seite

* Man benutzt `\clearpage` und `\newpage` ausschließlich, um große Kapitel oder Sonderseiten voneinander zu trennen. Mitten in einem Kapitel sollte man diese Befehle auf keinen Fall verwenden!




## Itemize

* Zeilenabstand einstellen: Mit den folgenden Zeilen im Header kann der Zeilenabstand von itemize Umgebungen auf einen vernünftigen Wert eingestellt werden.
```{.tex}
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

```{.tex}
\begin{figre}[htbp]
% Starte Bildgleitumgebung
    \centering                                                          % Gleitumgebung zentriert ausrichten
    \includegraphics[width=0.5*\linewidth](Pfad/zum/Bild.jpg}           % Bild aus Datei einfügen
    \caption{Titel des Bilds}                                           % Titel des Bildes
   	{\footnotesize Bild: \glqq Ursprünglicher Bildtitel\grqq{} von Urheber (z.B. Jürgen Knopf) lizensiert unter Lizenz (z.B. CC-BY 2.0)}   % Quellenangabe
    \lable{pic:LinkZumBild}                                             % Link zum Bild \ref{pic:LinkZumBild}
\end{figure}                                                            % Ende Tabellengleitumgebung
```

* Wenn du dich für ein Bild entscheidest, musst du es auch erklären. Die einfache Nennung der abgebildeten Objekte reicht nicht aus.
* Verwende einfache Bilder und Skizzen die die wichtigen Aspekte klar zur Geltung bringen.


### Tabellen

```{.tex}
\begin{table}[htbp]                                                    % Starte Tabellengleitumgebung
	\centering                                                         % Gleitumgebung zentriert ausrichten
	\caption{Titel der Tabelle}                                        % Titel der Tabelle
	\label{tab:LinkZurTabelle}                                         % Link zur Tabelle \ref{tab:LinkZurTabelle}
	\begin{tabular}{|l|l|}                                             % Starte Tabelle: Zwei Spalten mit Vertikalen Strichen (Links, Mitte, Rechts); beide linksbündig
		\hline                                                         % Horizontale Linie
		\textbf{Kopf 1}   & \textbf{Kopf 2} \\                         % Kopfzeile mit fetter Schrift
        \hline                                                         % Horizontale Linie
		Inhalt 1          & Inhalt 2        \\                         % Erste Zeile        
		Inhalt 3          & Inhalt 4        \\                         % Zweite Zeile
	\end{tabular}                                                      % Ende Tabelle
	{\footnotesize Quelle: \glqq Ursprünglicher Titel\grqq{} von Quelle}   % Quellenangabe
\end{table}                                                            % Ende Tabellengleitumgebung
```

* Superscript in Tabellen schneidet eine Tabellenlinie 
    * füge am Ende der ersten Zeile folgenden Befehl ein: `\rule{0pt}{2.6ex}`


## Formeln

* der `\cdot` Operator kann helfen Formeln etwas schöner darzustellen: 
    * Beispiel:
```{.tex}
$\hat U  = U_{0} \cdot  t_{ein} \cdot \sqrt{\dfrac{1}{LC}}$
```
$$\hat U  = U_{0} \cdot  t_{ein} \cdot \sqrt{\dfrac{1}{LC}}$$



## Schusterjungen und Hurenkinder
* Schusterjungen wissen nicht wo sie hin gehen. -> Absätze die am Ende einer Seite mit nur einer Zeile anfangen.
* Hurenkinder wissen nicht wo sie herkommen -> Absätze die am Anfang einer Seite mit einer Zeile enden.
* Beides kann man in Latex mit folgender Zeile im Header unterdrücken
```{.tex}
\usepackage[defaultlines=4,all]{nowidow}				% Schusterjungen und Hurenkinder werden ausgeschlossen
```


## Export

* Latex Dokumente können mit dem Programm pandoc in andere Formate übersetzt werden. Unterstützt werden Formate wie tex, docx, odt, xml, pptx, html, md, textil, epub und weitere.


