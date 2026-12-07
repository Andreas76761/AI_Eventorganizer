# AI Messe Guide – Benutzerhandbuch

Version 1.2 · Stand: 7. Dezember 2026 · Live: https://ai-messe-guide.vercel.app

Der AI Messe Guide verwaltet deine AI-Messen, -Konferenzen und -Veranstaltungen: vom Entdecken über Anmeldung, Reise- und Kostenplanung bis zu Community, Nachrichten und Materialien. Dieses Handbuch führt durch alle Funktionen.

---

## 1. Erste Schritte

### 1.1 App öffnen
- **Lokal:** `index.html` im Browser öffnen oder einen kleinen Webserver starten (`python -m http.server 8933`).
- **Online:** die von dir veröffentlichte Vercel-Adresse aufrufen.

Beim ersten Start ist die App mit 10 AI-Veranstaltungen 2026 vorbefüllt (als „Startdatensatz“ markiert – Termine vor Buchung beim Veranstalter prüfen). Alle Daten werden **lokal in deinem Browser** gespeichert; im Cloud-Modus zusätzlich verschlüsselt in deinem Supabase-Konto synchronisiert.

### 1.2 Anmelden
Klicke unten links auf **„🔐 Mit E-Mail anmelden“**:
- **Lokaler Modus:** E-Mail eingeben → 6-stelliger Bestätigungscode wird angezeigt (Demo-Modus ohne Mailserver) → Code eintippen. Unbekannte E-Mail-Adressen registrieren sich dabei als neues Mitglied (Name, Stadt).
- **Cloud-Modus:** E-Mail + Passwort; neue Konten über „Neues Konto registrieren“ mit Bestätigungslink per E-Mail. Ist MFA aktiv, wird zusätzlich der Code deiner Authenticator-App abgefragt.

Ohne Anmeldung kannst du alles ansehen und deine eigene Planung führen; Community-Aktionen (Beiträge, Treffen, Mitfahrten, Nachrichten, Datei-Sharing) erfordern die Anmeldung.

### 1.2b Als App installieren (PWA)

Der AI Messe Guide ist eine **Progressive Web App**: Im Browser (Chrome/Edge/Safari) über „App installieren“ bzw. „Zum Startbildschirm hinzufügen“ landet er als Icon auf Handy oder Desktop, startet im Vollbild und **funktioniert offline** — ideal in Messehallen mit schlechtem Empfang. Daten und Fotos bleiben wie gewohnt lokal gespeichert; nur OCR/PDF-Anzeige und Live-Kurse brauchen kurz Netz.

### 1.3 Design wählen
Unten in der Seitenleiste stehen drei Designs: 🌌 **Neon Deep** (dunkel), 📰 **Editorial Light** (helles Magazin), 🏢 **Corporate Clean** (helles Dashboard). Die Wahl wird gespeichert.

---

## 2. Dashboard

Die Startseite zeigt:
- **Kennzahlen:** Anzahl Veranstaltungen, Anmeldungen, Gesamtkosten, nächste Veranstaltung mit Countdown.
- **Kostenaufteilung:** eigene KPI-Reihe für Eintritt / Fahrtkosten / Übernachtung / Verpflegung sowie die Tabelle **„Kostenaufteilung je Veranstaltung“** mit Summenzeile.
- **Auswahllisten-Banner:** wie viele Veranstaltungen noch auf deine Teilnahme-Entscheidung warten.
- **Anstehende Veranstaltungen** mit **Details**-Button (siehe 4.4) und die letzten Community-Beiträge.

---

## 3. Kalender

Monatsansicht mit farbigen Veranstaltungs-Chips (mehrtägige Termine erscheinen an jedem Tag) und Jahresliste darunter. Über ‹ › blätterst du durch die Monate; **„+ Veranstaltung“** legt eigene Termine an.

---

## 4. Veranstaltungen

Auch diese Ansicht hat oben rechts ein **☰-Menü** mit fünf Bereichen:
- **🎪 Übersicht** — das Kartenraster (Standard)
- **🗺 Deutschlandkarte** — alle Veranstaltungsorte auf der Karte (16 Bundesländer), nach dem Muster des Standorte-Tabs der 1E9-Festival-App: Kreisgröße und Zahl zeigen die Anzahl der Events pro Stadt; rechts die **Stadt-Chips** mit Zählern; Klick auf Marker oder Chip wählt die Stadt aus (goldene Hervorhebung) und zeigt ihre Veranstaltungen **direkt im Panel** darunter (nochmal klicken hebt die Auswahl auf). Zusätzlich zu Suche und Statusfilter gibt es eine **Kategorie-Filterzeile** (Konferenz, Summit, Festival, Kongress, Messe), die live auf Karte und Chips wirkt.
- **📆 Zeitleiste** — chronologisch nach Monaten gruppiert
- **🔖 Merkliste** — alles, was du im Details-Popup vorgemerkt oder bewertet hast
- **🗄 Archiv** — vergangene Veranstaltungen für die Nachbetrachtung
- **📈 Statistik** — Auswertungen über alles: Veranstaltungen nach Kategorie/Stadt/Status, Session- und Speaker-Themen, Top-Firmen nach Speakern

### 4.1 Suchen und filtern
Das Suchfeld filtert live nach Name, Ort, Venue, Kategorie und Beschreibung. Treffer, die nur in der Auswahlliste existieren, werden als Hinweis-Banner angezeigt. Filter-Chips: Alle / Anstehend / Angemeldet / Bezahlt / Besucht.

### 4.2 Anlegen und bearbeiten
**„+ Neue Veranstaltung“** bzw. **„✎ Bearbeiten“** im Detail: Name, Kategorie, Ort, Venue, Zeitraum, Ticketpreis, Farbe, Website, Beschreibung.

### 4.3 Die sechs Tabs einer Veranstaltung
| Tab | Inhalt |
|---|---|
| **Übersicht** | Beschreibung, Eckdaten, Google-Kalender-/.ics-Export, Teilnehmer, Schnellstatistik |
| **Programm** | Sessions mit Tag, Zeit, Bühne, Thema und Speaker-Verknüpfung; Filter nach Tag/Bühne; ★ markiert Favoriten — mit „Nur Favoriten“ wird daraus dein persönlicher Tagesplan. **⬆ Import** liest ganze Agenden aus CSV/JSON ein (Kopfzeile `titel;tag;start;ende;buehne;thema;speaker`, Duplikate werden erkannt, Speaker automatisch angelegt) — Beispieldatei mit 241 WAD-Sessions: `docs/beispiele/wad2026-sessions.csv` |
| **Speaker** | Referenten-Verzeichnis mit Rolle, Firma, Thema, Bio und **Promi-Rating** (1–5 ★); Themenfilter; Detailansicht zeigt die Sessions des Speakers; darunter das automatisch aggregierte **🏢 Firmenverzeichnis** |
| **Anmeldung & Bezahlung** | Status (Interessiert → Angemeldet → Bezahlt → Besucht), Tickettyp, Preis, Zahlungsart, Bestell-Nr., „Als bezahlt markieren“. Die App verwaltet den Status – gebucht wird beim Veranstalter |
| **Reise** | Reiseabschnitte (Pkw, Bahn, Flug, ÖPNV, Fernbus …) mit Zeiten und Kosten; Unterkünfte mit Check-in/-out |
| **Kosten** | alle Posten der Veranstaltung; Eintritt/Fahrt/Hotel entstehen automatisch, Verpflegung & Sonstiges manuell |
| **Community** | Teilnehmer, Treffen, Mitfahrgelegenheiten, Austausch-Feed (siehe 7) |
| **Materialien** | Notizen (mit 🎤 Diktat), Präsentationen mit Sharing-Runde und 📖 Foliengalerie, Bildergalerie mit 🔎 OCR (siehe 8) |
| **Trends & Nuggets** | Nachbetrachtung: 🧭 Trends mit Relevanz (1–5 ●) und Einschätzung, 💎 Nuggets als Kernaussagen/Zitate mit Quelle |

### 4.4 Details-Popup
Der **Details**-Button (Dashboard/Listen) öffnet die Kurzübersicht: Datum, Ort, Status, Kosten mit Aufteilung, Inhalt, Website – plus **Bewertung (1–5 Sterne)**, **Teilnahme ✓/✕** und **🔖 Merker** zum Vormerken.

---

## 5. Auswahlliste

Kuratierte AI-Veranstaltungen 2025/2026 aus Web-Recherche und deinem Google-Kalender:
- **Teilnahme Ja / ? Vlt / Nein** je Zeile; „Ja“ übernimmt die Veranstaltung mit Status „Interessiert“ in deine Liste (verknüpfte Events werden nicht dupliziert), „? Vlt“ merkt sie als unentschieden vor (eigener Filter und Zähler, keine Übernahme), „Nein“ räumt automatisch Übernommenes wieder auf.
- **👥-Anzeige:** Bei verknüpften Veranstaltungen zeigt ein Badge, wie viele andere Community-Mitglieder dort bereits als Teilnehmer eingetragen sind (Namen im Tooltip).
- **Kosten** direkt in der Tabelle editierbar – fließen als Ticketpreis in die Übernahme ein.
- **📆-Button** je Zeile trägt den Termin in Google Kalender ein; **„.ics aller Zusagen“** exportiert alle Ja-Termine gesammelt.
- Filter nach Jahr und Entscheidungsstatus; Quelle je Eintrag (📆 Kalender / 🔎 Recherche).

---

## 6. Kosten

**🧾 Reisekostenabrechnung als PDF:** Im Kosten-Tab jeder Veranstaltung erzeugt „Abrechnung (PDF)“ ein druckfertiges Dokument — Reiseverlauf, Übernachtungen, Kostenaufstellung mit Netto/USt/Brutto und Beleg-Währung, Erstattungsbetrag und Unterschriftszeilen. Es öffnet sich im Browser-Druckdialog: dort „Als PDF speichern“ wählen.

Globale Auswertung über alle Veranstaltungen: Gesamt-KPIs, Verteilung nach Kategorie (Eintritt, Fahrtkosten, Übernachtung, Verpflegung, Sonstiges), Einzelposten je Veranstaltung und **CSV-Export** (Semikolon-getrennt, Excel-tauglich). Posten mit „auto“ stammen aus Anmeldung/Reise/Hotel und werden dort bearbeitet.

**Netto / USt / Brutto & Fremdwährung:** Manuelle Kostenposten erfasst du als Bruttobetrag mit **Währung** (EUR, USD, GBP, CHF u. a.) und **USt-Satz** (19/7/0 %). Bei Fremdwährung rechnet die App mit dem **Kurs** in EUR um — der Kurs wird als Richtwert vorbelegt, online automatisch mit dem EZB-Referenzkurs aktualisiert und ist manuell überschreibbar (Beleg-Kurs). Die Live-Vorschau im Formular zeigt Netto + USt = Brutto; die Kostentabellen führen eigene Netto-/USt-/Brutto-Spalten samt Summenzeile, der CSV-Export enthält zusätzlich USt-Satz, Währung, Originalbetrag und Kurs. Hinweis: Bei Auslandsrechnungen mit Reverse-Charge den USt-Satz 0 % wählen.

---

## 7. Community & Nachrichten

Die Community-Ansicht hat oben rechts ein **☰-Menü** mit sechs Bereichen: 👤 Profile & Mitglieder, 🤝 Matching (Suche ↔ Biete), 📅 Meine nächsten Events, 🚘 Mitfahrgelegenheiten, 🍽 Treffen, 💬 Nachrichten.

- **🤝 Matching:** vergleicht automatisch die „Suche“-Felder aller Profile mit den „Biete“-Feldern der anderen und listet Treffer mit den passenden Stichworten und einem ✉-Kontakt-Knopf. Darunter: Mitglieder mit gemeinsamen Interessen. Je konkreter die Profilfelder, desto besser die Treffer.
- **📅 Meine nächsten Events:** anstehende Veranstaltungen, bei denen du Teilnehmer bist oder dein Anmeldestatus Interessiert/Angemeldet/Bezahlt ist — dieselbe Liste erscheint in jeder Profil-Detailansicht.
- **Mitglieder & Kurzprofile:** unter „Community“ anlegen/bearbeiten; zusätzlich registriert jede neue Login-E-Mail automatisch ein Mitglied. Jedes Profil kann enthalten: Wohnort, Firma, Alter, Geschlecht, **Interessen** und **Fähigkeiten** (als Chips), **aktuelles Projekt** sowie **🔎 Suche / 🤝 Biete** für gezieltes Netzwerken auf der Messe. Klick auf eine Profilkarte öffnet die Detailansicht mit „Nachricht senden“.
- **Treffen:** je Veranstaltung planbar (Mittagessen, vor/während der Konferenz, Nachbetrachtung …) mit Zeit, Ort, Teilnehmern – **„Teilnehmen/Absagen“** per Klick.
- **Mitfahrgelegenheiten:** als Fahrer anbieten (Abfahrtsort, Zeit, Plätze); andere steigen mit **„Mitfahren“** ein – die Platzverwaltung zählt mit.
- **Austausch:** Kommentar-Feed je Veranstaltung.
- **💬 Nachrichten:** Direktnachrichten zwischen Mitgliedern mit Ungelesen-Zähler in der Navigation und Lesebestätigung (✓ gesendet / ✓✓ gelesen). Start über den Navigationspunkt oder den ✉-Button bei einem Mitglied.

---

## 7b. Team-Zusammenarbeit ohne Server

- **📦 Event-Paket** (Übersicht-Tab): exportiert die gemeinsame Planung einer Veranstaltung (Sessions, Speaker, Treffen, Mitfahrten, Beiträge, Notizen, Trends/Nuggets — **ohne** persönliche Kosten/Reisen) als Datei. Kollegen importieren sie über „📦 Paket-Import“ (Veranstaltungen-Übersicht): **Zusammenführen statt Ersetzen** — Vorhandenes bleibt, nur Neues kommt dazu; mehrfacher Import schadet nicht. So plant ihr asynchron per E-Mail/Messenger gemeinsam.
- **📋 Steckbrief** (Übersicht-Tab): kopiert einen fertigen „Wer kommt mit?“-Text (Datum, Ort, Preis, Treffen, freie Mitfahrplätze) für WhatsApp/Teams/E-Mail.
- **📆 Treffen-Einladung** (an jedem Treffen): lädt eine .ics mit Uhrzeit herunter und öffnet einen fertigen E-Mail-Entwurf an alle Teilnehmer mit E-Mail-Adresse — der Termin landet auch bei Leuten ohne App im Kalender.
- **🗳 Terminabstimmung** (an jedem Treffen): mehrere Zeitvorschläge sammeln, Team stimmt ab, „Fixieren“ übernimmt den Gewinner als Treffen-Zeit (Doodle-light).
- **👥 Session-Abdeckung** (Programm-Tab): pro Session festlegen, wer aus dem Team reingeht. Die Kopfzeile zeigt „X/Y abgedeckt“, die Team-Filterzeile liefert den **Laufzettel je Person** und „❌ Unbesetzt“ zeigt Sessions ohne Abdeckung — Divide & Conquer bei parallelen Tracks.
- **✅ Aufgaben** (Community-Tab der Veranstaltung): Checkliste mit Zuständigen („Tisch reservieren“, „Visitenkarten mitbringen“ …).

## 8. Materialien & Sharing

- **Notizen:** je Veranstaltung, mit Titel und Änderungszeit — und **🎤 Diktierfunktion**: Im Notiz-Formular auf „Diktieren“ klicken und sprechen (deutsch); der Text erscheint satzweise im Feld (Chrome/Edge, Mikrofon-Freigabe nötig).
- **Präsentationen & Dokumente:** Upload (PDF, PPTX, DOCX …). Jede Datei gehört ihrem Uploader; über 🔗/🔒 schaltest du sie geteilt/privat. Geteilte Dateien sehen nur Mitglieder der **Sharing-Runde** der Veranstaltung („Zum Sharing anmelden“). PDFs haben einen **📖-Knopf**: Die Folien werden direkt in der App durchblätterbar angezeigt (bis 40 Seiten, Anzeige lädt einmalig eine Bibliothek aus dem Netz).
- **Bilder:** Galerie mit Vollbild-Ansicht. Fotos werden beim Hochladen **automatisch auf max. 1920 px verkleinert** (JPEG; spart Browserspeicher — ein 9-MB-Handyfoto wird zu wenigen hundert KB; kleine Bilder und GIF/SVG bleiben unverändert). Dazu **🔎 Texterkennung (OCR)**: Der 🔎-Knopf auf einem Bild erkennt den Folientext (deutsch+englisch; der erste Lauf lädt einmalig Sprachdaten, online nötig). Erkannter Text wird am Bild gespeichert (grüne Markierung), ist über das Suchfeld der Galerie **durchsuchbar** und lässt sich per Klick **als Notiz übernehmen** — so werden abfotografierte Folien wiederauffindbar.

Dateien liegen in der IndexedDB deines Browsers (kein automatischer Cloud-Upload).

---

## 8b. LinkedIn-Posts (📣 Posts)

Das Register **📣 Posts** erzeugt je Veranstaltung drei fertige LinkedIn-Beiträge:
- **📅 Vor dem Termin** („Save the Date“): Datum/Ort, deine Programm-Highlights (★-Favoriten zuerst), Top-Speaker, Anzahl geplanter Treffen, „Wer ist auch dort?“-CTA
- **🔴 Während des Termins** („Live vor Ort“): Tagesplan, erste Erkenntnis (aus den Nuggets), Kaffee-CTA
- **✅ Nach dem Termin** („Recap“): Zahlen (Sessions/Speaker/Erkenntnisse), deine Top-Trends nummeriert, das Zitat des Events, Dank + Frage an die Community

Zu jedem Post wird ein **Share-Bild im LinkedIn-Format (1200×627)** im Design der Veranstaltung generiert (Phase-Badge, Titel, Datum, Ort). Die Texte sind **direkt editierbar** (Änderungen werden gespeichert, ↺ setzt auf den generierten Text zurück), „📋 Text kopieren“ legt sie in die Zwischenablage, „⬇ Bild (PNG)“ lädt die Grafik herunter. Faustregel: Je besser Programm, Speaker und Trends & Nuggets gepflegt sind, desto konkreter die Posts.

## 8c. Insight Radar (Trend-Radar je Event)

Das Register **Insight Radar** zeigt, welche Themen auf einer Veranstaltung wirklich belegt waren: Makro- und Mikrotrends, abgeleitet aus wörtlich zitierten Aussagen der Vorträge – keine redaktionelle Auswahl, sondern feste Schwellen (z. B. Mikrotrend ab 6 Sessions und 2 Absenderrollen).

**Event auswählen:** Beim Öffnen erscheint die Event-Auswahl. Mitgeliefert ist die **AI Week Frankfurt 2026** (115 Sessions, 1.053 Signale). Über **„Export importieren“** lädst du weitere Events: eine JSON-Datei im Format `trendradar-export/1` oder direkt eine generierte Radar-HTML-Seite – die App zieht die Daten selbst heraus. Importe bleiben lokal in deinem Browser (IndexedDB) und lassen sich auf der Startseite wieder entfernen.

**Das Radar lesen:**
- **Farbe/Sektor** = Themenfeld; oben rechts umschaltbar zwischen inhaltlichen **Dimensionen** (A–E) und **STEEP** (Social/Technological/Economic/Environmental/Political)
- **Ringe** = Belegstärke: innen stark belegt (oberes Score-Terzil), außen schwach; gestrichelt = unter Schwelle. Bei Exporten mit mehreren Events ist zusätzlich **Momentum** wählbar (neu/steigend/stabil/fallend)
- **Punktgröße** = Anzahl Sessions; **Klick** auf einen Makrotrend zoomt in seine Mikrotrends, Klick auf einen Mikrotrend zeigt die Belegzitate

**Trendkarte (rechts):** Definition, Kennzahlen (Signale/Sessions/Rollen/Score), **Absender-Mix** als Balken (wer trägt den Trend: Anwender, Anbieter, Forschung …), Belegzitate mit wörtlichem Zitat, Fundstelle und Quellen-Link, Gegenstimmen, verwandte Trends. **„Trendkarte kopieren“** legt die Karte als Markdown + HTML in die Zwischenablage, fürs Radar gibt es **PNG kopieren/speichern** (mit Titel und nummerierter Legende – fertig für Folien oder LinkedIn).

**Die fünf Ansichten:**
- **Radar** – das Diagramm mit Legende und Trendkarte
- **Sessions & Firmen** – alle Vorträge/Panels/Workshops mit Speakern sowie das Firmen-/Ausstellerverzeichnis; „→ Signale“ springt zu den belegten Aussagen
- **Alle Trends** – sortierbare Gesamttabelle aller Makro- und Mikrotrends mit Kennzahlen
- **Suche** – Volltext über Aussage, Zitat, Session-Titel, Speaker und Firma, gruppiert nach Trend
- **Methodenblatt** – Quellenlage, Codierung, Schwellen und Parameter des Exports

**Filter** (Absenderrolle, Beitragsart, Evidenzgrad, Tag, Track) wirken live auf Zählung, Score und Ringe – so siehst du z. B., welche Trends übrig bleiben, wenn nur **Anwender**-Sessions zählen. ⚠-Markierungen kennzeichnen unsichere Zuordnungen, „Paraphrase“ nicht wörtlich auffindbare Zitate.

**Event-Archive (nach Jahren getrennt):** Auf der Event-Auswahl findest du zusätzlich Archive je Veranstaltung mit Jahres-Tabs 2024 · 2025 · 2026, Eckdaten, Quellen-Links und einer Live-Suche über alle Bereiche:
- **AI Week Frankfurt – Archiv:** 2026 mit komplettem Programm – bei 124 Vorträgen führt **„▶ Transkript & Summary“** direkt zum Mitschnitt-Text (Original + Übersetzung auf phont.ai) –, dazu 178 Speaker, 22 Aussteller mit Standnummern/Websites und die Workshops; 2025 und 2024 mit Highlights (Aftermovie, Boardroom, Expo) und allem, was noch öffentlich dokumentiert ist
- **WeAreDevelopers World Congress – Archiv:** 2026 mit allen 241 Sessions (Tag 0–2, Bühnen, Tracks) und 270 Speakern; 2025 und 2024 mit Eckdaten, After-Movies und Recaps
- **Weitere Messe-Archive 2025/2026:** 1E9 Festival der Zukunft (2026 vollständig – jeder Vortrag/Workshop mit Inhaltsbeschreibung, 313 Speaker mit Bio, 254 Firmen), data:unplugged, Rise of AI, Big Data & AI World Frankfurt, AIDAQ (Bitkom) und Bits & Pretzels – mit Eckdaten, Schlüssel-Personen und Quellen. Jede Archiv-Karte zeigt deinen **Teilnahme-Status** aus der App („teilgenommen ✓“ bei Status Besucht), sofern das Event in deiner Veranstaltungsliste verknüpft ist

**Mein Projekt (je Event und Jahr):** Jedes Archiv hat den Bereich **„Mein Projekt“** – eine eigene, lokale Datenhaltung pro Event und Jahr (IndexedDB dieses Browsers). Dort sammelst du eigene Fotos, Bilder, Dateien und Informationen:
- **Hinzufügen:** per Datei-Upload (mehrere auf einmal; Fotos werden automatisch verkleinert), per **Zwischenablage** (Button „Aus Zwischenablage einfügen“ oder einfach **Strg+V** im Projektbereich – Bilder und Text) oder als reiner Notiz-/Texteintrag
- **Jeder Eintrag speichert:** Datum/Uhrzeit, **Erfasser** (vorbelegt mit deinem Namen), **Label** und deine **Notiz**; Einträge lassen sich bearbeiten, herunterladen und löschen, die Suche filtert auch den Projektbereich
- Projekte sind strikt getrennt: 1E9 2026 hat eine andere Ablage als 1E9 2025 oder Bits & Pretzels 2026

## 8d. To-do (offene Aktivitäten)

Das Register **To-do** sammelt alles, was noch zu erledigen ist – der Zähler in der Navigation zeigt die Zahl der offenen Punkte.

- **Jedes To-do hat einen Status** (Offen / In Arbeit / Erledigt), umschaltbar direkt in der Liste, dazu **Anlege-, Fällig- und Erledigt-Datum**. Überfällige Punkte werden rot markiert; offene To-dos sind nach Fälligkeit sortiert.
- **Eigene To-dos** legst du über „+ Neues To-do" an (Titel, Notiz, Status, Fälligkeit) und kannst sie jederzeit bearbeiten oder löschen.
- **App-Hinweise:** Die App trägt offene Betriebsaufgaben selbst ein (z. B. Impressum ausfüllen, Supabase neu anbinden, Frühbucher-Fristen, fehlende Ticketpreise) – erkennbar am Etikett „App-Hinweis". Aktualisiert die App einen Hinweis, bleiben dein Status und deine Fälligkeit erhalten; gelöschte Hinweise kommen nicht wieder.
- **Aufgaben aus Veranstaltungen** (Team-Aufgabenlisten, siehe 7b) erscheinen unten automatisch mit – abhakbar, mit Sprung zur Veranstaltung.
- Filter **Offen / Erledigt / Alle** oben in der Liste.

## 9. Konto, Datenschutz & Sicherheit

Über **⚙ Konto & Daten** (Seitenleiste):
- **📤 Datenexport:** sämtliche App-Daten als JSON (DSGVO Art. 20) – inklusive Dateien, Bilder und Projekteinträge aus IndexedDB; der Import stellt alles wieder her. Hinweis: Der Cloud-Sync überträgt nur den App-Zustand, Binärdaten sichert der JSON-Export.
- **🛡 MFA einrichten** (Cloud-Modus): QR-Code mit Authenticator-App scannen, Code bestätigen – ab dann verlangt jeder Login den zweiten Faktor.
- **🗑 Konto löschen:** entfernt dein Profil und alle deine Inhalte (Beiträge, Nachrichten, Mitfahrten, eigene Dateien); im Cloud-Modus zusätzlich das Supabase-Konto (DSGVO Art. 17). Zweifache Sicherheitsabfrage.
- **⚠️ Alle lokalen Daten löschen:** setzt die App in den Auslieferungszustand zurück.

Rechtliche Informationen: „Datenschutz“ und „Impressum / EU AI Act“ unten in der Seitenleiste.

---

## 10. Tipps & Fehlerbehebung

- **Termine der Startdaten** sind recherchierte Werte – vor Buchung immer die verlinkte Veranstalter-Website prüfen (Hinweis in der App).
- **Daten weg nach Browserwechsel?** Lokale Daten gelten pro Browser und Gerät. Für geräteübergreifende Nutzung den Cloud-Modus einrichten (README, Abschnitt Veröffentlichung).
- **Code beim Demo-Login vertippt?** Einfach erneut „Anmelden“ wählen – es wird ein neuer Code erzeugt.
- **Speicherplatz:** Browser begrenzen IndexedDB (meist mehrere GB). Sehr große Videodateien besser extern ablegen und in Notizen verlinken.
- **Backup:** regelmäßig ⚙ → Datenexport nutzen; die JSON-Datei sichert die komplette Planung **inklusive aller Dateien, Bilder und Projekteinträge** (seit 26.11.2026) und lässt sich auf jedem Gerät wieder importieren.
