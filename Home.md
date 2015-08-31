# Nationalparkentdecker

Die Webanwendung „Nationalparkentdecker“ bietet seinen Nutzern die Möglichkeit Gruppen zu finden und anzuschließen, die gemeinsame Aktivitäten in einem Nationalpark ausführen möchten.  
Im Mittelpunkt der Anwendung steht ein Filter, der das Auffinden von Gruppen nach den Kriterien Nationalparks in Deutschland, Aktivitäten (z.B. wandern, klettern) und dem Datum, ermöglicht. Zusätzlich gibt es einen weiteren Filter, der ein detaillierteres Suchen ermöglicht. Hierbei können die Suchergebnisse durch Schwierigkeitsgrad, Profi/Ranger geführte Touren und Dauer weiter verfeinert werden. 
Der Nutzer kann dann zwischen den vorgeschlagenen Gruppen, eine auswählen, der er beitreten möchte. 
Zusätzlich haben Rangers, Profis und die Parkverwaltungen die Möglichkeit sich einzuloggen und neue Gruppen hinzuzufügen. Somit erhalten sowohl Anfänger einer herausfordernden sportlichen Aktivität, als auch landschaftlich interessierte Besucher eine entsprechende Betreuung und Unterstützung. 


#### Problemstellung:

Die Besucher eines Nationalparks möchten sich über die vielen Aktivitäten die dieser anbietet informieren und diese Nutzen.
Außerdem möchten sie diese Aktivitäten in Gruppen ausführen.
Doch woher soll man wissen wer welche Aktivität stattfindet?

#### Ziel:

Die Anwendung soll dem Nutzer zunächst die Möglichkeit bieten sich über alle Aktivitäten die es in Nationalparks gibt zu informieren.
Anschließend gibt es eine Übersicht über alle Gruppen die die ausgewählte Aktivität ausüben.
Hierbei werden folgende Kriterien angezeigt: Aktivität, Datum, Dauer, Schwierigkeitsgrad, maximale Mitgliederanzahl, aktuelle Mitgliederanzahl, Nationalpark, Profi in Gruppe.
Nach diesen Kriterien kann der Nutzer auch die Aktivitäten filtern.
Gruppen werden hierbei nicht nur vom Admin angelegt, sondern auch von Profis.
Profis sind spezielle Nutzer, welche vom Admin verifiziert wurden, nachdem sie ihre speziellen Kenntnisse nachgewiesen haben.
Gruppen werden gekennzeichnet wenn sie einen Profi enthalten.

#### Aufbau der Anwendung

**Allgemeine Infos (Dienstanbieter)**

* Aktivitäten
 * Klettern
 * Wandern
 * Angeln
 * Jagen
 * Mountainbiking
 * Kanufahren
 * Reiten

**Interaktion (Dienstnutzer)**
* Aktivitäten auswählen
* Filtern nach Datum, Dauer, Schwierigkeitsgrad, maximale Mitgliederanzahl, Nationalpark, Profi in Gruppe
 sich in Gruppen eintragen
* Gruppe anlegen ( nur Profis)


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
    
 <tr> <td>/aktivitaet </td>   <td>get </td> <td>Allgemeine Informationen ueber alle Aktivitaeten abrufen </td> <td>Text/plain </td> <td>Application/json </td>     </tr>
    
<tr> <td>/aktivitaet/:id </td>   <td>get </td> <td>Bestimmte Aktivitaet und allgemeine Informationen abrufen </td> <td>Text/plain </td> <td>Application/json </td> </tr>

<tr> <td>/gruppen </td>   <td>get </td> <td>Zeigt alle Gruppen der ausgewählten Aktivität an </td> <td>Text/plain </td> <td>Application/json </td>     </tr>

<tr> <td>/gruppen/:id </td>   <td>get </td> <td>Bestimme Gruppe aufrufen</td> <td>Text/plain </td> <td>Application/json </td>     </tr>
    
<tr> <td>/gruppen </td>   <td>post </td> <td>Neue Gruppe anlegen </td> <td>Application/json </td> <td>Application/json </td>    </tr>
    
<tr> <td>/gruppen/:id </td>   <td>delete </td> <td>Gruppe löschen </td> <td>Application/json </td> <td>Application/json </td>     </tr>
    
    <tr> <td>/gruppen/:id/maxgroesse </td>   <td>get </td> <td>Maximale Gruppengroesse anzeigen </td> <td>text/plain </td> <td>Application/json </td>    </tr>
    
    <tr> <td>/gruppen/:id/maxgroesse </td>   <td>post </td> <td>Maximale Grupengroesse festlegen </td> <td>Application/json </td> <td>Application/json </td>     </tr>
    
    <tr> <td>/gruppen/:id/aktivitaet </td>   <td>get </td> <td>Abrufen zu welcher Aktivitaet Gruppe gehört </td> <td>text/plain </td> <td>Application/json </td>     </tr>
    
    <tr> <td>/gruppen/:id/aktivitaet </td>   <td>post </td> <td>Festlegen zu welcher Aktivitaet Gruppe gehört </td> <td>Application/json </td> <td>Application/json </td>     </tr>
    
    <tr> <td>/gruppen/:id/datum </td>   <td>get </td> <td>Datum abrufen </td> <td>text/plain</td> <td>Application/json </td>    </tr>
    
    <tr> <td>/gruppen/:id/datum </td>   <td>post</td> <td>Datum hinzufügen </td> <td>Application/json </td> <td>Application/json </td>    </tr>
    
    <tr> <td>/gruppen/:id/dauer </td>   <td>get </td> <td>Dauer abrufen </td> <td>text/plain </td> <td>Application/json </td>    </tr>
    
    <tr> <td>/gruppen/:id/dauer </td>   <td>post </td> <td>Gruppe löschen </td> <td>Application/json </td> <td>Application/json </td>    </tr>
    
    <tr> <td>/gruppen/:id/schwierigkeitsgrad </td>   <td>get </td> <td>Schwierigkeitsgrad abrufen </td> <td> text/plain </td> <td>Application/json </td>    </tr>
    
    <tr> <td>/gruppen/:id/schwierigkeitsgrad </td>   <td>post </td> <td>Schwierigkeitsgrad hinzufügen </td> <td>Application/json </td> <td>Application/json </td>    </tr>
    <tr> <td>/gruppen/:id/manzahl </td>   <td>get </td> <td>Mitgliederanzahl abrufen </td> <td>text/plain </td> <td>Application/json </td>     </tr>
    <tr> <td>/gruppen/:id/nationalpark </td>   <td>get </td> <td>Nationalpark abrufen </td> <td>text/plain </td> <td>Application/json </td>     </tr>
    <tr> <td>/gruppen/:id/nationalpark </td>   <td>post </td> <td>Nationalpark hinzufügen </td> <td>Application/json </td> <td>Application/json </td>     </tr>
    <tr> <td>/gruppen/:id/mitglied </td>   <td>post </td> <td>Gruppe betreten</td> <td>Application/json </td> <td>Application/json </td>     </tr>
    <tr> <td>/gruppen/:id/mitglied </td>   <td>delete </td> <td>Aus Gruppe austreten </td> <td>Application/json </td> <td>Application/json </td>    </tr>
    <tr> <td>/gruppen/:id </td>   <td>delete </td> <td>Gruppe löschen </td> <td>Application/json </td> <td>Application/json </td>     </tr>


    
    </table>
    
    
    

