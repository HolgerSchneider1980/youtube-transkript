# Kurzbefehl: Transkript direkt aus der YouTube-App

Damit tippst du in der YouTube-App auf **Teilen → Transkript** und bekommst den Text nach Sprechern getrennt. Die Web-App musst du dafür nicht öffnen. Das Ergebnis landet als Notiz in der Notizen-App und zusätzlich in der Zwischenablage.

Du brauchst einmalig ca. 10 Minuten und deinen Gemini-Schlüssel (derselbe wie in der Web-App).

## Einrichten

Öffne die App **Kurzbefehle** → unten **Kurzbefehle** → oben **+**. Oben auf den Namen tippen und **Transkript** nennen.

Füge nacheinander diese Aktionen hinzu (über das Suchfeld unten „Aktion suchen“):

**1. Aktion „Text“**
Füge deinen Gemini-Schlüssel ein (beginnt mit `AIza…`). Tippe lange auf die Aktion → **Umbenennen** → `Schlüssel`.

**2. Aktion „Text“** (eine zweite)
Kopiere genau diesen Text hinein:

```
{"contents":[{"parts":[{"file_data":{"file_uri":"URL"}},{"text":"Erstelle eine vollständige, wortgetreue Abschrift von allem, was in diesem Video gesprochen wird. Trenne nach Sprechern und beginne einen neuen Absatz, sobald jemand anderes spricht. Benenne Sprecher mit echtem Namen, wenn er im Video eindeutig genannt wird, sonst Sprecher 1, Sprecher 2 usw. Format je Absatz: Name [MM:SS]: Text. Schreibe in der gesprochenen Sprache, nicht übersetzen, nichts zusammenfassen. Erste Zeile: Titel des Videos."}]}],"generationConfig":{"maxOutputTokens":65536,"temperature":0.2,"mediaResolution":"MEDIA_RESOLUTION_LOW"}}
```

Markiere dann das Wort **URL** (zwischen den Anführungszeichen, die Anführungszeichen bleiben stehen) und ersetze es über die Leiste über der Tastatur durch die Variable **Kurzbefehleingabe**.

**3. Aktion „Inhalte von URL abrufen“**
- URL: `https://generativelanguage.googleapis.com/v1beta/models/gemini-flash-latest:generateContent`
- Auf den Pfeil **>** tippen:
  - Methode: **POST**
  - Header: **Neuen Header hinzufügen** → Schlüssel `x-goog-api-key`, Wert = Variable **Schlüssel**
  - Noch einen Header: `Content-Type` = `application/json`
  - Anfragetext: **Datei** → Variable **Text** (das Ergebnis aus Schritt 2)

**4. Aktion „Wörterbuchwert abrufen“**
„**Wert** für `candidates.1.content.parts.1.text` in **Inhalte der URL**“

**5. Aktion „Notiz erstellen“** mit **Wörterbuchwert**

**6. Aktion „In Zwischenablage kopieren“** mit **Wörterbuchwert**

**7. Aktion „Mitteilung anzeigen“** mit dem Text `Transkript fertig – liegt in Notizen`

Zum Schluss unten auf das **ⓘ** (Details) tippen → **Im Share-Sheet anzeigen** einschalten. Bei „Empfängt“ reichen **URLs** und **Text**. Bei „Wenn keine Eingabe“ → **Zwischenablage abrufen**. So kannst du ihn auch starten, nachdem du einen Link kopiert hast.

## Bei „high demand“ automatisch neu versuchen (empfohlen)

Wenn Google gerade überlastet ist, liefert Schritt 4 nichts. So versucht der Kurzbefehl es bis zu 3-mal, beim 3. Mal mit einem leichteren Modell. Sobald ein Versuch klappt, hört er auf:

1. Vor Schritt 3 die Aktion **„Text“** einfügen und leer lassen, darunter **„Variable festlegen“** → Name `Ergebnis`, Wert **Text**.
2. Darunter die Aktion **„Liste“** mit drei Einträgen: `gemini-flash-latest`, `gemini-flash-latest`, `gemini-flash-lite-latest`.
3. Darunter **„Mit jedem Objekt wiederholen“** (in **Liste**).
4. In die Schleife: **„Wenn“** → **Ergebnis** → **hat keinen Wert**. In diesen Wenn-Teil die Schritte 3 und 4 ziehen.
5. In Schritt 3 in der URL `gemini-flash-latest` markieren und durch die Variable **Wiederholungsobjekt** ersetzen.
6. Direkt nach Schritt 4 (noch im Wenn-Teil) ein zweites **„Wenn“** → **Wörterbuchwert** → **hat einen Wert**:
   - im Wenn-Teil: **„Variable festlegen“** → `Ergebnis` = **Wörterbuchwert**
   - im Sonst-Teil: **„Warten“** → 10 Sekunden
7. Nach der Schleife setzen die Schritte 5 bis 7 statt **Wörterbuchwert** die Variable **Ergebnis** ein.

## Benutzen

YouTube-App → Video oder Short → **Teilen** → in der Leiste nach rechts wischen → **Mehr** → **Transkript**. Beim ersten Mal fragt iOS, ob der Kurzbefehl Google kontaktieren darf: **Immer erlauben**.

Oben am Bildschirm siehst du dann den Fortschritt. Je nach Länge des Videos dauert es 1–3 Minuten. In der Zeit kannst du weiter YouTube schauen. **Sperr das iPhone aber nicht**, sonst bricht iOS lange Abrufe manchmal ab.

## Wenn es nicht klappt

- **„Wörterbuchwert“ ist leer:** Ersetze Schritt 4 testweise durch „Ergebnis anzeigen“ mit **Inhalte der URL**. Dort steht dann die Fehlermeldung von Google.
- **Modell nicht gefunden:** Ersetze in Schritt 3 `gemini-flash-latest` durch den Modellnamen, den die Web-App in den Einstellungen anzeigt.
- **Kontingent erschöpft:** Im kostenlosen Tarif sind ca. 8 Stunden Video pro Tag möglich.
