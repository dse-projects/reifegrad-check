# Pipeline-Reifegrad-Check mit Markt-Triggern

**Ein CRM zeigt, was der Vertrieb eingetragen hat. Dieses Tool prüft die Einstufung zusätzlich von außen.**

**[→ Direkt im Browser ausprobieren](https://DEIN-GITHUB-NAME.github.io/reifegrad-check/)**

> **Vorab:** Dies ist ein bewusst kleines, schnell erstelltes und harmloses Beispiel, mit Claude gebaut, mit anonymisierten Anlagendaten und erfundenen CRM-Angaben. Das Tool selbst ist Nebensache. Es veranschaulicht einen Ansatz.

## Worum es eigentlich geht

Vertriebsprozesse lassen sich durch intelligente Datenanreicherung und -steuerung **standardisieren, beschleunigen und effizienter machen**:

- **Standardisieren:** Gemeinsame, klare Kriterien legen fest, wann ein Deal welche Phase verdient – unabhängig davon, wer ihn betreut.
- **Beschleunigen:** Externe Daten zeigen, wo der Markt Zeitdruck erzeugt. Das Team spricht Kunden an, bevor diese selbst aktiv werden.
- **Effizienter steuern:** Prioritäten und Forecasts beruhen nicht nur auf Einschätzungen, sondern auf überprüfbaren Daten. Zeit fließt in die Deals, bei denen Reife und Marktdruck zusammenkommen.

Das Förderende von Windenergieanlagen ist dafür nur ein Beispiel. Dasselbe Prinzip funktioniert mit anderen Auslösern, etwa Vertragslaufzeiten, Strompreisentwicklung oder regulatorischen Fristen.

## Das Beispiel

Ob ein Deal wirklich so weit ist, wie die Phase im CRM behauptet, lässt sich nicht nur an den Angaben des Vertriebs prüfen. Im Energiemarkt gibt es öffentlich bekannte Auslöser, die den Zeitplan eines Kunden bestimmen. Der wichtigste bei Windenergieanlagen: das Ende der EEG-Förderung nach 20 Jahren. Danach müssen Betreiber ihren Strom selbst vermarkten und über Weiterbetrieb, Repowering oder Stilllegung entscheiden.

Das Tool verbindet beides:

- **Reife** aus wenigen klaren CRM-Kriterien (Bedarf, Entscheider, Zeitplan, Daten, Budget, nächster Schritt)
- **Dringlichkeit von außen** aus dem Förderende der Anlagen eines Betreibers, berechnet aus öffentlichen Registerdaten

Daraus ergibt sich für jeden Deal eine von vier Empfehlungen:

| | geringe Reife | hohe Reife |
| --- | --- | --- |
| **hohe Dringlichkeit** | **priorisieren:** Der Markt wartet nicht | **abschließen:** Reife und Zeitdruck passen |
| **geringe Dringlichkeit** | **beobachten:** Wiedervorlage 24 Monate vor dem nächsten Förderende | **Forecast prüfen:** Der Deal wirkt weit, aber kein Auslöser ist erkennbar |

Zusätzlich prüft das Tool, ob die CRM-Phase durch die Kriterien gedeckt ist, ob der nächste Schritt überfällig ist und wann der letzte Kontakt war.

## Marktbild

Grundlage ist ein Auszug aus dem Marktstammdatenregister: Windenergie an Land in Nordrhein-Westfalen, Inbetriebnahme 2003 bis 2008, Betreiber nur Organisationen. Davon:

- Bei 656 MW ist die Förderung bereits ausgelaufen. 96 % davon sind weiter in Betrieb. Diese Betreiber vermarkten ihren Strom also selbst.
- Weitere 365 MW erreichen das Förderende bis 2028.

## Daten und Datenschutz

- **Anlagendaten echt, Betreiber pseudonymisiert:** Die zehn Beispiel-Portfolios stammen von realen Betreibern im Register. Namen, Registernummern, Standorte und genaue Daten wurden entfernt; Leistung ist auf 0,5 MW gerundet, Inbetriebnahme auf das Jahr vergröbert.
- **Keine Privatpersonen:** Anlagen von natürlichen Personen wurden vor der Auswertung ausgeschlossen.
- **CRM-Angaben erfunden:** Phasen, Kriterien und Termine sind Beispiele und sagen nichts über reale Unternehmen aus.
- **Läuft nur im Browser:** Es werden keine Daten an einen Server oder eine KI gesendet. Änderungen werden lokal im Browser gespeichert.
- **Prompt ohne personenbezogene Daten:** Die Gesprächsvorbereitung erzeugt einen Text zum Einfügen in einen KI-Assistenten, der nur Portfolio, Trigger und Kriterien enthält.

## Vereinfachungen

- Förderende = 31.12. des Jahres der Inbetriebnahme plus 20 Jahre. Sonderfälle (z. B. Anlagenteile mit anderem Inbetriebnahmedatum) sind nicht berücksichtigt.
- Die Gewichtung der Dringlichkeit ist ein einfacher, nachvollziehbarer Ansatz und keine validierte Prognose.

## Wie es im Betrieb aussehen könnte

In einer echten Umgebung würde ein Workflow (z. B. mit n8n) regelmäßig die Deals aus dem CRM abrufen, die Anlagen des Betreibers über den Webdienst des Marktstammdatenregisters abgleichen, die Dringlichkeit berechnen und bei einem Widerspruch zwischen Phase und Markt-Trigger eine Aufgabe im CRM anlegen. Dieses Projekt zeigt die Logik dahinter, nicht den produktiven Workflow.

## Quelle

Marktstammdatenregister der Bundesnetzagentur, Datenlizenz Deutschland – Namensnennung – Version 2.0. Auszug vom 28.11.2026.

## Hinweis

Unabhängiges Beispielprojekt von Dagmar Seifert-Enderling, gebaut mit Unterstützung von Claude (Anthropic). Keine Verbindung zu einem bestehenden Unternehmen oder Produkt.
