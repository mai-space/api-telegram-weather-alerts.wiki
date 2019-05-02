# SCHEMA.ORG: EVOLUTION OF STRUCTURED DATA ON THE WEB
_[Link zum Artikel](https://queue.acm.org/detail.cfm?id=2857276)_
***
## STANDARDS
* MCF (Meta Content Framework) führte Ideen von „Wissens“ Präsentationen ein -> beschriftete Graphen.
* Zwischen 1997 und 2004 wurden verschiedene Standards für die Syntax und Datenmodelle entwickelt (RDF, RDFS, and OWL)
## SCHEMA.ORG
* Wurde 2011 von Yahoo, Google, Bing und später Yandex erstellt.
  * -> Ziel: Schema zu erstellen welches möglichst Breit gefächert ist.
  * 297 Klassen und 178 Beziehungen in Hierarchischer Anordnung
* Schema.org Markup wird heutzutage unteranderem für Emails verwendet. 
  * Abrufen der strukturierten Daten ist möglich -> zb.: Notifikation am Handy 
##DESIGN DESICIONS
* Hauptgrund für das Design ist die Erleichterung der Veröffentlichung von Daten.
* Syntax
  * Mehrere Syntaxen werden angeboten
       * Microdata wurde entwickelt um mit der Komplexität von RDFa klarzukommen. 
       * JSON-LD ->  Verwendung : Javascript Seiten und Emails
* Polymorphism
  * Viele Systeme haben eine einzige Dömane und Beziehung für die Beziehungen.
       * Probleme mit der Klassen Hierarchy
       *Lösung -> Mehrere Dömanen wurden implementiert um geteilte „supertype’s“ zu vermeiden
* Incremental Complexity 
   * Muss die Balance zwischen dem hinzufügen von Schemata welche sich überlappen und die Koordination des Ganzen
## NUTZEN VON SCHEMA.ORG
* Da sich die größten Suchmaschinen der Welt hinter diesem einheitlichen Standard stehen, können Webmaster sichergehen, dass das Markup mit itemprop und itemtype auch von diesen Suchmaschinen korrekt ausgelesen werden kann. Das verwendete Markup bietet Webseitenbetreibern die Chance, dass Inhalte von Suchmaschinen besser indexiert 