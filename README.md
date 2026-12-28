# OPERATION THOR – bildeguider V16-tillegg

Dette er et tillegg til eksisterende THOR-app, ikke en erstatning for appen. Filen `thor-guides.js` inneholder 60 engelske øvelsesnavn, norske beskrivelser, og originale SVG-tegninger for alle 60 øvelser. Illustrasjonene er **skjematiske**, ikke fotografier eller profesjonell teknikkvurdering.

## Installering på den eksisterende GitHub Pages-appen

1. Eksporter treningsloggen fra den eksisterende THOR-appen først. Behold sikkerhetskopien.
2. Behold ALLE filene fra den eksisterende V16. Ikke slett, reset eller erstatt `index.html` med en ny app.
3. Last opp `thor-guides.js` til samme mappe som den eksisterende `index.html`.
4. Åpne din nåværende `index.html` og legg følgende linje rett før `</body>`:

   `<script src="./thor-guides.js" defer></script>`

5. Commit begge endringene på GitHub. Etter GitHub Pages-publisering: oppdater siden i nettleseren. Hvis PWA har en cache som ikke slipper gjennom den nye JS-filen, må service-workerens *precache-liste* oppdateres på en måte som passer den aktuelle V16-koden (vanligvis legg til `./thor-guides.js` og bump cache-versjon). **Ikke slett nettleserdata eller avinstaller appen.**
6. Klikk på det lille `ⓘ` som settes inn etter et gjenkjent øvelsesnavn. Tegning med start-/sluttposisjon og norsk veiledning vises inne i appen, også offline så lenge JS-filen er cachet.

Hvis appen bruker andre øvelsesnavn enn de som står i biblioteket, blir de ikke automatisk annotert. Du kan da åpne guiden eksplisitt via `THOR_GUIDES.open('Barbell Bench Press')` i eksisterende kode, eller legge inn alias til den aktuelle øvelsen. Ikke finn på et bilde som viser feil øvelse.

## Viktig om historikk

Tillegget **leser eller skriver ikke** `localStorage`, IndexedDB, cookies eller registrerte løft. Det oppretter kun et visuelt modalvindu og små `ⓘ`-knapper. Dermed er dette et risikobegrenset tillegg, men siden V16-kildekoden ikke var tilgjengelig her, er kompatibilitet med akkurat din V16-layout og eksisterende service worker ennå ikke verifisert.

## Kilde og illustrasjoner

Samtlige SVG-tegninger i `thor-guides.js` er originalt generert for dette tillegget. Ingen bilder kopieres fra Muscle & Strength, Muscle & Fitness eller free-exercise-db. Anatomien og bevegelsesbanene er forenklet for visuell orientering; følg beskrivelsene og en kvalifisert trener ved teknisk tvil.
