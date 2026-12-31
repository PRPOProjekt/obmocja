# obmocja
 
Shrani lik, ki ga uporabnik nariše na zemljevidu, poišče naslove v njem in si zapomni uporabnikov izbor.
 
Del projekta **Naslovi z zemljevida v Google Sheets** pri predmetu PRPO 2026/27.

> **Stanje (31. 12. 2026):** storitev je v pripravi, kode še ni. API, pravila in zgradba spodaj opisujejo načrtovano delovanje.
 
## Storitve in lastništvo
 
| Storitev | Kaj dela | Vrata | Lastnik |
|---|---|---|---|
| `naslovi` | uvozi register naslovov, vrne hiše in bloke v pravokotniku | 8081 | Gašper |
| **`obmocja`** | shrani lik, poišče naslove v njem, hrani izbor | 8082 | Nejc |
| `prikljucki` | za stavbo pove, kaj ponujajo Telemach in drugi operaterji | 8083 | Nejc |
| `izvozi` | iz izbranih naslovov naredi vrstice in Google tabelo | 8084 | Gašper |
 
Vsak PR pregleda in odobri drugi član ekipe.
 
## API
 
| Operacija | Odgovor |
|---|---|
| `POST /v1/obmocja` | shrani lik in poišče naslove: 201 z glavo `Location` |
| `GET /v1/obmocja` | shranjena območja |
| `GET /v1/obmocja/{id}` | eno območje |
| `GET /v1/obmocja/{id}/naslovi` | naslovi v območju s tehnologijo in izborom |
| `PATCH /v1/obmocja/{id}/naslovi/{naslovId}` | odstrani naslov iz izbora ali ga vrne |
| `DELETE /v1/obmocja/{id}` | 204 |
 
Napake so v obliki `application/problem+json` (RFC 9457). Neveljaven vnos vrne 422 z vsemi napakami v polju `errors`, neobstoječe območje ali naslov pa 404.
 
## Pravila
 
- Lik je krog (polmer 1–2000 m) ali poligon (3–200 točk); pravokotnik je poligon s štirimi točkami. Območje ima največ 4 km² in 5.000 naslovov, sicer 422.
- Storitev okrog lika izračuna pravokotnik, iz `naslovi` prebere vse strani in obdrži samo točke v liku. Za krog uporabi formulo haversine, za poligon ray casting.
- Če `prikljucki` ne odgovori, območje vseeno nastane, tehnologija pa je `null`.
- Če `naslovi` ne odgovori, storitev vrne 503.
- Klici drugih storitev so vedno pred transakcijo, nikoli v njej.
 
## Build in test
 
Koda še ni dodana. Ko bo ogrodje v `main`, bo veljalo:
 
```bash
./mvnw verify                              # gradnja in vsi testi
./mvnw install -DskipTests                 # pred prvim lokalnim zagonom
./mvnw quarkus:dev -pl :obmocja-api        # zagon na http://localhost:8082
```
 
Potrebujete Javo 25, Git in zagnan Docker. PostgreSQL se v razvoju in testih zažene sam (Dev Services).
 
## Zgradba
 
| Modul | Vsebina |
|---|---|
| `obmocja-api` | viri REST, preslikave napak, pogodba OpenAPI, zagon |
| `obmocja-services` | pravila, domenski model, vmesniki DAO |
| `obmocja-persistence` | entitete, Panache, migracije Liquibase (tabeli `obmocje` in `naslov_obmocja`) |
 
## Dokumentacija
 
- [ADR-001: razdelitev na štiri storitve](docs/adr/ADR-001-razdelitev-na-storitve.md)
- [C4 kontekst](docs/c4-kontekst.md)
- [C4 vsebniki](docs/c4-vsebniki.md)
 
## Vir podatkov
 
Geodetska uprava Republike Slovenije, Register naslovov in Zbirka gospodarske javne infrastrukture, 24. 12. 2026, CC BY 4.0.