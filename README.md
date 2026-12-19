<img src="img/invictus.png" width="96" alt="Invictus-logo: een octopus die een server vasthoudt">

# Invictus

Mijn eigen server, met een persoonlijke AI-assistent en zelfgebouwde apps voor notities, agenda en mail. Hier lees je wat ik heb gebouwd en waarom. De broncode van de meeste apps is privé.

**Zelf gebruiken?** Ik maak Invictus klaar als abonnement. Mail naar [lucas@fenstra.tech](mailto:lucas@fenstra.tech).

| Sapio: je eigen Jarvis | Nota: van gedachte naar plan |
|---|---|
| <img src="img/sapio.png" width="300" alt="Sapio zoekt openstaande punten op en stelt een afspraak voor"> | <img src="img/nota.png" width="300" alt="Nota met een idee en de uitwerking door AI"> |
| Kent je agenda en notities, beantwoordt vragen en doet voorstellen die je met één tik goedkeurt. | Spreek onderweg iets in. De server schrijft het uit en AI maakt er op verzoek een plan van. |

**Agenda** zoekt vrije momenten voor wat je wilt doen en waarschuwt als morgen te vol wordt.

![De assistent in Agenda stelt twee momenten voor om te studeren](img/agenda.png)

**UnaMail** brengt al je mailaccounts samen in één inbox en blokkeert trackers.

![UnaMail met drie accounts in één inbox](img/unamail.png)

*Alle gegevens op de afbeeldingen zijn verzonnen.*

## Waarom

Mijn mail, agenda en notities stonden verspreid over allerlei diensten, elk met een eigen account en eigen voorwaarden. Ik wilde één plek waar ik zelf bepaal wat er met mijn gegevens gebeurt.

## Hoe het in elkaar zit

```mermaid
flowchart LR
    A[Telefoon en laptop] -->|VPN| B[Voordeur]
    B --> C[Privé-apps]
    B --> D[Algemene apps]
    E[Bezoekers] -.-> F[Publieke websites]
```

- Elke app draait in een eigen container, met niet meer rechten dan nodig.
- Privé, algemeen en publiek hebben elk een eigen netwerk. Een publieke website kan niet bij privégegevens.
- De privé-apps zijn alleen via een VPN bereikbaar.

## De apps

| App | Wat het doet | Techniek |
|---|---|---|
| **Sapio** | Assistent die agenda en notities kent en pas iets wijzigt na akkoord | Python, FastAPI, Claude |
| **Nota** | Getypte en ingesproken notities, met uitwerking door AI | Python, FastAPI, Claude, PWA |
| **Vox** | Zet spraak om in tekst, volledig op de server zelf | Python, faster-whisper |
| **Agenda** | Plant mee, herinnert en waarschuwt bij drukte | Python, FastAPI, CalDAV, Claude |
| **UnaMail** | Meerdere mailaccounts in één inbox, met trackers geblokkeerd | Java, Spring Boot, PostgreSQL |
| **[ClipCloud](https://github.com/hogo1510/ClipCloud2)** | Tekst, codes en foto's direct van telefoon naar computer | Java, PHP |
| **[MuziekDetective](https://github.com/hogo1510/MuziekDetective)** | Eén muziektip op basis van een Spotify-playlist | Java, Spring Boot, Selenium, Claude |

Van de laatste twee is de broncode wel te bekijken.

## Drie problemen die ik oploste

**Mail van vreemden veilig tonen.** Een e-mail kan scripts en trackers bevatten. De server haalt die eruit, en de browser toont het bericht in een afgesloten kader waarin geen scripts mogen draaien.

**Een assistent die niet zomaar iets verandert.** De server van Sapio heeft zelf geen code om iets te wijzigen. Hij doet een voorstel, en pas na een tik van de gebruiker voert de browser het uit.

**Spraakherkenning zonder cloud.** De server heeft geen geschikte videokaart. Vox draait daarom op de processor en verwerkt één opname tegelijk. Ik koos een trager model, omdat het veel minder fouten maakt.

## Gebruik van deze repository

© 2026 Lucas Fenstra. Alle rechten voorbehouden. Dit is geen opensourceproject: je mag de tekst en afbeeldingen bekijken, maar niet zonder toestemming hergebruiken.

Meer werk: [github.com/hogo1510](https://github.com/hogo1510)
