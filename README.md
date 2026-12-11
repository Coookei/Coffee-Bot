# Bachelorproef – Privacyvriendelijke moderatie bij Coffee Bot

**Student:** Samat Serhat  
**Opleiding:** Professionele bachelor Toegepaste Informatica – HOGENT  
**Academiejaar:** 2026–2027  
**Onderwerp:** Dataminimalisatie in moderatielogs en gecontroleerde toegang tot berichtinhoud.

## Onderzoekscontext

Dit project maakt deel uit van mijn bachelorproef aan HOGENT. Als uitgangspunt gebruik ik Coffee Bot, een bestaande open-source Discord-moderatiebot geschreven in Python.

Originele repository: https://github.com/Coookei/Coffee-Bot

## Probleemstelling

Coffee Bot beschikt over verschillende automatische filters, waaronder een chatfilter, invitefilter en linkfilter.

Bij bepaalde moderatiegebeurtenissen stuurt de bot momenteel de volledige berichtinhoud door naar ingestelde moderatielogkanalen. Daardoor kan meer informatie zichtbaar worden voor moderatoren dan noodzakelijk is voor een eerste beoordeling.

## Doelstelling

Het doel is om de moderatielogs privacyvriendelijker te maken door standaard enkel noodzakelijke gebeurtenisgegevens te tonen.

De volledige berichtinhoud moet afzonderlijk en tijdelijk beschikbaar blijven voor bevoegde moderatoren wanneer die informatie nodig is voor de opvolging van een incident.

Daarbij worden onder andere de volgende mechanismen onderzocht:
- Dataminimalisatie in standaardlogs.
- Tijdelijke opslag van relevante berichtinhoud.
- Toegangscontrole voor moderators.
- Registratie van informatieaanvragen.
- Automatische verwijdering na een ingestelde bewaartermijn.

## Onderzoeksvraag

In welke mate kan Coffee Bot zo worden aangepast dat de volledige berichtinhoud bij automatische filtergebeurtenissen niet langer standaard in moderatielogs verschijnt, maar tijdelijk en gecontroleerd beschikbaar blijft voor bevoegde moderatoren, zonder de correcte werking van de filters en de bruikbaarheid voor incidentopvolging te verminderen?

## Onderzoeksafbakening

Het onderzoek richt zich op:
- De automatische chatfilter.
- De invitefilter.
- De linkfilter.
- De moderatielogs die door deze filters worden aangemaakt.

Andere functionaliteiten van Coffee Bot vallen buiten de centrale scope.

## Evaluatie

De originele en aangepaste versie worden in een afgesloten Discord-testomgeving vergeleken met dezelfde synthetische testberichten.

De evaluatie houdt rekening met:
- Hoeveel berichtinhoud uit de standaardlogs verdwijnt.
- De correctheid van de automatische filters.
- De werking van de toegangscontrole.
- De registratie en verwijdering van tijdelijke gegevens.
- De bruikbaarheid voor moderatoren.
- De verwerkingstijd van de aangepaste bot.

## Technologieën

- Python
- discord.py
- Discord API
- Git en GitHub
- PostgreSQL (bestaande database van Coffee Bot)

## Status

Dit project bevindt zich in de onderzoeks- en ontwikkelfase. De voorgestelde privacyvriendelijke aanpassingen worden tijdens de bachelorproef ontworpen, geïmplementeerd en geëvalueerd.

## Oorspronkelijk project en licentie

Dit project is gebaseerd op Coffee Bot van Coookei.

De oorspronkelijke MIT-licentie blijft behouden. De oorspronkelijke documentatie is terug te vinden in `docs/README-upstream.md`.
