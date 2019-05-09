## Iteration 1
![Bild 1](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v1.png)
Unsere erste Iteration hatte noch relativ wenig mit dem Tatsächlichen Architekturmodell zu tun, da wir auch zu diesem Zeitpunkt noch nicht das nötige Technische Verständnis hatten. Jedoch kristallisieren sich hier schon die ersten Gedanken zum Aufbau unseres System heraus. Zum Beispiel die Nutzung von Queues um die einzelnen Module miteinander zu verbinden.

***

## Iteration 2
![Bild 2](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v2.jpg)
Unsere zweite Iteration zeigt, die Entwicklung der tatsächlichen Module deutlich besser, hier erkennt man die Einbindung von Telegramm und die Entwicklung eines Testclients. Jedoch ist hier noch ein Chatmodul dargestellt, da wir zu dem Zeitpunkt noch davon ausgingen, dass dieser für die Kommunikation von verschieden Nutzern aus verschiedenen Messengern notwendig sei.

***

## Iteration 3
![Bild 3](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v2_alternative.jpg)
Iteration 3 versucht Übersichtlichkeit zu schaffen und die verschiedenen Formen der Kommunikation darzustellen...

***

## Iteration 4
![Bild 4](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v3.jpg)
Hier haben wir das erste Mal adäquate Icons und Pfeile verwendet und diese beschriftet. Zu dem Zeitpunkt des Erstellens wollten wir noch ein Logger einbauen und waren uns noch nicht sicher wie wir die Api-Einbindungen darstellen sollen...
Da wir uns für queuebasierte Kommunikation entschieden haben, und nicht für topicbasierte - kommunizieren hier die Module mit dem Zentralen Brokermodul welches die Eventverwaltung übernimmt. 

***

## Iteration 5
![Bild 5](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v4.jpg)
