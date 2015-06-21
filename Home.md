# Nationalparks - entdecken und erleben

### Problemstellung:
Vor dem Besuch eines Nationalparks möchte sich der Besucher genaustens über diesen informieren.
Er möchte wissen, welche Aktivitäten vor Ort angeboten werden und welche Unterkünfte es dort gibt.
Außerdem möchte er  Neuigkeiten über die aktuellen Begebenheiten des Parks bekommen, wie mögliche Gefahren oder andere Events.
Des weiteren möchte der Besucher die Möglichkeit haben die gegebenen Aktivitäten in Gruppen auszuüben und mit dem Ranger in Kontakt zu treten.
### Ziel
Die Anwendung soll dem Nutzer die Möglichkeit geben Gruppen für gemeinsame Aktivitäten in Nationalparks zu finden.
Fortgeschrittenen Personen soll außerdem die Möglichkeit geboten werden selbst Gruppen zu erstellen.
Außerdem kann der Nutzer aktuelle Events und Gefahren abrufen sowie selbst erstellen.

### Aufbau der Anwendung 

***Allgemeine Infos (Dienstanbieter)***
* Anfahrt

* Karte
	- Route
	- Rastplätze
	- Gefahren
	- Treffpunkte/Sammelstellen

* Aktivitäten
	- Klettern
	- Wandern
	- Wasseraktivitäten
	- Mountainbiking
	- Jagen
	- Angeln
	- Reiten

* Natur
	- Tiere
	- Landschaft
	- Klima

* Übernachtungsmöglichkeiten
	- Camping
	- Hütten
	- Hotels in der Umgebung


***Interaktionen (Dienstnutzer)***

* Gruppen für gemeinsame Aktivitäten suchen
* Dienstleistungen buchen/anbieten (klettern, wandern, Kanufahren)
* Kontakt zu Ranger
* Neuigkeiten: Gefahren, Wetter, Events
* Reisetagebuch mit Bewertungen

## Szenarien

Eva (35) verbringt ihren Urlaub gerne in der Natur. Am liebsten wandert sie mit einer Freundin entlang der vorgegebenen Routen durch den Wald. Jedoch gab es schon die ein oder andere Situation in der sie sich nicht sicher waren, ob sie sich auf dem richtigen Weg befinden. Einmal lag dort ein umgestürzter Baum auf dem Weg. So waren sie gezwungen eine andere unbekannte Strecke zu wählen und leider konnten Sie auch niemand weiteren warnen, da sie nicht wussten an wen sie sich in diesen Fall wenden sollten. 

Peter (28) klettert seit seiner Kindheit leidenschaftlich gerne und beherrscht alle Kletter- und Sicherungstechniken.
Seine freien Tage verbringt er gerne in Nationalparks und möchte dort gerne sein Wissen an andere Leute weitergeben.
Er wünscht sich eine Möglichkeit mit diesen Personen in Kontakt zu treten und ihnen sein Angebot vorzuschlagen.

Max(20) und Moritz(21) machen Urlaub in der Nähe eines Nationalparks.
Sie haben gehört, dass es dort sehr viele Kletter-Möglichkeiten gibt, die sie gerne ausprobieren möchten.
Jedoch sind sie unerfahren in diesem Gebiet und trauen sich nicht alleine Klettern zu gehen. 
Die beiden erkundigen sich nun ob es möglich ist in einer Gruppe, mit einem erfahrenen Kletterer klettern zu gehen.

Die Familie Meier befindet sich in einem Nationalpark, als ihr jüngster Sohn plötzlich umknickt und nicht weiter laufen kann.
Als Herr Meier auf der Website des Parks nach einer Möglichkeit sucht ärztliche Hilfe oder zumindest einen Ranger zu kontaktieren wird er jedoch nicht fündig.

## Use cases

### Use case: einer Gruppe beitreten

**Actor:** User 

**Precondition:** muss im System angemeldet sein, mindestens eine Gruppe mit einem freien Platz muss vorhanden sein

**Main flow:**
1.	User trägt sich in Gruppe ein
2.	User erhält Bestätigung das Eintritt erfolgreich

**Post condition:** die Eintragung war erfolgreich

**Exceptional flow:**
1.	A: User benötigt zu viel Zeit für die Anmeldung, maximale Gruppengröße ist dann schon erreicht. User erhält Benachrichtigung das Vorgang nicht erfolgreich war

**Post condition:** Eintragung war nicht erfolgreich

**End:** einer Gruppe beitreten


### Use case: Gruppe filtern

**Actor:** User

**Precondition:** User muss angemeldet sein AND mind. eine Gruppe muss vorhanden sein, in der freie Plätze verfügbar sind

**Main flow:**
1.	User wählt eine Aktivität aus
2.	User kann diese filtern nach: Schwierigkeitsgrad, Datum, Dauer, verfügbare Plätze

**Postcondition:** Gruppe wurde gefiltert

**Exceptional flow:**
1.a: User verwendet keine weiteren Filter

**Postcondition:** alle Gruppen zu der Aktivität werden angezeigt 

**End:** Gruppe filtern


### Use case: Ranger kontaktieren

**Actor:** User, Ranger

**Precondition:** User muss angemeldet sein AND Ranger erreichbar

**Main flow:**
1.	User füllt Formular aus (Pflichtfelder: Standort, Betreff (z.B. Notfall, Events))

**Postcondition:** Ranger wird kontaktiert, Formular ist versendet 

**Exceptional flow:**
1.	a: User füllt nicht alle Pflichtfelder aus
1.      b: Internetverbindung bricht ab

**Postcondition:** Formular kann nicht abgeschickt werden

**End:** Ranger kontaktieren


### Use case: Profi legt Gruppe an

**Actor:** User (Profi)

**Precondition:** User muss als Profi angemeldet sein

**Main flow:**
1.	Profi erstellt Gruppe mit allen Pflichtangaben (Route, Uhrzeit, Treffpunkt, maximale Gruppengröße, Dauer)
2.	Admin überprüft Daten 
3.	Admin gibt Gruppe frei

**Postcondition:** Gruppe wurde erfolgreich erstellt

**Exceptional flow:**
1.	a: Profi füllt nicht alle Pflichtangaben aus
2.	a:  Admin stellt fehlerhafte Eingabe fest (Semantik)
3.	b: Admin stellt Termin- oder Routenkollision fest

**Postcondition:** Gruppe wurde nicht freigegeben

**End:** Profi legt Gruppe an
