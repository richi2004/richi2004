# StudyOS – Demo & Präsentation (ToDo)

> Notiz für später: Das hier will ich auf jeden Fall noch umsetzen.

## Ziel
Besucher sollen StudyOS **ohne Anmeldung ausprobieren** können und in wenigen
Sekunden verstehen, was es kann. Überzeugen durch *Zeigen*, nicht durch Auflisten.

## To-Do-Liste

- [ ] **Feature-Highlights** prominent darstellen (README + ggf. Landingpage)
  - [ ] Pro Highlight: kurzer Satz + 1 Screenshot
  - [ ] GIF/Screencast (15–20 Sek.): Login → Dashboard → eine Kernaktion
- [ ] **„Live ausprobieren“-Button** ganz oben + am Ende der Seite
  - [ ] Führt direkt in die Demo (Demo-/Gast-Login, keine Registrierung nötig)
- [ ] **Demo mit Beispieldaten füttern** (Persona „Lena“, siehe `demo/seed-data.json`)
  - [ ] Daten so, als wäre die App seit Wochen in Benutzung (nicht leer!)
  - [ ] Termine/Deadlines liegen relativ zu „heute“, damit sie aktuell wirken
- [ ] **Demo-Banner** oben: „Du nutzt die Demo – Daten werden täglich
      zurückgesetzt. → Eigenen Account erstellen“ (mit Call-to-Action)
- [ ] **Import-Funktion** bauen, die `demo/seed-data.json` einlesen kann
- [ ] **Auto-Reset** der Demo-Daten (nächtlicher Cron-Job)
- [ ] Optional: kleine geführte Tour / Tooltips beim ersten Login

## Hosting-Ideen (Free-Tier möglich)
- Frontend: Vercel / Netlify
- Backend: Render / Railway / Fly.io
- DB: Supabase / Neon
- Eigene Subdomain z. B. `demo.studyos.<tld>` (wirkt seriöser als *.vercel.app)

## Stärken, die die Demo betonen soll
> (Hier später die echten Kern-Features von StudyOS eintragen)
1. Alles an einem Ort – Stundenplan, Notizen & Aufgaben verknüpft
2. …
3. …
