# 🧪 Aggregatzustände – Lernen & Quiz

Interaktives Lern-Dashboard zum Thema **Aggregatzustände** für den Physik- bzw. Naturwissenschaftsunterricht der Sekundarstufe. Eine einzige HTML-Datei, keine Installation nötig – einfach im Browser öffnen.

🔗 **Live-Demo:** https://temmchen.github.io/aggregatzustaende-quiz/

## Für wen?

- Schülerinnen und Schüler der Sekundarstufe, die das Thema lernen oder für eine Prüfung wiederholen.
- Lehrkräfte, die im Unterricht oder zur Hausaufgabe ein interaktives Werkzeug einsetzen möchten.

## Was ist drin?

### 📘 Lernteil
- Die vier Aggregatzustände **fest**, **flüssig**, **gasförmig** und **Plasma**.
- Pro Zustand: Beschreibung, Eigenschaften (Form, Volumen, Teilchenanordnung, Teilchenbewegung), Beispiele.
- Kleine CSS-Animationen, die die Teilchenbewegung sichtbar machen.
- Übersicht aller **Übergänge** (Schmelzen, Erstarren, Verdampfen, Kondensieren, Sublimieren, Resublimieren).

### 🎯 Quiz
- **5 zufällige Fragen** pro Durchlauf aus einem Pool von 20 Fragen.
- Multiple Choice mit 4 Antwortmöglichkeiten – auch die Reihenfolge wird zufällig gemischt.
- Fortschrittsbalken und „Frage X von 5"-Anzeige.
- Auswertung erst **am Ende** (näher an einer Prüfungssituation).

### 📊 Auswertung
- Punktzahl groß angezeigt mit Smiley und kleinem Feedback-Text.
- Tabelle mit allen Fragen, der eigenen Antwort, der richtigen Antwort und ✅/❌.
- Bei jeder falschen Antwort: kurze Erklärung – ideal für die Prüfungsvorbereitung.
- **„Nochmal versuchen"** für 5 neue Zufallsfragen.
- **„Drucken / PDF"** mit sauberem Druck-Layout zum Mitnehmen.

## Bedienung

1. Seite öffnen – der Lernteil ist standardmäßig sichtbar.
2. Die vier Kacheln durchlesen, Übergänge anschauen.
3. Auf **„Quiz starten"** klicken (oder oben auf den Tab „Quiz").
4. Bei jeder Frage eine Antwort wählen und auf **„Weiter →"** klicken.
5. Nach 5 Fragen erscheint automatisch die **Auswertung**.
6. Mit **„Nochmal versuchen"** neue 5 Zufallsfragen starten oder die Auswertung **drucken**.

Das Dashboard ist mobil-tauglich und funktioniert sowohl im Hell- als auch im Dunkelmodus (richtet sich nach den Systemeinstellungen).

## Fragenliste erweitern

Alle Fragen stehen in der `index.html` in einem JavaScript-Array namens `QUESTIONS`. Eine Frage hat folgendes Format:

```js
{
  q: "Wie heißt der Übergang von fest zu flüssig?",
  options: ["Schmelzen", "Erstarren", "Verdampfen", "Resublimieren"],
  correct: "Schmelzen",
  explain: "Von fest zu flüssig heißt Schmelzen, z. B. Eis wird zu Wasser."
}
```

- `q`: Fragetext
- `options`: Antwortmöglichkeiten (3–4 Stück, eine davon muss exakt mit `correct` übereinstimmen)
- `correct`: die richtige Antwort
- `explain`: kurze Erklärung, die bei falschen Antworten in der Auswertung erscheint

Einfach einen neuen Block ans Array anhängen – das Quiz wählt automatisch zufällig 5 Fragen aus dem ganzen Pool.

## Lokal benutzen

```bash
git clone https://github.com/temmchen/aggregatzustaende-quiz.git
cd aggregatzustaende-quiz
open index.html   # oder einfach im Browser öffnen
```

## Technik

- Reines HTML + CSS + Vanilla JavaScript, **kein Framework**, keine Abhängigkeiten.
- Eine einzige `index.html`-Datei.
- Funktioniert offline.

## Lizenz

MIT – siehe [LICENSE](LICENSE). © 2026 Tom Bleyer
