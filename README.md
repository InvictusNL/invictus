<img src="img/invictus.png" width="96" alt="Invictus-logo: een octopus die een server vasthoudt">

# Invictus: minder zoeken, onthouden en plannen

Je notities staan overal, goede ideeën verdwijnen en je week zit vol voordat je het doorhebt. Invictus geeft je een eigen AI-assistent en apps die samen het overzicht bewaren.

**Herken je dit?**

- [Je weet dat je het hebt opgeschreven, maar niet waar](#waar-had-ik-dat-ook-alweer-opgeschreven)
- [Je beste ideeën komen als je niets kunt opschrijven](#ik-had-net-een-goed-idee)
- [Je week loopt steeds vol](#wanneer-moet-ik-dit-nog-doen)
- [Je wisselt de hele dag tussen mailaccounts](#in-welke-inbox-stond-die-mail)

## Waar had ik dat ook alweer opgeschreven?

Vraag het aan **Sapio**, je eigen Jarvis. Hij kent je agenda en notities en zoekt uit wat er nog openstaat. Moet er iets veranderen, dan doet hij een voorstel. Er gebeurt niets zonder jouw akkoord.

<img src="img/sapio.png" width="320" alt="Sapio vindt openstaande punten voor een offerte in een notitie en stelt een afspraak voor">

## Ik had net een goed idee

Spreek het in met **Nota**, in de auto of tijdens het wandelen. Je opname wordt tekst op de server zelf. Met één knop maakt AI er een plan van, met eerste stappen en vragen om over na te denken.

<img src="img/nota.png" width="320" alt="Nota met een kort idee en daaronder de uitwerking door AI">

## Wanneer moet ik dit nog doen?

Typ "plan 4 uur studeren deze week" en **Agenda** zoekt de vrije momenten. Wordt morgen te vol, dan krijg je de avond ervoor een seintje.

![De assistent in Agenda stelt twee momenten voor en legt uit waarom ze passen](img/agenda.png)

## In welke inbox stond die mail?

**UnaMail** zet privé, werk en school in één inbox. Trackers die meekijken of je een mail opent, worden geblokkeerd.

![UnaMail met drie accounts in één inbox](img/unamail.png)

*Alle gegevens op de afbeeldingen zijn verzonnen.*

## Wil je dit ook?

Ik gebruik Invictus nu zelf en maak het klaar voor anderen, als abonnement vanaf € 7,99 per maand. De assistent en de extra apps komen in een uitgebreider abonnement; die prijs volgt nog.

**[Mail me wat jou nu tijd of moeite kost](mailto:lucas@fenstra.tech?subject=Invictus)**, dan laat ik weten of Invictus kan helpen en wanneer er plek is. Dat verplicht je tot niets.

## Wat gebeurt er met mijn gegevens?

- Je spraakopnames worden op de server zelf uitgeschreven.
- Gebruik je een AI-functie, dan gaat de tekst die daarvoor nodig is naar Claude, van het bedrijf Anthropic.
- Gebruik je die functies niet, dan wordt er niets naar de AI gestuurd.

## Voor wie wil weten hoe het werkt

Invictus draait op mijn eigen server. De broncode van de meeste apps is privé.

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

### De apps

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

### Drie technische problemen die ik oploste

**Mail van vreemden veilig tonen.** Een e-mail kan scripts en trackers bevatten. De server haalt die eruit, en de browser toont het bericht in een afgesloten kader waarin geen scripts mogen draaien.

**Een assistent die niet zomaar iets verandert.** De server van Sapio heeft zelf geen code om iets te wijzigen. Hij doet een voorstel, en pas na een tik van de gebruiker voert de browser het uit.

**Spraakherkenning zonder cloud.** De server heeft geen geschikte videokaart. Vox draait daarom op de processor en verwerkt één opname tegelijk. Ik koos een trager model, omdat het veel minder fouten maakt.

## Gebruik van deze repository

© 2026 Lucas Fenstra. Alle rechten voorbehouden. Dit is geen opensourceproject: je mag de tekst en afbeeldingen bekijken, maar niet zonder toestemming hergebruiken.

Meer werk: [github.com/hogo1510](https://github.com/hogo1510)
