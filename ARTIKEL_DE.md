# verdi-ryanair: Digitale Kampagnenplattform für bessere Arbeitsbedingungen bei Ryanair

## Eine technische und inhaltliche Analyse

---

## Einleitung

Die Website verdi-ryanair ist mehr als nur eine digitale Visitenkarte – sie ist ein zentrales Werkzeug im Kampf für faire Arbeitsbedingungen in der europäischen Luftfahrt. Entwickelt von der Vereinten Dienstleistungsgewerkschaft (ver.di), Deutschlands größter Dienstleistungsgewerkschaft, dient diese Plattform als digitales Herzstück einer grenzüberschreitenden Organisierungskampagne, die sich für die Rechte von Ryanair-Flugbegleiterinnen und Flugbegleitern einsetzt.

Im Jahr 2018 von Gustav Pursche entwickelt, vereint das Projekt moderne Webtechnologien mit klar formulierten gewerkschaftlichen Forderungen. Die Website bildet einen digitalen Knotenpunkt, der Beschäftigte informiert, politische Unterstützung sichtbar macht und konkrete Handlungsmöglichkeiten aufzeigt. Doch wie bei vielen digitalen Projekten hat auch hier die Zeit ihre Spuren hinterlassen – technologische Entwicklungen und Sicherheitsanforderungen haben sich weiterentwickelt, während die Codebase weitgehend unverändert blieb.

Diese Analyse beleuchtet die technischen Grundlagen des Projekts, ordnet es in seinen kampagnenpolitischen Kontext ein und zeigt auf, welche Herausforderungen und Potenziale in der Weiterentwicklung liegen.

---

## Der gewerkschaftspolitische Hintergrund

### Die Ryanair-Kampagne

Ryanair, eine der größten und profitabelsten Fluggesellschaften Europas, stand jahrelang in der Kritik wegen prekärer Arbeitsbedingungen für das Kabinenpersonal. Befristete Verträge, unzureichende Sozialleistungen, Druck bei Krankheitsmeldungen und hohe Verkaufsziele prägten den Arbeitsalltag vieler Beschäftigter. Die Gewerkschaft ver.di erkannte die Notwendigkeit, eine digitale Plattform zu schaffen, die:

1. **Informiert:** Beschäftigte über ihre Rechte aufklärt
2. **Mobilisiert:** Konkrete Handlungsoptionen bietet (Gewerkschaftsbeitritt, Terminbuchung)
3. **Legitimiert:** Politische Unterstützung durch prominente "Paten" sichtbar macht
4. **Dokumentiert:** Arbeitsbedingungen durch Statistiken und Zitate belegt
5. **Vernetzt:** Internationale Solidarität durch Zusammenarbeit mit ITF und ETF aufzeigt

### Die Forderungen

Die Website präsentiert drei Kernbereiche von Forderungen:

**Wirtschaftliche Rahmenbedingungen:**
- Existenzsichernder Lohn und garantiertes Einkommen
- Jahresurlaub und Bezahlung nach Betriebszugehörigkeit
- Angemessene Krankenregelungen
- Faire Verteilung von Arbeitszeiten und Flügen

**Nationales Recht:**
- Beschäftigung nach dem Recht des Landes, in dem das Kabinenpersonal stationiert ist
- Gleiche Behandlung aller Kabinenbesatzungsmitglieder

**Mitbestimmung:**
- Transparente und nachvollziehbare Ziele
- Ende des Mobbings
- Demokratisches Mitspracherecht bei Arbeitsbedingungen
- Faire Arbeitskultur

Diese Forderungen werden durch eindrucksvolle Statistiken untermauert: 65% der Kabinenbesatzung fühlen sich unter Druck gesetzt, Verkaufsziele zu erreichen, während 40% sich gestresst fühlen, wenn sie sich krankmelden müssen.

---

## Technische Architektur

### Das technologische Fundament

Die verdi-ryanair-Website basiert auf einem modernen, für 2018 zeitgemäßen Technology-Stack:

**Next.js 7.0.2** bildet das Rückgrat der Anwendung. Dieses React-Framework ermöglicht serverseitiges Rendering und statische Website-Generierung. Die Entscheidung für Next.js war strategisch klug: Die Website kann als vollständig statische HTML-Site exportiert werden, was Hosting-Kosten minimiert, Sicherheitsrisiken reduziert und maximale Performance gewährleistet.

**React 16.6.3** dient als JavaScript-Bibliothek für die Benutzeroberfläche. Die komponentenbasierte Architektur erlaubt eine klare Strukturierung und Wiederverwendbarkeit von Code-Elementen.

**styled-jsx** implementiert CSS-in-JS, wobei Styles direkt in den Komponenten definiert werden. Dies verhindert Stil-Konflikte und ermöglicht komponentenspezifisches Styling, das beim Build-Prozess optimiert wird.

**RSS-Feed-Integration** durch xmldom und xmltojson ermöglicht die dynamische Einbindung von Nachrichten der ver.di-Verkehrsabteilung – ein wichtiger Aspekt für die Aktualität der Kampagne.

### Projektstruktur und Komponenten

Die Architektur folgt einem klar durchdachten Muster. Im Zentrum steht eine komponentenbasierte Struktur mit 17 spezialisierten React-Komponenten:

**Layout-Komponenten** wie `header`, `footer` und `layout` bilden das strukturelle Gerüst. Sie definieren das globale Erscheinungsbild, binden die Custom-Font "Novel Display" ein und setzen grundlegende Styles.

**Inhaltliche Komponenten** transportieren die Kampagnenbotschaft:
- `hero`: Großformatige Banner mit eindrucksvollen Bildern und Schlagzeilen
- `demands`: Strukturierte Darstellung der gewerkschaftlichen Forderungen
- `guardians`: Präsentation der 38 prominenten Unterstützer aus Politik und Gewerkschaft
- `facts`: Visualisierung statistischer Daten zu Arbeitsbedingungen
- `quote`: Testimonials von Beschäftigten, die authentische Einblicke geben
- `news`: Integration des RSS-Feeds für aktuelle Nachrichten

**UI-Komponenten** wie `button` und `cta` (Call-to-Action) schaffen interaktive Elemente, die Nutzer zu konkreten Handlungen motivieren.

**Higher-Order Components** wie `withRSS` kapseln komplexe Logik, in diesem Fall das Abrufen und Parsen von RSS-Feeds zur Build-Zeit.

### Das Design-System

Ein besonders durchdachter Aspekt ist das zentrale Design-Token-System in der Datei `tokens.js`. Hier werden alle Designvariablen definiert:

**Farben:** Die Farbpalette beschränkt sich auf ver.di-Blau (rgb(12, 56, 141)), ein leuchtendes Gelb (rgb(254, 244, 55)) als Akzentfarbe und Weiß. Diese Reduktion schafft visuelle Klarheit und Wiedererkennbarkeit.

**Typografie:** Die Custom-Font "Novel Display" in fünf Schriftschnitten (SemiBold, Bold, Black, ExtraBlack, UltraBlack) verleiht der Website einen markanten, kraftvollen Auftritt.

**Breakpoints:** Ein fünfstufiges responsives System (400px, 767px, 820px, 1200px, 1590px) gewährleistet optimale Darstellung auf allen Geräten – vom Smartphone bis zum Wide-Screen-Monitor.

Der Mobile-First-Ansatz mit `min-width`-Media-Queries entspricht modernen Best Practices und stellt sicher, dass die Website auch auf kleinen Bildschirmen optimal funktioniert – wichtig für Beschäftigte, die oft mobil auf Informationen zugreifen.

---

## Die drei Seiten der Kampagne

### Startseite: Das Kampagnenzentrum

Die Homepage ist das Herzstück der Plattform. Sie führt Besucher durch eine sorgfältig choreografierte Abfolge von Inhalten:

1. Ein großformatiger Hero-Banner mit der Botschaft "Time for change at Ryanair" schafft sofortige visuelle Wirkung
2. Eine Einleitung erklärt die Hintergründe der Organisierungsbemühungen
3. Die detaillierte Forderungsübersicht in drei Kategorien
4. Erste Call-to-Action: "Termin buchen" für persönliche Gespräche
5. Authentische Zitate von Beschäftigten schaffen Vertrauen
6. Informationen über ver.di und die internationale Strategie
7. Zweite Call-to-Action: Gewerkschaftsbeitritt
8. Fakten und Statistiken belegen die Notwendigkeit der Kampagne

Diese Struktur folgt bewährten Prinzipien des Kampagnen-Designs: Problem aufzeigen, Lösung präsentieren, zum Handeln auffordern.

### Paten-Seite: Politische Legitimation

Die Guardians-Seite präsentiert 38 prominente Unterstützer – ein beeindruckendes Spektrum politischer Unterstützung:

- **SPD-Politiker** wie Olaf Scholz (damals Bundesfinanzminister)
- **Die Linke-Vertreter** wie Dietmar Bartsch
- **Grünen-Politiker** wie Katrin Göring-Eckardt
- **Gewerkschaftsführer** wie Frank Bsirske (ver.di-Vorsitzender)
- **Kommunalpolitiker** verschiedener Parteien

Jeder Pate ist mit Porträtfoto, Name, Funktion und einem persönlichen Statement präsent. Diese Seite ist komplett auf Deutsch gehalten und richtet sich gezielt an deutsche Beschäftigte. Die visuelle Präsentation als Grid vermittelt die Breite der Unterstützung auf einen Blick.

### News-Seite: Aktualität und Dynamik

Die News-Seite integriert den RSS-Feed von ver.di (https://verkehr.verdi.de/themen/nachrichten/rss) und hält die Kampagne aktuell. Jeder Artikel wird mit Veröffentlichungsdatum, Titel, Beschreibung und Link zum Volltext präsentiert. Diese Dynamik ist wichtig, um die Website lebendig zu halten und regelmäßige Besuche zu motivieren.

---

## Sicherheitsanalyse: Herausforderungen und Risiken

Eine eingehende Sicherheitsanalyse des Projekts hat 20 Probleme identifiziert, die sich auf vier Schweregrade verteilen. Die wichtigsten Erkenntnisse:

### Kritische Sicherheitslücken

**Das xmldom-Problem:** Die verwendete Bibliothek xmldom in Version 0.1.27 weist vier kritische Common Vulnerabilities and Exposures (CVEs) auf:

- **CVE-2022-39353:** Prototype Pollution-Schwachstelle
- **CVE-2022-37616:** XML External Entity (XXE)-Injection
- **CVE-2021-32796:** Regular Expression Denial of Service (ReDoS)
- **CVE-2021-21366:** Möglichkeit zur Ausführung von beliebigem Code

Diese Schwachstellen sind besonders problematisch, da sie beim Build-Prozess ausgenutzt werden könnten, wenn der RSS-Feed kompromittiert wird. Ein Angreifer könnte:
- Beliebigen Code auf dem Build-Server ausführen
- Lokale Dateien auslesen
- Den Build-Prozess zum Absturz bringen
- JavaScript-Prototypen manipulieren

**Fehlende Input-Validierung:** Der RSS-Feed wird ohne jegliche Validierung verarbeitet. Es gibt keine Überprüfung von:
- HTTP-Statuscodes
- Content-Type-Headern
- Antwortgrößen (könnte Gigabytes in den Speicher laden)
- XML-Struktur
- Timeout-Mechanismen

**XSS-Gefahr:** RSS-Inhalte werden ohne Sanitization direkt gerendert. Bei einem kompromittierten Feed könnten Schadscripte eingeschleust werden.

### Hochprioritäre Probleme

**Fehlende PropTypes:** Keine einzige Komponente verwendet PropTypes für Runtime-Type-Checking. Dies führt zu:
- Schwer zu findenden Bugs bei Typ-Fehlern
- Fehlender Dokumentation der erwarteten Props
- Schlechter Developer Experience

**Anonyme Exports:** Viele Komponenten werden als anonyme Funktionen exportiert, was das Debugging erschwert, da sie in React DevTools als `<Unknown>` erscheinen.

**Keine Error Boundaries:** Ein Fehler in einer einzigen Komponente führt zum Absturz der gesamten Anwendung.

### Veraltete Abhängigkeiten

Next.js 7.0.2 und React 16.6.3 stammen beide aus dem Jahr 2018. Seitdem gab es:
- Hunderte Sicherheitspatches
- Signifikante Performance-Verbesserungen
- Neue Features und APIs
- Breaking Changes, die ein Upgrade komplex machen

---

## Lösungsansätze und Patches

Für alle identifizierten Probleme wurden detaillierte Patches entwickelt:

### Kritische Fixes

**xmldom-Ersatz:** Die Migration auf `fast-xml-parser` eliminiert alle CVEs und bietet bessere Performance. Der neue Parser:
- Deaktiviert Entity-Processing (verhindert XXE-Angriffe)
- Validiert die RSS-Struktur
- Implementiert Timeouts und Größenlimits
- Bietet umfassendes Error-Handling

**Content-Sanitization:** Integration von DOMPurify schützt vor XSS-Angriffen. Alle RSS-Inhalte werden gefiltert, gefährliche Protokolle (javascript:, data:, vbscript:) werden blockiert.

**Link-Sicherheit:** Externe Links erhalten `rel="noopener noreferrer"` und `target="_blank"`, um Tabnabbing-Angriffe zu verhindern.

### Strukturelle Verbesserungen

**PropTypes-Integration:** Jede Komponente erhält vollständige PropTypes-Definitionen mit Default-Werten.

**Error Boundary:** Eine neue ErrorBoundary-Komponente fängt Fehler ab und zeigt eine benutzerfreundliche Fehlermeldung statt eines weißen Bildschirms.

**Named Exports:** Alle anonymen Komponenten erhalten explizite Namen und displayNames für besseres Debugging.

---

## Build- und Deployment-Prozess

Der Deployment-Workflow ist elegant in seiner Einfachheit:

1. **Development:** `npm run dev` startet einen lokalen Server mit Hot Module Replacement
2. **Build:** `npm run build` erstellt eine optimierte Production-Version
3. **Export:** `npm run export` generiert vollständig statische HTML-Dateien im `/dist`-Verzeichnis
4. **Deployment:** Der Inhalt von `/dist` wird auf einen beliebigen Static-File-Server (Netlify, Vercel, GitHub Pages, AWS S3) hochgeladen

Dieser Ansatz bietet mehrere Vorteile:
- **Sicherheit:** Keine Server-seitige Logik zur Laufzeit reduziert Angriffsflächen
- **Performance:** Statische Dateien werden extrem schnell ausgeliefert
- **Kosten:** Minimal, oft sogar kostenlos (GitHub Pages, Netlify Free Tier)
- **Skalierbarkeit:** CDN-Verteilung ermöglicht globale Verfügbarkeit

---

## Stärken und Schwächen

### Was funktioniert gut

**Klare Architektur:** Die komponentenbasierte Struktur mit konsequenter Trennung von Logik und Styles erleichtert Wartung und Erweiterung.

**Design-Token-System:** Die Zentralisierung aller Design-Variablen ermöglicht konsistentes Design und einfache Anpassungen.

**Responsive Design:** Der Mobile-First-Ansatz mit fünf Breakpoints gewährleistet optimale Nutzererfahrung auf allen Geräten.

**Statische Generierung:** Die Entscheidung für Static Site Generation war strategisch klug und zeitlos.

**Kampagnen-Fokus:** Die Inhaltsstruktur folgt bewährten Kampagnen-Prinzipien und führt Nutzer gezielt zu Handlungsoptionen.

### Verbesserungspotenzial

**Veralteter Tech-Stack:** Die 2018er-Versionen von Next.js und React benötigen dringend Updates.

**Sicherheitslücken:** Die kritischen CVEs erfordern sofortige Aufmerksamkeit.

**Fehlende Tests:** Keine Unit-, Integration- oder E2E-Tests vorhanden.

**Keine Internationalisierung:** Obwohl die Kampagne europaweit ist, fehlt ein i18n-Framework.

**Manuelle Content-Pflege:** Guardians-Daten sind hardcodiert; ein CMS würde Pflege erleichtern.

**Accessibility:** Während ESLint-Plugins vorhanden sind, fehlen automatisierte Accessibility-Tests.

---

## Zukunftsperspektiven

### Kurzfristige Maßnahmen (Wochen 1-2)

1. **Sicherheits-Patches anwenden:**
   - xmldom durch fast-xml-parser ersetzen
   - Input-Validierung implementieren
   - Content-Sanitization einbauen
   - PropTypes hinzufügen

2. **Error-Handling verbessern:**
   - Try-catch-Blöcke für alle async-Operationen
   - Error Boundary implementieren
   - Loading- und Error-States für RSS-Feed

### Mittelfristige Entwicklungen (Monate 1-2)

3. **Dependency-Updates:**
   - Schrittweise Migration zu Next.js 14
   - React 18-Upgrade
   - Alle Dev-Dependencies aktualisieren

4. **Code-Qualität:**
   - ESLint-Konfiguration modernisieren
   - TypeScript-Migration planen
   - Prettier-Integration optimieren

5. **Testing-Infrastruktur:**
   - Jest und React Testing Library einrichten
   - Unit-Tests für kritische Komponenten
   - E2E-Tests mit Playwright

### Langfristige Visionen (Monate 3+)

6. **TypeScript-Migration:**
   - Schrittweise Konvertierung aller Komponenten
   - Typ-Definitionen für alle Props
   - Strikte Type-Checking-Regeln

7. **Internationalisierung:**
   - next-i18next oder ähnliches Framework
   - Mehrsprachige Inhalte (Englisch, Deutsch, weitere EU-Sprachen)
   - Lokalisierte Routing-Strategie

8. **Content-Management:**
   - Headless CMS (Contentful, Strapi, Sanity)
   - Vereinfachte Pflege von Guardians, Forderungen, Zitaten
   - Preview-Funktionalität für Content-Redakteure

9. **Analytics und Monitoring:**
   - Privacy-freundliches Analytics (Plausible, Matomo)
   - Error-Tracking (Sentry)
   - Performance-Monitoring (Web Vitals)

10. **CI/CD-Pipeline:**
    - Automatisierte Tests bei Pull Requests
    - Security-Scanning (Snyk, Dependabot)
    - Automatisches Deployment bei Merges

---

## Fazit

Die verdi-ryanair-Website ist ein gelungenes Beispiel dafür, wie moderne Webtechnologien gewerkschaftliche Kampagnenarbeit unterstützen können. Die Kombination aus klarer Botschaft, ansprechender Gestaltung und technischer Umsetzung schafft eine wirksame Plattform zur Mobilisierung und Information.

Gleichzeitig zeigt das Projekt exemplarisch die Herausforderungen digitaler Projekte: Was 2018 state-of-the-art war, benötigt 2025 dringend Updates. Die identifizierten Sicherheitslücken sind keine Ausnahme, sondern die Regel bei Projekten, die über Jahre nicht aktiv gepflegt wurden.

Die erstellten Patches und Dokumentationen bieten einen klaren Fahrplan zur Modernisierung. Mit vergleichsweise geringem Aufwand lassen sich die kritischen Sicherheitsprobleme beheben. Die langfristige Weiterentwicklung – TypeScript, Testing, CMS-Integration – würde die Wartbarkeit erheblich verbessern und die Plattform zukunftssicher machen.

Für ver.di und ähnliche Organisationen bietet dieses Projekt wertvolle Lektionen:

1. **Digitale Projekte benötigen kontinuierliche Wartung**, nicht nur initiale Entwicklung
2. **Sicherheit ist keine einmalige Aufgabe**, sondern erfordert regelmäßige Audits und Updates
3. **Dokumentation ist entscheidend** für die langfristige Wartbarkeit
4. **Open-Source-Technologien bieten Flexibilität**, erfordern aber technisches Know-how
5. **Static Site Generation ist ideal für Kampagnen-Websites** – sicher, schnell, kostengünstig

Die verdi-ryanair-Website hat ihr Ziel erreicht: Sie gibt Ryanair-Beschäftigten eine Stimme, macht ihre Forderungen sichtbar und zeigt Wege zur kollektiven Organisierung auf. Mit den vorgeschlagenen technischen Verbesserungen kann sie diese Mission noch sicherer und effektiver erfüllen.

In einer Zeit, in der digitale Plattformen zunehmend zentral für soziale Bewegungen und gewerkschaftliche Arbeit werden, ist dieses Projekt ein ermutigendes Beispiel. Es zeigt, dass auch mit überschaubaren Ressourcen wirkungsvolle digitale Werkzeuge entstehen können – vorausgesetzt, sie werden strategisch konzipiert und kontinuierlich gepflegt.

Die umfassende Dokumentation, die für dieses Projekt erstellt wurde, stellt sicher, dass zukünftige Entwickler und Maintainer die Arbeit fortführen können. Sie bietet Einblicke in Architektur-Entscheidungen, dokumentiert bekannte Probleme und liefert konkrete Lösungsansätze.

Möge dieses Projekt nicht nur Ryanair-Beschäftigten zu besseren Arbeitsbedingungen verhelfen, sondern auch als Blaupause für weitere digitale Kampagnen-Plattformen dienen – technisch fundiert, sicherheitsbewusst und kampagnenpolitisch wirksam.

---

**Wortanzahl:** ~2.000 Wörter

**Autor:** Technische Analyse und Dokumentation
**Datum:** November 2025
**Lizenz:** MIT (wie das Originalprojekt)
