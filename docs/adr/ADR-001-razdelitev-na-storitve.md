# ADR-001: Razdelitev na štiri storitve

Status: sprejeto

Datum: 2026-12-30

## Kontekst

Ekipa ima 2 člana in 4 mikrostoritve (vsak 2). Mikrostoritve smo izbrali, ker tako zahteva predmet.
Register naslovov, priključki, območja in oblika tabele se spreminjajo neodvisno, zato so ločeni.

## Odločitev

Aplikacija ima 4 mikrostoritve:

| Storitev | Spremeni se, ko se spremeni | Baza |
|---|---|---|
| `naslovi` | register naslovov | svoja |
| `prikljucki` | register priključkov ali pravila za tehnologijo | svoja |
| `obmocja` | delo z liki in izborom | svoja |
| `izvozi` | oblika končne tabele | brez |

Storitve se pogovarjajo samo prek HTTP po pogodbah OpenAPI in dostopajo samo do svoje baze.

## Alternative

- **Ena aplikacija z moduli:** lažji zagon in brez omrežnih klicev med deli, vendar ne izpolni zahteve predmeta po mikrostoritvah.
- **`naslovi` in `prikljucki` kot ena storitev:** `obmocja` bi imela en klic manj, vendar gre za dva registra z ločenim uvozom in različnimi pravili, ki se spreminjata neodvisno.

## Posledice

- (+) Vsak član naredi dve mikrostoritvi, zato lahko delava ločeno.
- (+) Shemo baze lahko lastnik spremeni, ne da bi pokvaril drugo storitev.
- (-) Če ne dela `naslovi`, novega območja ni mogoče ustvariti.
- (-) Več je stvari za zagon: štiri storitve, tri baze in frontend.
- (-) Skupne transakcije čez več storitev ni.