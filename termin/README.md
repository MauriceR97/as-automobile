# Online-Terminbuchung (Kundenseite) – eigenständiges Hosting

Statische Seite (reines HTML/JS, kein Build) für die Probefahrt-/Beratungsbuchung eines Mandanten.
Sie spricht ausschließlich die Edge Function `termin-buchung` an; der Token im Link (`?t=…`) ist die
einzige Autorisierung. Branding, Fahrzeug und freie Zeiten kommen aus dem CRM.

## Veröffentlichen (Vercel)
1. Neues Vercel-Projekt aus diesem GitHub-Repo, **Root Directory: `buchung`**, Framework „Other“, kein Build-Befehl.
2. Domain des Mandanten zuweisen (z. B. `termin.as-automobile.de`, DNS-CNAME auf Vercel).
3. Im CRM: Einstellungen → Stammdaten → **Buchungsseite URL** = `https://termin.as-automobile.de`
   (nur bei Autohaus-Mandanten sichtbar). Ab dann baut das CRM alle Buchungslinks auf diese Domain:
   `https://termin.as-automobile.de/?t=<token>`.
4. Bleibt das Feld leer, läuft die Buchung über die Seite im CRM (`takeoff-crm.de/<slug>?buchung=<token>`).

Die Seite ist mandantenneutral – ein Deployment kann für mehrere Mandanten genutzt werden (jeder bekommt
seine eigene Domain auf dasselbe Projekt oder ein eigenes Projekt).

## Technik
- `SB_URL` in `index.html` zeigt auf das Produktiv-Projekt; für Staging-Tests den Wert umstellen.
- Keine Cookies, kein Tracking, `noindex`.
- Fehlerzustände: ungültiger/abgelaufener Link, bereits gebucht, Buchung inaktiv, keine freien Zeiten,
  Slot gerade vergeben (Uhrzeiten werden neu geladen), Rate-Limit.
