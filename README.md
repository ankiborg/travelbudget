# Resebudget

PWA för att följa reseutgifter mot budget. Byggd för Annika & Jamie inför
Italien/Schweiz 20–30 juli 2026. Manuell inmatning på under fem sekunder:
välj kategori → tryck snabbelopp → Spara. Funkar helt offline — utgifter
köas i telefonen och synkas när nätet kommer tillbaka.

## Deploy till Railway

1. I Railway: **New → Database → PostgreSQL** (en egen databas för
   resebudgeten).
2. **New → GitHub Repo** → välj `ankiborg/travelbudget`.
3. På tjänsten under **Variables**:
   - `DATABASE_URL` → referens till Postgres-tjänsten
     (`${{Postgres.DATABASE_URL}}`)
   - `APP_PIN` → er hemliga PIN-kod, t.ex. `4711`
4. Deploya. `npm start` kör `prisma migrate deploy` + seed automatiskt, så
   resan och kategorierna finns direkt.
5. Öppna URL:en på mobilen, logga in med PIN, välj vem du är, och lägg till
   på hemskärmen ("Lägg till på startskärmen") så blir det en riktig app.

## Köra lokalt (Windows 11 / PowerShell)

```powershell
npm install
Copy-Item .env.example .env   # fyll i DATABASE_URL + APP_PIN
npx prisma migrate deploy; npm run seed
npm run dev
```

Tester: `npx vitest run`

## Bra att veta

- **Kurser** är låsta per utgift. Ändras kursen i inställningarna påverkas
  bara nya utgifter.
- **Offline**: utgifter sparas i telefonens IndexedDB och synkas via en
  outbox-kö (idempotent på `clientId` — inga dubbletter även om samma post
  skickas flera gånger). "N väntar på synk" visas uppe till vänster tills
  allt är framme.
- **Payer** byts i inställningarna eller direkt i inmatningsvyn (Annika/Jamie-
  knappen) — ingen ny inloggning behövs.
- **Ta bort kategori** med utgifter: appen erbjuder att flytta utgifterna
  till Övrigt först.
- Efter en ny deploy kan en gammal service worker visa en inaktuell version —
  stäng appen helt och öppna igen, eller "Rensa webbplatsdata" om det strular.
