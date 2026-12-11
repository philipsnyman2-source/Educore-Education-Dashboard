# EduCore Education Dashboard — V1.2

Afrikaanse onderwys- en skoolbestuur-dashboard-prototipe.

## Begin
Open `index.html` in 'n moderne webblaaier. Geen bouproses of afhanklikhede is vir die prototipe nodig nie.

## Funksies in V1.2
- Dashboard met kernstatistieke en aktiwiteitslog.
- Leerder- en klas-/registergroepregistrasie.
- Assesseringbou en individuele puntinskrywings.
- Simboolskaal 1–7 en outomatiese lyngrafiek van simboolverspreiding.
- Prestasie per assessering en vraag-/afdelingdiagnostiek.
- Data-gegenereerde SPIP-konsep met voorgestelde ingrypings.
- Jaarprogram met lys- en maandgroeperingsaansig.
- Lesrooster en afwesigheid-/plaasvervangerregister.
- Skoolprofiel en logo-oplaai.
- A4-drukuitleg via die blaaier se drukvenster.
- Outo-stoor in plaaslike blaaierberging.
- JSON-rugsteun en herstel.

## Belangrike beperkings
Hierdie is 'n front-end-prototipe. Data bly in die huidige blaaier se `localStorage`; dit is nie 'n gedeelde multi-gebruiker databasis nie. Gebruikersaanmelding, rolgebaseerde toegang, veilige bedienerberging, derdeparty-API-koppeling en grootmaat CSV/XLSX invoer vereis 'n backend. Moenie produksie-API-sleutels in die blaaier stoor nie. SPIP-uitsette is konsepte wat deur die skool se professionele span nagegaan moet word.

## Voorgestelde produksie-argitektuur
React + TypeScript + Vite; PostgreSQL/Supabase met rolgebaseerde sekuriteit; bedienerkant API-integrasies; outomatiese toetsing van kernwerkvloeie en A4-drukuitsette.
