# Ergebnisse Absprache mit Oliver am 22. November 2020

* REST Schnittstellen
* Stammdaten Endpoints (Basisdaten):
  * Alle Legislaturperioden
  * Alle Sitzungen
  * Alle Fraktionen
  * Alle Abgeordnete
* Übertragung Graph:
  * Liste aller Knoten (Abgeordnete / Fraktionen, jeweils mit id)
  * Liste aller Kanten (from, to, sentiment). Kanten sollten ggf. aggregiert werden (z.B. 3 Nachrichten von Merkel zu Spahn mit Sentiments 0.8, 0.9, 0.7 => 1 Nachricht von Merkel zu Spahn mit Sentiment 0.8)
* Kennzahlen (Average, Standardweichung, etc): Darstellung mithilfe von [Boxplots](https://en.wikipedia.org/wiki/Box_plot), daher:
  * Minimum
  * Unteres Quartil
  * Median
  * Oberes Quartil
  * Maximum

Vorgehen:
* Stammdaten Endpoints zuerst
* TBD
