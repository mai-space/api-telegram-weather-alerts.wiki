## Iteration 1
![Bild 1](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v1.png)
Unsere erste Iteration hatte noch relativ wenig mit dem tatsächlichen Architekturmodell zu tun, da wir zu diesem Zeitpunkt noch nicht das nötige technische Verständnis hatten. Jedoch kristallisierten sich hier schon die ersten Gedanken zum Aufbau unseres System wie zum Beispiel die Nutzung von topic-basierter Kommunikation, um die einzelnen Module miteinander zu verbinden.

***

## Iteration 2
![Bild 2](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v2.jpg)
Unsere zweite Iteration zeigt die Entwicklung der tatsächlichen Module deutlich besser. Hier erkennt man die Einbindung der Telegram-API und die Entwicklung eines Test-Clients. Hier ist allerdings noch ein Chat-Modul dargestellt, da wir zu dem Zeitpunkt noch davon ausgingen, dass dieser für die Kommunikation von verschieden Nutzern aus verschiedenen Messengern notwendig sei.

***

## Iteration 3
![Bild 3](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v2_alternative.jpg)
Iteration 3 versucht Übersichtlichkeit zu schaffen und die verschiedenen Formen der Kommunikation darzustellen...

***

## Iteration 4
![Bild 4](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v3.jpg)
Hier haben wir das erste Mal adäquate Icons und Pfeile verwendet und diese beschriftet. Zu dem Zeitpunkt des Erstellens wollten wir noch ein Modul zum Loggen einbauen und waren uns noch nicht sicher wie wir die API-Einbindungen darstellen sollen...
Da wir uns für topic-basierte Kommunikation entschieden haben kommunizieren hier die Module direkt Miteinander, bzw. direkt mit dem zentralen Broker-Modul, welches die Kommunikation zwischen einzelnen Modulen übernimmt. 

***

## Iteration 5
![Bild 5](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v4.jpg)
Diese Iteration beinhaltet grundlegende Veränderungen in Form von PFEILBESCHRIFTUNGEN, sowie der Eliminierung des Logger-Moduls und Implementierung einer Darstellung für die verwendeten APIs. Nach einer wiederholten Kontrolle fällt jedoch auf, dass noch Inhalte fehlen oder an der falschen Stelle platziert sind.

## Iteration 6
![Bild 5](https://github.com/Inf166/WD_SS19_Frameworks/blob/master/Workshopmaterial/Architekturmodell/Architekturmodell_v6.jpg)
In der finalen Iteration wurden fehlende Pfeilinformationen ergänzt, sowie die Wetter-API als solche hinzugefügt und der "Datenspeicher" für Veranstaltungen wurde dem Telegram-Modul zugewiesen, da dieses für die Verwaltung solcher zuständig ist. Außerdem wurde das Traffic-Modul entfernt.