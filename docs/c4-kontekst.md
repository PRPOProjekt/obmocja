# C4 kontekst

Kdo uporablja sistem in s katerimi zunanjimi sistemi se povezuje. Črtkana puščica kaže uvoz podatkov, ki teče ločeno.

```mermaid
flowchart LR
    uporabnik["<b>Uporabnik</b><br/>pripravlja seznam<br/>naslovov za teren"]
    sistem["<b>Naslovi z zemljevida</b><br/>najde naslove v območju,<br/>doda tehnologijo,<br/>pripravi tabelo"]
    osm["<b>OpenStreetMap</b><br/>podlaga zemljevida"]
    google["<b>Google</b><br/>prijava in Sheets"]
    gurs["<b>GURS</b><br/>javna registra"]

    uporabnik -->|"nariše lik, izbere naslove"| sistem
    sistem -->|"ploščice"| osm
    sistem -->|"prijava, nova tabela"| google
    sistem -.->|"uvoz"| gurs

    classDef oseba fill:#08427b,color:#ffffff,stroke:#052e56
    classDef nas fill:#1168bd,color:#ffffff,stroke:#0b4884
    classDef zunanji fill:#6b6b6b,color:#ffffff,stroke:#4d4d4d
    class uporabnik oseba
    class sistem nas
    class osm,google,gurs zunanji
```

Svetlo moder je naš sistem, temno moder je uporabnik, sivi so zunanji sistemi.

## Zunanji sistemi

- **OpenStreetMap** da samo sliko zemljevida. Naslovi so iz registra GURS.
- **Google** uporabnika prijavi v svojem oknu, zato sistem gesla nikoli ne vidi. Tabela nastane v uporabnikovem Google Drive.
- **GURS** ima javna registra naslovov in priključkov. Kličemo ga samo ob uvozu občine, iskanje dela iz naših baz.

Notranja zgradba sistema je na diagramu [C4 vsebniki](c4-vsebniki.md).