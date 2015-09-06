# Nationalparkentdecker

Team 35

Mitglieder: Lukas Syla, Sabine Henke, Lisa Gebauer

Web-basierte Anwendungen 2: Verteilte Systeme SoSe 2015
Prof. Dr.Kristian Fischer
Betreuer: Raphaela Butz, Robert Gabriel, Benjamin Krumnow


## Aufgabenstellung und Grundidee
Die Aufgabe besteht darin ein verteiltes System zu entwickeln mit einem Dienstanbieter (REST-Webservice auf Basis von node.js) und einem Dienstnutzer (Webanwendung bestehend aus node.js-basierten Webserver und Browser). 
Die Webanwendung „Nationalparkentdecker“ bietet seinen Nutzern die Möglichkeit Gruppen zu finden und sich diesen anzuschließen, die gemeinsame Aktivitäten in einem Nationalpark Deutschlands ausführen möchten. Über verschiedene Filterkriterien können sie Gruppen finden, die z.B. einem bestimmten Schwierigkeitsgrad entsprechen oder von Ranger/Profis geleitet werden.


## Einleitung
Die erste Idee der Gruppe war es eine Anwendung für Freizeitparks zu entwickeln, welche Informationen und Bewertungen zu den Parks liefern, die von Besuchern verfasst wurden (siehe Exposé). In dem ersten Gespräch mit den Betreuern gelang die Gruppe über das Thema Freizeitpark jedoch hin zu dem Thema Nationalparks. 
Es ließen sich schnell viele Ideen sammeln, welche Funktionen eine solche Anwendung anbieten könnte. In einem ersten Konzeptentwurf entschied man sich dafür folgende Funktionen einzubringen:
* Gruppen für gemeinsame Aktivitäten finden
* Filtern nach Aktivitäten, Nationalpark, Datum, freien Plätzen, Schwierigkeitsgraden, Dauer
* Dienstleistungen buchen und anbieten (Kletter-, Angelkurse usw)
* Kontaktaufnahme zum Ranger im Park
* Buchung von Unterkünften
* Verfassen vor Reiseberichten
* Parkinformationen
* Wettberichte
* Warnungen vor Gefahren, Mitteilungen von besonderen Ereignissen im Park
* Separater Login für Profis und Ranger

Als jedoch erste Umsetzungen erfolgen sollten, merkte man schnell, das diese Vorstellungen zu umfangreich für den vorgegebenen Workload sein würden. Deshalb entschied die Gruppe, in Absprache mit den Betreuern, sich dazu auf den Punkt „Gruppensuche für gemeinsame Aktivitäten“ zu fokussieren. 


## Konzept

Die Webanwendung „Nationalparkentdecker“ bietet seinen Nutzern die Möglichkeit Gruppen zu finden und sich diesen anzuschließen, die gemeinsame Aktivitäten in einem Nationalpark Deutschlands ausführen möchten. Im Mittelpunkt der Anwendung steht ein Filter, der das Auffinden von Gruppen nach den Kriterien Nationalparks in Deutschland, Aktivitäten (z.B. wandern, klettern) und dem Datum, ermöglicht. Zusätzlich gibt es einen weiteren Filter, der ein detaillierteres Suchen ermöglicht. Hierbei können die Suchergebnisse durch Schwierigkeitsgrad, Profi/Ranger geführte Touren und Dauer weiter verfeinert werden. Der Nutzer kann dann zwischen den vorgeschlagenen Gruppen, eine auswählen, der er beitreten möchte. Zusätzlich haben Rangers und Profis die Möglichkeit sich einzuloggen und neue Gruppen hinzuzufügen. Somit erhalten sowohl Anfänger einer herausfordernden sportlichen Aktivität, als auch landschaftlich interessierte Besucher eine entsprechende Betreuung und Unterstützung. 
Die Anwendung bietet dem Nutzer ein Login. Dieser ist insbesondere wichtig für die Profis, da diese so bestätigen können, dass sie eine Gruppe erstellen dürfen.
Die Auswahl der Nationalparks beschränkt sich dabei auf die 16 Nationalparks in Deutschland und die dort auszuführenden Aktivitäten.

Für diese Idee wurden schließlich auch Szenarien und passende Use-Cases erstellt, die dabei helfen zu verdeutlichen was die Anwendung beinhalten muss.


## Szenarien
1. Max(20) und Moritz(21) machen Urlaub in der Nähe eines Nationalparks. Sie haben gehört, dass es dort sehr viele Kletter-Möglichkeiten gibt, die sie gerne ausprobieren möchten. Jedoch sind sie unerfahren in diesem Gebiet und trauen sich nicht alleine klettern zu gehen. Die beiden erkundigen sich nun ob es möglich ist in einer Gruppe, mit einem erfahrenen Kletterer klettern zu gehen.
2. Peter (32) klettert seit seiner Kindheit leidenschaftlich gerne und beherrscht alle Kletter- und Sicherungstechniken. Seine freien Tage verbringt er gerne zum Klettern im Nationalpark Sächsische Schweiz und möchte dort gerne sein Wissen an andere Leute weitergeben. Er wünscht sich eine Möglichkeit mit diesen Personen in Kontakt zu treten und ihnen sein Angebot vorzuschlagen.
3. Lara(42) geht gerne wandern und das am liebsten in einer Gruppe. Sie hat sich eine Woche Urlaub genommen, und möchte diese Zeit in der Natur, fernab von dem stressigen Stadtverkehr, verbringen. Also macht fährt sie in die Eifel. Leider hat keine ihrer Freundinnen Zeit sie zu begleiten und nun steht sie vor der Frage, wie sie ein paar Gleichgesinnte finden kann, die mit ihr wandern möchte. 


## Umsetzung

### Anwendungslogik & Datenhaltung
Die Anwendungslogik besteht darin, dass User requests an den Client Server gesendet werden und von dort an den Dienst-Server weitergeleitet werden, wo sie verarbeitet werden.
Anschließend erfolgt die response des Dienst-Servers die der Client-Server entgegen nimmt und zurück an den Browser sendet, welcher die Daten anzeigt.
Wie vorgegeben entschied man sich für die In-Memory-Datenbank Redis für die Datenhaltung.
Hier arbeitet man mit hashes, da diese eine Objekt ähnliche Struktur haben und sich so für die Anwendung am besten eignen.
-Beschreibung der Funktionalität, die aus Zeitmangel nicht umgesetzt werden konnte
### Layout
Das Design der Anwendung soll den User besonders durch das formatfüllende Hintergrundbild emotional ansprechen. Diese zeigt die Landschaft eines Nationalparks in Deutschland.
Für die Grundanordnung der Seite gab es verschieden Überlegungen. Erste Idee war es die Navigation, wie gewohnt, im oberen Bereich zu platzieren. Da dies jedoch die Hauptfunktion, das Suchen nach Gruppen, nicht verdeutlichen konnte, wurde stattdessen ein erklärender Slogan mittig und unterhalb eine Filterleiste gesetzt. Somit wird der Blick des Nutzers direkt auf das Hauptelement der Anwendung geleitet. 
Im rechten oberen Teil ist eine Navigation platziert, die die Möglichkeit zum Login, Parkinformationen, Kontakt und Hilfe bietet. Diese tritt jedoch mehr in den Hintergrund, da sie eher Zusatzinformationen erhält.
Unterhalb des Bildes werden die Filterergebnisse angezeigt, sowie die weiteren Filter, die eine präzisere Auswahl ermöglichen. 
Passend zum Thema wurde ein grüner Farbton gewählt, der in verschiedenen Elementen und Feldern aufgegriffen wird. So ist z.B. die Überschrift durch einen grünen Balken hinterlegt und die Suchergebnisse sind durch dünne grüne Linien voneinander getrennt.
Als Schriftart wurde Arial verwendet. Diese serifenlose Schrift eignet sich besonders für die Darstellung am Bildschirm. Nur für das Logo „Nationalparkentdecker“ wurde eine eher verspieltere Schrift gewählt, passend zu den Themen Natur und Entdeckungen.

### Präsentationslogik
Für die Umsetzung wird Bootstrap als Frontend Framework genutzt. Dieses ermöglicht es die Anwendung responsiv und ansehnlich zu gestalten.
Außerdem wurde ejs (embedded javascript) verwendet, welches das template rendert, sodass innerhalb des templates selbst javascript ausgeführt werden kann.

###Asynchrone-Interaktion
Asynchronität bedeutet, dass die Daten den Programmfluss nicht blockieren. Die Asynchronen Funktionen haben einen call back, welcher dafür sorgt, dass der Code erst nach Ablauf der Funktion ausgeführt wird. In der Anwendung wurden Asynchrone Funktionen zum Beispiel für die Datenbank Funktionen genutzt.


#### Szenarien & Use Cases

* Max(20) und Moritz(21) machen Urlaub in der Nähe eines Nationalparks. Sie haben gehört, dass es dort sehr viele Kletter-Möglichkeiten gibt, die sie gerne ausprobieren möchten. Jedoch sind sie unerfahren in diesem Gebiet und trauen sich nicht alleine Klettern zu gehen. Die beiden erkundigen sich nun ob es möglich ist in einer Gruppe, mit einem erfahrenen Kletterer klettern zu gehen. 

**Use case** Gruppe nach bestimmten Kriterien filtern

**Actor** User ( Max)

**Precondition** User muss angemeldet sein AND mindestens eine Gruppe muss vorhanden sein

**Main flow**

1. User entscheidet sich für Aktivität

2. User filtert Gruppen nach gewünschten Kriterien ( Nationalpark, Datum, Schwierigkeitsgrad), Profi in Gruppe vorhanden)

**Alternativ flow** User schaut sich alle Gruppen an und sucht selbst nach den gewünschten Kriterien.

**Postcondition** User bekommt mindestens eine Gruppe mit gewünschten Kriterien angezeigt.

**Exceptional flow** Es ist keine Gruppe vorhanden, die alle Kriterien erfüllt.

**Postconditon** User bekommt keine Gruppe mit den gewünschten Kriterien angezeigt.

**Exceptional flow** User gibt keine Kriterien ein nach denen gefiltert wird

**Postcondition** Alle Gruppen werden angezeigt

**End** Gruppe nach bestimmten Kriterien filtern



* Peter (32) klettert seit seiner Kindheit leidenschaftlich gerne und beherrscht alle Kletter- und Sicherungstechniken. Seine freien Tage verbringt er gerne in Nationalparks und möchte dort gerne sein Wissen an andere Leute weitergeben. Er wünscht sich eine Möglichkeit mit diesen Personen in Kontakt zu treten und ihnen sein Angebot vorzuschlagen.

**Use case** Profi legt Gruppe an

**Actor** User (Profi)

**Precondition** User muss als Profi angemeldet sein

**Main flow** 1. Profi erstellt Gruppe mit allen Pflichtangaben (Route, Uhrzeit, Treffpunkt, maximale Gruppengröße, Dauer) 2. Admin überprüft Daten 3. Admin gibt Gruppe frei

**Postcondition** Gruppe wurde erfolgreich erstellt

**Exceptional flow** 1. a: Profi füllt nicht alle Pflichtangaben aus 2. a: Admin stellt fehlerhafte Eingabe fest (Semantik) 3. b: Admin stellt Termin- oder Routenkollision fest
**Postcondition** Gruppe wurde nicht freigegeben
**End** Profi legt Gruppe an

* Lara(42) geht gerne wandern und das am liebsten in Gruppen.
Am 28.07.2015 besucht sie den Grand Canyon Nationalpark und möchte dort für 3 Stunden wandern.
Nun hat sie nun eine passende Gruppe gefunden der sie gerne betreten möchte.

**Use case** einer Gruppe beitreten

**Actor** User
 
**Precondition** User muss im System angemeldet sein, mindestens eine Gruppe mit einem freien Platz muss vorhanden sein

**Main flow** 1. User trägt sich in Gruppe ein 2. User erhält Bestätigung das Eintritt erfolgreich

**Post condition** die Eintragung war erfolgreich

**Exceptional flow**  Während User sich anmeldet wird die maximale Gruppengröße schon erreicht 

**Post condition** Eintragung war nicht erfolgreich

**End** einer Gruppe beitreten
<table>
<tr>
    <th> Ressource</th> <th> Methode</th> <th> Semantik</th><th>Content-Type(req)</th><th>Content-Type(res)</th>
    </tr>
 <tr> <td>/</td>   <td>get </td> <td>Läd die Index-Datei</td> <td>Text/plain </td> <td>text</td>     </tr>   
 
 <tr> <td>/css/:stylesheetname</td>   <td>get </td> <td>Läd alle Stylesheets</td> <td>Text/plain </td> <td>text</td>     </tr>
    
<tr> <td>/pics/:pic</td>   <td>get </td> <td>Läd alle Bilder</td> <td>Text/plain </td> <td>text</td> </tr>

<tr> <td>/js/:jsname</td>   <td>get </td> <td>Laden aller Javascript-Dateien </td> <td>Text/plain </td> <td>text</td>     </tr>

<tr> <td>/search</td>   <td>get </td> <td>Gruppensuche</td> <td>Application/json</td> <td>Application/json </td>     </tr>
    
<tr> <td>/filter </td>   <td>get </td> <td>Anzeigen der Filterseite </td> <td>text</td> <td>text</td>    </tr>
    
<tr> <td>/new</td>   <td>post </td> <td>Anlegen neuer Gruppe</td> <td>Application/json </td> <td>Application/json </td>     </tr>
    
    <tr> <td>/new</td>   <td>get </td> <td>Anzeigen der Gruppen anlegen </td> <td>text/plain </td> <td>text</td>    </tr>
    
    <tr> <td>/redirectData</td>   <td>get </td> <td>weiterleiten der Daten von Suche zur filterseite </td> <td>text</td> <td>Text </td>     </tr>
    </table>
### Arbeitsmatrix

<table>
<tr> 
<th> </th>
<th> Lukas</th>
<th> Sabine</th>
<th> Lisa  </th>
</tr>
<tr>
<td> Ideenentwicklung</td>    
<td>33,3 %</td>
<td>33,3 %</td>
<td>33,3 %</td>
</tr>
<tr>
<td>Konzeptausarbeitung</td>    
<td>33,3 %</td>
<td>33,3 %</td>
<td>33,3 %</td>
</tr>
<tr>
<td>Programmierung</td>    
<td>50%</td>
<td>25%</td>
<td>25%</td>
</tr>
<tr>
<td>Dokumentation</td>    
<td>20%</td>
<td>40%</td>
<td>40%</td>
</tr>
<tr>
<td>Präsentation</td>    
<td>33,3 %</td>
<td>33,3 %</td>
<td>33,3 %</td>
</tr>
</table>

### Fazit
Rückblickend betrachtet hat die Arbeit und Organisation in der Gruppe gut funktioniert. Zu Beginn des Projekts wurden sehr viele Ideen entwickelt. Jedoch wurde sehr schnell klar, dass eine Umsetzung aller Ideen zu umfangreich für das Projekt werden würde, so dass man sich letztlich nur auf eine Idee fokussierte. Aber auch die Umsetzung dieser Idee erwies sich nicht ganz ohne Hürden. Zuerst wurden Szenarien und Use Cases entwickelt, die sich als besonders hilfreich darstellten um die einzelnen Anwendungsschritte des Nutzers besser nachvollziehen zu können. Auch die Erstellung eines ersten Prototyps der Webanwendung half das Konzept vollständig auszuarbeiten. Damit erwiesen sich auch auf einmal die Ressourcen Aktivitäten und Nationalparks nicht mehr als sinnvoll, da das Hauptelement nun eine Filterleiste darstellte, die verschiedene Kriterien beinhaltete. Somit wurde auch das Konzept des Filterns abgeändert, da es nun einen gröberen und einen feineren Filter gab, was sich auch in der Programmierung als nicht leicht lösbar zeigte. Letztlich ließen sich aber die meisten Schwierigkeiten lösen und die Gruppe ist mit dem Projektverlauf und dem Ergebnis zufrieden.

## Anhang

### Exposé Freizeitpark
Die Anwendung soll angehenden Besuchern eines Freizeitparks, Informationen und Bewertungen über den Park liefern, die von anderen Besuchern verfasst wurden. 
Der Nutzer kann sich so vor seinem Freizeitparkbesuch genauere Informationen  einholen und erfahren ob der ausgewählte Park auch seinen Ansprüchen genügt. 
Viele Informationen erhält man zwar schon auf der Seite der Parkbetreiber, jedoch sind dies keine Besuchermeinungen, sondern positive Darstellungen um den Park besonders ansprechend klingen zu lassen.
Der Dienstanbieter sollte hierbei die allgemeinen Informationen zu den Freizeitparks zur Verfügung stellen wie den Öffnungszeiten, Preise, Anfahrt und Attraktionen.
Der Dienstnutzer wiederum sollte Kommentare und Bewertungen zu Kriterien wie Anreise, Shows, Attraktionen, Barrierefreiheit, Kinderfreundlichkeit/ Familienfreundlichkeit, Gastronomie, zugehörige Hotels/ Übernachtungsmöglichkeiten im näheren Umfeld, Wartezeiten
und Preis-Leistungsverhältnis verfassen.

### Exposé Nationalparkentdecker
Die Webanwendung „Nationalparkentdecker“ bietet seinen Nutzern die Möglichkeit Gruppen zu finden und sich anzuschließen, die gemeinsame Aktivitäten in einem Nationalpark Deutschlands ausführen möchten. Im Mittelpunkt der Anwendung steht ein Filter, der das Auffinden von Gruppen nach den Kriterien Nationalparks in Deutschland, Aktivitäten (z.B. wandern, klettern) und dem Datum, ermöglicht. Zusätzlich gibt es einen weiteren Filter, der ein detaillierteres Suchen ermöglicht. Hierbei können die Suchergebnisse durch Schwierigkeitsgrad, Profi/Ranger geführte Touren und Dauer weiter verfeinert werden. Der Nutzer kann dann zwischen den vorgeschlagenen Gruppen, eine auswählen, der er beitreten möchte. Zusätzlich haben Rangers, Profis und die Parkverwaltungen die Möglichkeit sich einzuloggen und neue Gruppen hinzuzufügen. Somit erhalten sowohl Anfänger einer herausfordernden sportlichen Aktivität, als auch landschaftlich interessierte Besucher eine entsprechende Betreuung und Unterstützung. 

    
    
    

