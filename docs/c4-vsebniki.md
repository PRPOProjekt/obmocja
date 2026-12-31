# C4 vsebniki

Iz česa je sistem sestavljen in kdo koga kliče. Številke kažejo pot ene zahteve, črtkane puščice pa uvoz podatkov, ki teče ločeno.

Diagram prikazuje ciljno arhitekturo, storitve so še v pripravi.

```mermaid
flowchart LR
    uporabnik["<b>Uporabnik</b>"]
    frontend["<b>frontend</b><br/>Angular, zemljevid"]
    obmocja["<b>obmocja</b> :8082<br/>lik in izbor"]
    izvozi["<b>izvozi</b> :8084<br/>vrstice in tabela, brez baze"]
    naslovi["<b>naslovi</b> :8081<br/>hiše in bloki"]
    prikljucki["<b>prikljucki</b> :8083<br/>tehnologija po stavbah"]
    dbo[("PostgreSQL<br/>obmocja")]
    dbn[("PostgreSQL<br/>naslovi")]
    dbp[("PostgreSQL<br/>prikljucki")]
    gurs["<b>GURS</b><br/>javna registra"]
    google["<b>Google</b><br/>prijava in Sheets"]
    osm["<b>OpenStreetMap</b><br/>podlaga zemljevida"]

    uporabnik --> frontend
    frontend -->|"1: lik"| obmocja
    obmocja -->|"2: naslovi v pravokotniku"| naslovi
    obmocja -->|"3: tehnologija stavb"| prikljucki
    obmocja -->|"4: shrani"| dbo
    frontend -->|"5: izbrani naslovi"| izvozi
    izvozi -->|"6: nova tabela"| google
    frontend -->|"prijava, žeton"| google
    frontend -->|"ploščice"| osm
    naslovi --> dbn
    prikljucki --> dbp
    naslovi -.->|"uvoz"| gurs
    prikljucki -.->|"uvoz"| gurs

    classDef oseba fill:#08427b,color:#ffffff,stroke:#052e56
    classDef nas fill:#1168bd,color:#ffffff,stroke:#0b4884
    classDef baza fill:#2e7d32,color:#ffffff,stroke:#1b5e20
    classDef zunanji fill:#6b6b6b,color:#ffffff,stroke:#4d4d4d
    class uporabnik oseba
    class frontend,obmocja,izvozi,naslovi,prikljucki nas
    class dbo,dbn,dbp baza
    class gurs,google,osm zunanji
```

Svetlo modri in zeleni deli so naši, temno moder je uporabnik, sivi so zunanji sistemi.

Storitve so v Quarkusu, med seboj in s frontendom se pogovarjajo prek HTTP/JSON.

## Pot ene zahteve

1. Frontend pošlje narisan lik na `POST /v1/obmocja`.
2. `obmocja` pri `naslovi` prebere vse strani naslovov v pravokotniku okrog lika in obdrži tiste v liku.
3. Pri `prikljucki` vpraša za tehnologijo njihovih stavb.
4. Območje shrani v svojo bazo in vrne 201. Uporabnik nato v frontendu uredi izbor.
5. Frontend izbrane naslove pošlje v `izvozi`.
6. `izvozi` ustvari Google tabelo.

## Uvoz

Uporabnik ga za izbrano občino začne v frontendu, ki pokliče `POST /v1/uvozi` pri `naslovi` in `prikljucki`. Ti klici zaradi preglednosti niso narisani.

Vse storitve tečejo lokalno, `izvozi` tudi na Azure.