# Weighlos-MCP-Server

[English](README.md)

Weighlos ist eine App für iPhone und Android mit KI-Trainer. Dein KI-Trainer erstellt dir deinen Plan mit Phasen und
Meilensteinen, dazu Mahlzeiten- und Sportpläne. Du fragst ihn per Chat oder diktierst deine Frage, du sagst ihm, was du
gegessen oder trainiert hast, und er trägt es ein. Welche Nachrichten er von selbst schickt, legst du im Chat mit ihm
fest. Essen trägst du per Foto oder in ein paar Worten ein. In einer Gruppe lädst du deine Freunde per Link ein.

Der Weighlos-MCP-Server bringt einen Teil davon in ChatGPT, Claude und andere Programme, die das Model Context Protocol
(MCP) sprechen. Du fragst im normalen Chat, und der Assistent holt sich die Zahlen bei Weighlos: Nährwerte aus dem
Weighlos-Katalog, eine KI-Schätzung deiner Mahlzeit, ein Kalorienziel innerhalb der Gesundheitsgrenzen der App, die
Vorschau eines Plans bis zum Zielgewicht, Essens- und Sportpläne für 1 bis 7 Tage und, mit verbundenem Weighlos-Konto,
dein Ernährungstagebuch, deine Gewichtseinträge, deine laufenden Pläne und deine Angaben. Mit dem Konto kann der
Assistent auch Einträge hinzufügen, ändern und löschen, und wo etwas Vorhandenes geändert wird, erst nach einer Frage
(siehe [Mit verbundenem Konto](#mit-verbundenem-konto)).

| | |
| --- | --- |
| Adresse | `https://api.weighlos.com/mcp` |
| Transport | Streamable HTTP, ohne Sitzung, Antworten als JSON |
| Protokollfassungen | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| Sprachen | 13 Sprachen: `language` auf `de`, `en`, `fr`, `es`, `it`, `nl`, `pl`, `pt`, `sv`, `da`, `fi`, `nb` oder `cs`; andere Sprachen bekommen Englisch |
| Einheiten | Eingaben metrisch (kg, cm, g); `log_weight` nimmt auch lb und st, `log_water` l, ml und fl_oz, `change_diary` die Einheiten des Eintrags |

Die Werte sind Schätzungen für gesunde Erwachsene. Weighlos ist kein Medizinprodukt. Die App stellt keine Diagnosen und behandelt keine Krankheiten.

Dieses Repository enthält die Dokumentation, die Schemas der Werkzeuge und Beispielgespräche. Code des Servers enthält
es nicht.

## Werkzeuge

| Werkzeug | Was es macht | Konto |
| --- | --- | --- |
| [`lookup_food`](tools/lookup_food.json) | Kalorien, Eiweiß, Kohlenhydrate und Fett eines Lebensmittels oder Produkts aus dem Weighlos-Katalog: je 100 g (Getränke je 100 ml), je Portion und für eine genannte Menge | nein |
| [`estimate_meal`](tools/estimate_meal.json) | KI-Schätzung einer beschriebenen Mahlzeit wie im Tagebuch der App, mit Summe und den geschätzten Bestandteilen | nein |
| [`calorie_target`](tools/calorie_target.json) | Grundumsatz, Tagesbedarf, BMI und Tagesziel innerhalb der Gesundheitsgrenzen der App | nein |
| [`sample_plan`](tools/sample_plan.json) | Vorschau eines Plans bis zum Zielgewicht: bis zu drei Phasen mit Tagesziel und Wochenzielen und das voraussichtliche Datum; Weighlos hebt höchstens einen Namen und eine kurze Beschreibung auf | nein |
| [`meal_plan`](tools/meal_plan.json) | Essensplan für 1 bis 7 Tage mit Gerichten aus dem Weighlos-Katalog, je Gericht Kalorien, Eiweiß, Kochzeit und Zutaten, auf Wunsch mit Namen und kurzer Beschreibung | nein |
| [`workout_plan`](tools/workout_plan.json) | Sportplan für 1 bis 7 Tage mit Übungen aus dem Weighlos-Katalog, mit Sätzen, Wiederholungen oder Sekunden und Pausen; den Plan und seine Trainingstage benennt die Weighlos-KI | nein |
| [`log_food`](tools/log_food.json) | Trägt Essen und Getränke aus einer Beschreibung ins Tagebuch ein, geschätzt von der Weighlos-KI | **ja** |
| [`log_weight`](tools/log_weight.json) | Trägt ein Gewicht für einen Tag ein, der noch keins hat | **ja** |
| [`today_summary`](tools/today_summary.json) | Liest einen Tag: gegessen und übrig, Nährwerte, Wasser, Bewegung, das Gewicht des Tages und die Einträge mit Nummer und Uhrzeit | **ja** |
| [`week_progress`](tools/week_progress.json) | Liest die letzten 7 Tage: eingetragene Tage, Tage im Kalorienziel, Schnitt und Gewichtseinträge | **ja** |
| [`current_plan`](tools/current_plan.json) | Liest den aktuellen Plan: Phase und Woche, Tagesziel, Ziele dieser Woche und Zielgewicht mit voraussichtlichem Datum | **ja** |
| [`save_plan`](tools/save_plan.json) | Trägt einen Essens-, Sport- oder Abnehmplan, den Weighlos in einem Chat gemacht hat, ins Konto ein; einen laufenden Plan derselben Art ersetzt es erst nach einem Ja | **ja** |
| [`read_plan`](tools/read_plan.json) | Liest den laufenden Essens- oder Sportplan: eine Planwoche mit Gerichten und kcal oder Übungen mit Sätzen, Wiederholungen, Zeiten und Gewichten, feste Termine und was abgehakt ist | **ja** |
| [`change_plan`](tools/change_plan.json) | Ändert den laufenden Essens- oder Sportplan: Gerichte und Übungen tauschen, dazunehmen und herausnehmen, Werte einer Übung setzen, den Sportplan leichter oder schwerer machen; fragt erst, speichert nach einem Ja | **ja** |
| [`set_fixed_activity`](tools/set_fixed_activity.json) | Trägt einen wöchentlichen festen Termin wie einen Tanzkurs ein, ändert oder entfernt ihn; er steht dann im Sportplan. Eintragen speichert sofort, alles andere fragt erst | **ja** |
| [`log_water`](tools/log_water.json) | Trägt Wasser von heute ein und nennt die neue Tagessumme | **ja** |
| [`change_diary`](tools/change_diary.json) | Berichtigt oder löscht einen Essenseintrag oder ein Gewicht oder setzt die Wassermenge von heute neu; fragt erst | **ja** |
| [`log_workout`](tools/log_workout.json) | Hakt die Einheit des laufenden Sportplans ab, mit Sätzen, Wiederholungen und Gewichten, wenn sie genannt sind, oder trägt einen anderen Sport ein | **ja** |
| [`change_workout_log`](tools/change_workout_log.json) | Berichtigt oder löscht eingetragenes Training und Sport-Einträge und zeigt, was an einem Tag eingetragen ist; fragt erst | **ja** |
| [`read_profile`](tools/read_profile.json) | Liest Tagesziel, Ernährungsform, Allergien, Abneigungen und verletzte Körperstellen | **ja** |
| [`change_profile`](tools/change_profile.json) | Ändert diese Angaben; eine neue Allergie, Abneigung oder verletzte Stelle speichert sofort, alles andere fragt erst | **ja** |
| [`read_own_items`](tools/read_own_items.json) | Liest die eigenen Übungen und die gespeicherten eigenen Gerichte | **ja** |
| [`save_own_item`](tools/save_own_item.json) | Legt eine eigene Übung oder ein eigenes Gericht an; eine eigene Übung ändern oder löschen fragt erst, eigene Gerichte lassen sich hier nur anlegen | **ja** |

Unter einem Plan von `meal_plan`, `workout_plan` oder `sample_plan` öffnet der Link „In Weighlos übernehmen“ den Plan in
der App, oder auf unserer Website, wenn die App nicht installiert ist. Antworten von `lookup_food`, `estimate_meal` und
`calorie_target` enden mit dem Link „In Weighlos weitermachen“ zu www.weighlos.app, auch wenn nichts gefunden wurde;
ebenso eine Plan-Anfrage, die ohne Plan endet. Ablehnungen aus Sicherheitsgründen (unter 18, Schwangerschaft oder
Stillzeit) und die Antworten der Werkzeuge mit Konto haben keinen Link.

Hinweis zu eigener Werbung: Ergebnisse von lookup_food, estimate_meal und calorie_target enden mit einem Link „In Weighlos weitermachen“ zu www.weighlos.app, und Pläne von meal_plan, workout_plan und sample_plan enden mit einem Link „In Weighlos übernehmen“, der den Plan in der Weighlos-App öffnet, oder auf unserer Website, wenn die App nicht installiert ist. Diese Links werben für unsere eigene App, die auch ein kostenpflichtiges Abo anbietet. Die Ergebnisse enthalten keine Affiliate-Links und keine Werbung Dritter.

### Namen der Pläne

`meal_plan` und `sample_plan` nehmen zwei freiwillige Angaben an, die der Assistent in der Sprache des Chats schreibt:
`plan_name` (bis 60 Zeichen) und `plan_description` (bis 200 Zeichen). Die Beschreibungen der Werkzeuge bitten ihn,
Wochentage, Gewichts- und Gesundheitsversprechen und persönliche Angaben wie Vornamen wegzulassen. Beim `workout_plan`
schreibt die Weighlos-KI den Namen, eine kurze Beschreibung und die Namen der Trainingstage.

Weighlos prüft diese Texte, bevor es sie nutzt. Es lässt einen Text weg, der einen Wochentag nennt, ein Gewicht oder
Zielgewicht zusammen mit einer Zeitangabe, eine Garantie, einen Vergleich mit Zahlen, eine Abnehmspritze oder ein
anderes Arzneimittel, ein Heilversprechen, eine Krankheit oder ein Versprechen gegen Schmerzen oder andere Beschwerden.
Der Plan kommt trotzdem, nur ohne diesen Text; statt eines weggelassenen Namens steht ein fester Name wie „Abnehmplan“.

Schickt der Assistent `plan_name` mit, ist die erste Zeile der Antwort der Name, und `structuredContent` enthält `name`
und, wenn sie die Prüfung besteht, `description`. Antworten von `workout_plan` beginnen immer mit dem Namen. Weighlos
hebt Name und Beschreibung mit dem Plan 30 Tage auf, beim `sample_plan` nur diese beiden Texte (siehe
[Pläne im Chat](#pläne-im-chat)). Die App zeigt sie, wenn der Plan in derselben Sprache geöffnet wird, und beim
Übernehmen werden sie Name und Beschreibung des Plans im Konto. Namen und Beschreibungen aus dem Chat gehen nie an die
Weighlos-KI.

### Die Schemas in `tools/`

Jede Datei ist ein Eintrag von `tools/list`, genau so, wie der Server ihn liefert: `name`, `title`, `description`,
`inputSchema`, `outputSchema`, `annotations` und `securitySchemes` (noch einmal unter `_meta`). Der Server prüft die
Typen der Angaben streng: Zahlen müssen JSON-Zahlen sein (`"35"` ist keine Zahl). Angaben, die nicht im Schema stehen,
übergeht er.

| Werkzeuge | `readOnlyHint` | `destructiveHint` | `idempotentHint` | `openWorldHint` | `securitySchemes` |
| --- | --- | --- | --- | --- | --- |
| `lookup_food`, `calorie_target` | true | false | true | false | `noauth` |
| `estimate_meal` | true | false | false | false | `noauth` |
| `sample_plan`, `meal_plan`, `workout_plan` | false | false | false | false | `noauth` |
| `log_food`, `log_water`, `log_workout` | false | false | false | false | `oauth2`, Scope `account` |
| `log_weight` | false | false | true | false | `oauth2`, Scope `account` |
| `today_summary`, `week_progress`, `current_plan`, `read_plan`, `read_profile`, `read_own_items` | true | false | true | false | `oauth2`, Scope `account` |
| `save_plan`, `change_plan`, `set_fixed_activity`, `change_diary`, `change_workout_log`, `change_profile`, `save_own_item` | false | true | true | false | `oauth2`, Scope `account` |

`meal_plan` und `workout_plan` lesen nicht nur, weil jeder Aufruf einen neuen anonymen Plan anlegt, `sample_plan`, weil
es zu seinem Link einen Namen und eine Beschreibung aufheben kann. Keines davon ändert oder löscht etwas. `log_food`,
`log_weight`, `log_water` und `log_workout` fügen nur hinzu und ändern oder löschen nie einen Eintrag. Die sieben
Werkzeuge mit `destructiveHint` true können ersetzen, ändern oder löschen, was schon im Konto steht (einen laufenden
Plan, einen Tagebucheintrag, ein Gewicht, eingetragenes Training, eine Angabe, eine eigene Übung); sie tun es nur nach
einer Frage, die vorher und nachher zeigt, und die Antwort darauf trägt eine `confirmation`, die der Assistent mit
denselben Angaben zurückschickt (siehe [Mit verbundenem Konto](#mit-verbundenem-konto)). `save_plan`,
`set_fixed_activity`, `change_profile` und `save_own_item` speichern außerdem sofort, was nur etwas hinzufügt.

## Verbinden

### Claude

1. Füge in Claude einen eigenen Konnektor hinzu. Die Menünamen ändern sich oft; die aktuellen Schritte beschreibt
   Anthropic in der
   [Anleitung zu eigenen Konnektoren](https://support.claude.com/de/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).
2. Name `Weighlos`, URL `https://api.weighlos.com/mcp`, genau so, ohne Schrägstrich am Ende.
3. Lass Client-ID und Secret für OAuth leer. Für die Werkzeuge mit Konto wähle bei der Anmeldung „Bei Bedarf anmelden“.
4. Schalte Weighlos im Chat über „+“ und „Konnektoren“ ein.

Claude stellt sich bei Weighlos mit seinem veröffentlichten Client-Dokument (CIMD) vor und braucht deshalb keine
Client-ID und kein Secret. Fragst du zum ersten Mal nach deinen eigenen Daten, zeigt Claude „Verbinden“: Das öffnet die
Anmeldung bei Weighlos, dann die Einwilligung, dann geht es zurück in den Chat.

**Claude Code:**

```bash
claude mcp add --transport http weighlos https://api.weighlos.com/mcp
```

Für die Werkzeuge mit Konto öffnet Claude Code die Anmeldung im Browser. Weil Claude Code an eine Adresse auf
`localhost` zurückleitet, steht auf der Einwilligungsseite ein Warnsatz dazu.

### ChatGPT

1. Öffne ChatGPT im Browser und dann „Plugins“. Wähle „+“ und „Benutzerdefinierten MCP-Server hinzufügen“.
2. Name `Weighlos`, URL `https://api.weighlos.com/mcp`. Ohne Konto wähle bei der Authentifizierung „Keine
   Authentifizierung“, für die Werkzeuge mit Konto „OAuth“ oder, wenn es angeboten wird, „Gemischt“.
3. Bestätige „Ich verstehe und möchte fortfahren“ und wähle „Als Plugin erstellen“.
4. Installiere das Plugin, starte einen neuen Chat, tippe `@` und wähle Weighlos.

Einen eigenen MCP-Server hinzufügen geht nur in ChatGPT im Browser, und die Menünamen können sich ändern. Mit welchen
Tarifen und mit welchem Zugriff das geht, beschreibt OpenAI in der
[Anleitung zum Entwicklermodus](https://help.openai.com/de-de/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta).
Mit nur lesendem Zugriff fehlen womöglich die Werkzeuge, die nicht nur lesen (`meal_plan`, `workout_plan`, `log_food`,
`log_weight` und die übrigen Werkzeuge mit Konto, die etwas eintragen, ändern oder löschen).

Hast du Weighlos schon ohne Anmeldung verbunden, entferne es einmal und füge es mit OAuth neu hinzu.

### Andere MCP-Programme

Jedes Programm mit dem Transport Streamable HTTP kann die Werkzeuge ohne Konto nutzen. Die Werkzeuge mit Konto brauchen
OAuth 2.1 (siehe [Anmeldung](#anmeldung)).

Zum Ausprobieren verbindet sich der offizielle MCP Inspector mit dem Transport „Streamable HTTP“ und der URL:

```bash
npx @modelcontextprotocol/inspector --cli https://api.weighlos.com/mcp --transport http --method tools/list
npx @modelcontextprotocol/inspector --cli https://api.weighlos.com/mcp --transport http --method tools/call --tool-name lookup_food --tool-args-json '{"food":"Croissant","language":"de"}'
```

## Anmeldung

Die Werkzeuge ohne Konto brauchen keine Anmeldung, kein OAuth und keine Cookies.

Die Werkzeuge mit Konto melden sich über OAuth 2.1 an, mit Weighlos als Autorisierungsserver:

| | |
| --- | --- |
| Issuer | `https://api.weighlos.com` |
| Geschützte Ressource | `https://api.weighlos.com/mcp` |
| Angaben zur Ressource | `https://api.weighlos.com/.well-known/oauth-protected-resource/mcp` (auch ohne `/mcp`) |
| Angaben zum Autorisierungsserver | `https://api.weighlos.com/.well-known/oauth-authorization-server` |
| Endpunkte | `/oauth/authorize`, `/oauth/token`, `/oauth/register`, `/oauth/revoke` |
| Grant Types | `authorization_code` mit PKCE (`S256`), `refresh_token` |
| Programme | öffentliche Clients ohne Secret (`token_endpoint_auth_methods_supported: ["none"]`) |
| Scope | `account` |
| Rückleit-Adressen | `https`-Adressen oder `http` auf `localhost`, `127.0.0.1` oder `[::1]` |

**Anmelden von Programmen.** Weighlos unterstützt Client-Dokumente (CIMD, `client_id_metadata_document_supported:
true`): Ein Programm nimmt die `https`-Adresse seines veröffentlichten Client-Dokuments als Client-ID. So stellen sich
Claude, Claude Code und ChatGPT vor. Andere Programme können sich auch dynamisch unter `/oauth/register` registrieren.

**Anmeldung und Einwilligung.** Die Autorisierung öffnet eine Seite von Weighlos. Du meldest dich mit E-Mail und Passwort
oder mit Google, Apple oder Facebook an und stimmst auf einer Einwilligungsseite zu. Die Seite nennt das Programm, was es
lesen darf (Ernährungstagebuch mit Kalorien und Nährwerten, Gewicht und Gewichtsverlauf, Kalorienziel, Wasser und
Bewegung mit den Sätzen, Wiederholungen und Gewichten deiner Einheiten, Abnehmplan, laufender Essens- und Sportplan mit
seinen festen Terminen, Ernährungsform, Allergien, Abneigungen, verletzte Körperstellen, eigene Übungen und Gerichte)
und was es eintragen, ändern und löschen darf (Essen, Getränke und Wasser im Tagebuch, Gewicht, Training und anderer
Sport, Pläne aus dem Chat, der laufende Essens- und Sportplan und die festen Termine, Kalorienziel, Ernährungsform,
Allergien, Abneigungen und verletzte Körperstellen, eigene Übungen und Gerichte), dass das Gesundheitsdaten sind und
dass die Daten an den Anbieter des Programms gehen, auch außerhalb der EU, wo nicht gewährleistet ist, dass sie so
geschützt sind wie in der EU. Die Seite verspricht nicht, dass vor jeder Änderung eine Frage kommt, weil manches sofort
gespeichert wird (siehe [Mit verbundenem Konto](#mit-verbundenem-konto)). Bei jeder neuen Verbindung fragt Weighlos
erneut. Dein Passwort gibst du nur auf der Seite von Weighlos
ein, nie im Chat.

**Schlüssel und Verbindungen.**

- Ein Zugangsschlüssel gilt 1 Stunde. Ein Refresh-Schlüssel gilt für einen Abruf; kommt ein verbrauchter noch einmal,
  endet die Verbindung.
- Eine Verbindung endet nach 90 Tagen ohne Nutzung, wenn das Programm seinen Schlüssel widerruft oder wenn dasselbe
  Programm dasselbe Konto neu verbindet.
- Verbindungen mit einer früheren Fassung des Einwilligungstexts haben alle Werkzeuge, auch die neueren, ohne neu
  zuzustimmen oder sich abzumelden. Der Server liest die gespeicherte Fassung des Texts bei einem Aufruf nicht.
- Schlüssel liegen nur als Hash vor und werden gelöscht, wenn die Verbindung endet.
- Ein Werkzeug mit Konto ohne gültigen Schlüssel antwortet mit einer Anmelde-Aufforderung (HTTP 401 mit
  `WWW-Authenticate`) oder mit einem Werkzeugfehler, auf den das Programm seinen eigenen Knopf zum Verbinden zeigt.

**Trennen** in der Weighlos-App unter Einstellungen › Verbundene KI-Assistenten. Das gilt sofort: Der nächste Aufruf des
Programms bekommt HTTP 401, und es muss sich neu anmelden und neu zustimmen. Wer sein Weighlos-Konto löscht, beendet alle
Verbindungen.

## Datenschutz

Der vollständige Text steht in der Datenschutzerklärung:
[KI-Assistenten wie ChatGPT und Claude (MCP)](https://www.weighlos.app/datenschutz#ki-assistenten) (Deutsch) und
[AI Assistants such as ChatGPT and Claude (MCP)](https://www.weighlos.app/privacy-policy#ai-assistants) (Englisch).

### Ohne Konto

- Kein Konto, keine Anmeldung, keine Cookies.
- Für ein Kalorienziel oder eine Planvorschau schickt der Assistent die Angaben, die du ihm gibst. Weighlos nutzt sie
  nur, um die Antwort zu berechnen.
- Weighlos speichert und protokolliert keine Frage, keinen Essens-Text und keine Körperangabe. Störungen werden nur mit
  dem Namen des Werkzeugs und des Fehlers erfasst.
- Der Server speichert nur Tageszahlen: wie oft jedes Werkzeug an einem Tag genutzt wurde, je Plattform (ChatGPT, Claude
  oder andere). Sie werden nach 183 Tagen gelöscht.
- Die IP-Adresse dient nur der Begrenzung der Anfragen und wird höchstens 2 Minuten vorgehalten. Wie jeder Webserver
  schreibt der Server von api.weighlos.com (Google Cloud, Rechenzentrum Frankfurt) jede Anfrage in ein
  Zugriffsprotokoll, mit IP-Adresse, Zeitpunkt, aufgerufener Adresse und User-Agent; das Protokoll wird nach einer
  begrenzten Zeit automatisch gelöscht.
- Bei `estimate_meal` schickt Weighlos den Text der Mahlzeit an den KI-Dienst, den auch die App für Schätzungen nutzt,
  standardmäßig Anthropic. Eine Nutzerkennung wird dabei nicht übermittelt. Grundlage für eine Übermittlung in die USA
  sind die Standardvertragsklauseln der EU-Kommission.
- ChatGPT (OpenAI) und Claude (Anthropic) verarbeiten das Gespräch in eigener Verantwortung und nach ihren eigenen
  Bedingungen.
- Der Link „In Weighlos weitermachen“ enthält nur Plattform, Kanal, Kampagne und Werkzeug (UTM-Parameter).

### Mit verbundenem Konto

- Fragst du im Chat nach deinen Daten oder trägst du dort etwas ein, gehen sie an den Anbieter des Programms: bei
  ChatGPT an OpenAI, bei Claude an Anthropic, bei einem anderen Programm an dessen Anbieter. Der Anbieter verarbeitet sie
  in eigener Verantwortung und nach seinen eigenen Bedingungen, auch in den USA. Diese Übermittlung wählst du, wenn du
  auf der Einwilligungsseite zustimmst. Außerhalb der EU ist nicht gewährleistet, dass deine Daten so geschützt sind wie
  in der EU.
- Trägst du Essen ein, schätzt die Weighlos-KI es aus deinem Text. Der Text geht wie in der App an den KI-Dienst, den die
  App für Schätzungen nutzt, standardmäßig Anthropic: ohne deinen Namen, aber mit einer pseudonymen Kennung deines Kontos
  (einem Hash der Nutzer-ID mit geheimem Schlüssel). Dasselbe gilt für Name und Zutaten eines eigenen Gerichts, das
  `save_own_item` ohne Kalorien je Portion anlegt. Grundlage für eine Übermittlung in die USA sind die
  Standardvertragsklauseln der EU-Kommission. Fragt Weighlos vor dem Eintragen nach, liegt die vorläufige Schätzung mit
  deinem Text höchstens 30 Minuten auf dem Server. Eigene Übungen, Wasser, Training und Angaben gehen an keinen
  KI-Dienst von Weighlos.
- Was der Assistent **liest**: die Einträge deines Tagebuchs für einen Tag mit Nummern und Uhrzeiten, deine
  Gewichtseinträge, Kalorienziel, Wasser, Bewegung, deinen Abnehmplan und deinen laufenden Essens- und Sportplan mit
  Gerichten, Übungen, festen Terminen und dem, was abgehakt ist, die Sätze, Wiederholungen, Zeiten und Gewichte von
  eingetragenem Training, dein Tagesziel, deine Ernährungsform, Allergien, Abneigungen und verletzten Körperstellen und
  deine eigenen Übungen und Gerichte. Von festen Terminen aus deinem Kalender sieht er nur Wochentag, Uhrzeit und Dauer,
  nie den Titel. Schwangerschaft, Essstörungen, Krankheiten und was sich der Trainer über dich gemerkt hat, sieht er nie,
  und `read_profile` zeigt kein Alter und keine Größe.
- Was der Assistent **schreibt**: Essen und Getränke, ein Gewicht für einen Tag ohne Gewicht, Wasser von heute, Training
  und anderen Sport, Pläne aus dem Chat, feste Termine, neue Allergien, Abneigungen und verletzte Körperstellen und
  eigene Übungen und Gerichte. Das wird sofort gespeichert, wie ein Eintrag aus der App.
- Was der Assistent **ändert und löscht**: Tagebucheinträge, Gewichte, die Wassermenge von heute, eingetragenes Training
  und Sport-Einträge, den laufenden Essens- und Sportplan, feste Termine, einen laufenden Plan derselben Art, den
  `save_plan` ersetzt, das Tagesziel, die Ernährungsform und ihre Schwerpunkte, entfernte Allergien, Abneigungen und
  verletzte Körperstellen und eigene Übungen (eine gelöschte eigene Übung verschwindet aus allen Plänen und nimmt ihre
  eingetragenen Ergebnisse mit; Sport-Einträge bleiben). Eigene Gerichte lassen sich nur in der App ändern und löschen.
  Gelöschtes ist weg, wie in der App.
- **Bestätigung.** Bei allem, was etwas Vorhandenes ändert, ersetzt oder löscht, und beim Tagesziel und der
  Ernährungsform speichert der erste Aufruf nichts. Die Antwort enthält eine Frage, die vorher und nachher zeigt, und
  eine `confirmation`; der Assistent muss dir die Frage zeigen und ruft erst nach deinem Ja noch einmal mit der
  Bestätigung auf. Weighlos kann nicht prüfen, ob du Ja gesagt hast: Das weiß nur das Chat-Programm. Der zweite Aufruf
  speichert nur, wenn die Frage noch zu Konto, Tag und Inhalt passt.
- Was über die Verbindung eingetragen oder geändert wird, speichert Weighlos in deinem Konto wie einen Eintrag aus der
  App. Es bleibt auch nach dem Trennen in deinem Tagebuch; ändern oder löschen kannst du es in der App.
- Zu jeder Verbindung hebt Weighlos einen Nachweis deiner Einwilligung auf (Programm, Client-ID, Plattform,
  Rückleit-Adresse, Zeitpunkt der Zustimmung, Fassung und Sprache des Texts, Beginn, letzte Nutzung, Ende und Grund), bis
  das Konto gelöscht wird.
- Die Anmeldeseite setzt ein technisch nötiges Cookie für höchstens 30 Minuten und keine Mess- oder Werbe-Cookies. Für
  die Knöpfe von Google, Apple und Facebook lädt sie das Firebase-Skript von Google.
- Passwörter, Schlüssel, Essens-Texte und Körperwerte stehen in keinem Protokoll. Anmeldungen, Zustimmungen und Abfragen
  mit Konto zählt der Server nur als Tageszahlen je Plattform, ohne Bezug zum Konto, und löscht sie nach 183 Tagen.

### Pläne im Chat

Der vollständige Text steht im Abschnitt
[Pläne im Chat](https://www.weighlos.app/datenschutz#ki-assistenten-plaene) der Datenschutzerklärung.

- `meal_plan`, `workout_plan` und `sample_plan` brauchen kein Konto und nutzen keine Daten aus dem Konto, auch nicht mit
  verbundenem Konto. Mit einem Konto fügt die Antwort nur einen Satz hinzu, dass der Assistent den Plan ins Konto
  eintragen kann (`save_hint`).
- `save_plan` nimmt den Link oder den Code eines solchen Plans und trägt ihn wie die App in dein Konto ein; dafür
  bleibt nichts Neues auf dem Server. Ein Plan, den der Assistent selbst im Chat geschrieben hat, lässt sich nicht
  eintragen.
- Einen Essens- oder Sportplan hebt Weighlos 30 Tage auf, damit der Link ihn zeigen kann: den Plan selbst mit seinem
  Namen und seiner kurzen Beschreibung, falls er welche hat, seine Art, das Programm, die Sprache, die Zahl der Tage, den
  Tag, an dem er entstand, und den letzten Tag des Links. Nicht aufgehoben werden dein Name, dein Konto, deine
  IP-Adresse, User-Agent, Uhrzeit, Alter, Größe, Gewicht, Geschlecht, Allergien, Abneigungen, verletzte Stellen und
  Küchen. Den Code im Link speichert Weighlos nur als Hash.
- Beim Plan bis zum Zielgewicht hebt Weighlos nur seinen Namen und seine kurze Beschreibung auf, falls er welche hat,
  dazu das Programm, die Sprache, den Tag, an dem er entstand, und den letzten Tag des Links. Zielgewicht und Tempo
  stehen verschlüsselt im Link. Nach den 30 Tagen löscht Weighlos Namen und Beschreibung.
- Wer den Link hat, sieht den Plan und kann ihn in das eigene Konto übernehmen. Der Link gilt 30 Tage.
- Für einen Essens- oder Sportplan schickt Weighlos deine Wünsche (etwa Kalorien, Ernährungsform, Allergien, Abneigungen,
  Level, Geräte, verletzte Stellen) an den KI-Dienst, den auch die App für Pläne nutzt, standardmäßig Anthropic. Name,
  Nutzerkennung, Alter, Größe, Gewicht und Geschlecht werden dabei nicht übermittelt. Grundlage für eine Übermittlung in
  die USA sind die Standardvertragsklauseln der EU-Kommission. Den Plan bis zum Zielgewicht rechnet Weighlos ohne KI aus.
- Öffnet dein Gerät den Link nicht direkt in der App, läuft er über den Link-Dienst Dub (weighlos.link), der Daten auch
  in den USA verarbeitet. Was hinter dem `#` steht, also den Code, schickt kein Browser an Dub oder an eine Website. Nur
  wenn du auf www.weighlos.app/plan auf Google Play tippst, geht der Code an Google Play, und Google Play gibt ihn nach
  der Installation an die App weiter.

## Grenzen

- Weighlos richtet sich an Erwachsene ab 18 Jahren. `calorie_target` und die Planfunktionen geben Jüngeren keine Zahlen
  und keinen Plan, ebenso wenig in Schwangerschaft und Stillzeit. Bei einem BMI unterhalb von 18,5 gibt es kein Ziel und
  keinen Plan mit dem Ziel `lose`.
- Tagesziele liegen nie unter 800 kcal, nie unter dem Grundumsatz und nie mehr als 2.200 kcal unter dem geschätzten
  Tagesbedarf.
- Tempo: Ohne Wunsch rechnen `calorie_target` und `sample_plan`, und `meal_plan`, wenn es die Kalorien selbst
  ausrechnet, mit 0,5 kg Abnahme pro Woche. Ein Wunsch zählt bis 2 kg pro Woche; ein schnellerer wird auf 2 kg begrenzt,
  und die Antwort sagt es. Beim Zunehmen liegt die Grenze bei 0,5 kg pro Woche.
- `meal_plan`: kein Tag unter 800 kcal; mit Größe und Gewicht auch nicht unter dem Grundumsatz und nicht mehr als
  2.200 kcal unter dem Tagesbedarf. Ein niedrigerer Wunsch wird angehoben, und die Antwort sagt es. Höchstens 5.000 kcal
  am Tag. Nennt man nur die Kalorien, lassen sich BMI und Grundumsatz nicht prüfen.
- Ab einem BMI von 35 sagen die Antworten zum Abnehmen dazu, dass eine ärztliche Begleitung sinnvoll ist.
- Textlänge: `lookup_food` bis 100 Zeichen, `estimate_meal` bis 300, `log_food` bis 500.
- `estimate_meal` hat ein Tagesbudget an KI-Schätzungen für alle zusammen. Ist es aufgebraucht, kommen die Werte aus dem
  Weighlos-Katalog, und die Summe ist nur grob.
- `meal_plan` und `workout_plan`: 1 bis 7 Tage, die Antwort kommt innerhalb von 45 Sekunden, und pro Tag gibt es für
  alle zusammen eine begrenzte Zahl an KI-Plänen. Jeder Aufruf macht einen neuen Plan. Keto und Paleo plant Weighlos
  womöglich nur in der App.
- Werkzeuge mit Konto: Essen, Gewicht, Training und anderer Sport gehen für heute und die 6 Tage davor, Wasser nur für
  heute. `log_food`, `log_weight`, `log_water` und `log_workout` fügen nur hinzu und ändern oder löschen nie etwas.
  `log_weight` ersetzt nie ein Gewicht und speichert ein Gewicht weit weg vom letzten nur nach Bestätigung. Dasselbe
  Essen, dieselbe Menge Wasser oder derselbe Sport innerhalb von 2 Minuten kommt nur auf Wunsch ein zweites Mal hinein.
  `log_food` zählt zum KI-Kontingent des Kontos und stellt vor dem Eintragen womöglich bis zu drei Rückfragen;
  `save_own_item` zählt dazu, wenn es ein eigenes Gericht schätzt.
- Ändern und Löschen: `change_plan`, `set_fixed_activity` (außer Eintragen), `change_diary`, `change_workout_log`,
  `save_own_item` (Ändern und Löschen einer Übung) und `change_profile` (außer dem Hinzufügen einer Allergie, Abneigung
  oder verletzten Stelle) fragen erst und speichern nur mit der `confirmation`. Ein Aufruf von `change_plan` nimmt bis zu
  20 Änderungen, `change_diary` einen Eintrag.
- Je Konto höchstens 10 feste Termine, 30 Allergien und 30 Abneigungen. `log_water` nimmt 50 ml bis 5 l je Aufruf.
  `read_own_items` zeigt höchstens 20 je Art.
- Beim Tagesziel in `change_profile` und bei den Änderungen von `change_plan` gelten die Gesundheitsgrenzen der App.
  Passt etwas nicht zu den Angaben im Konto, sagt die Antwort das, ohne den Grund zu nennen (eine Verletzung, eine
  Krankheit, eine Allergie).
- Anfragen sind je IP-Adresse und, bei den Werkzeugen mit Konto, je Konto begrenzt. Darüber antwortet der Server mit
  „zu viele Anfragen“.

## Beispiele

Die Beispielgespräche sind auf Englisch, eines davon auf Deutsch:

- [Nährwerte und Schätzungen von Mahlzeiten](examples/nutrition-facts-and-meal-estimates.md) (`lookup_food`, `estimate_meal`)
- [Kalorienziel und Planvorschau](examples/calorie-goal-and-plan-preview.md) (`calorie_target`, `sample_plan`)
- [Essens- und Sportpläne](examples/meal-and-workout-plans.md) (`meal_plan`, `workout_plan`)
- [Dein Konto im Chat](examples/account.md) (`log_food`, `log_weight`, `today_summary`, `week_progress`, `current_plan`)
- [Dein Konto im Chat ändern](examples/account-changes.md) (`save_plan`, `read_plan`, `change_plan`, `set_fixed_activity`, `log_water`, `change_diary`, `log_workout`, `change_workout_log`, `read_profile`, `change_profile`, `read_own_items`, `save_own_item`)

## Kontakt

Fragen zu Weighlos und zu diesem Server: [info@weighlos.com](mailto:info@weighlos.com). Kontaktangaben:
[www.weighlos.app/impressum](https://www.weighlos.app/impressum).

Mehr zu Weighlos in ChatGPT und Claude: [www.weighlos.app/ki-assistenten](https://www.weighlos.app/ki-assistenten).

## Über dieses Repository

Dieses Repository gehört MakeNative. Die App Weighlos und der Weighlos-MCP-Server gehören Weighlos
(Weighlos UG (haftungsbeschränkt)).

Dokumentation, Beispiele und Schemas in diesem Repository stehen unter der Lizenz
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de) ([LICENSE](LICENSE)).

[`server.json`](server.json) beschreibt den Server im Format der offiziellen MCP-Registry.
