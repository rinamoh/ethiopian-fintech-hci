# Ethiopian Fintech HCI: Low-Literacy Financial Interface Research

## Research Questions

1. Can low-literacy Ethiopian users understand whether their investment
went up or down from an icon and color-based display, without birr
amounts or percentages?

2. Does presenting financial values in locally meaningful units
(kilograms of coffee, months of school fees) improve comprehension
compared to birr amounts alone?

3. Does voice query interaction reduce task abandonment compared to
text navigation for users with low digital literacy?

## Why This Matters

The Ethiopian Securities Exchange launched in January 2025 [1]. In 2022,
about 60% of Ethiopian adults could read and write a short, simple
statement [2]. An investment app that depends on reading therefore
risks excluding a large share of the people it could serve.

The primary design challenge is not technical but communicative: how do
you make financial information legible to the people it is supposed to
serve? This prototype explores what a financial interface could look
like when low-literacy Ethiopian users are the starting point.

## Prototype

The screens below were designed in Figma. They are a design prototype,
not a working app. Company names are used as examples, and the amounts
and price movements are illustrative, not market data.

### Screens

| Onboarding | Home | Portfolio Overview |
|------------|------|-------------------|
| ![Onboarding](screenshots/01-Onboarding.png) | ![Home](screenshots/02-Home.png) | ![Portfolio Overview](screenshots/03-Portfolio-Overview.png) |

The Home screenshot shows the state after tapping, with the labels
revealed.

| Portfolio Detail | Market | Help |
|-----------------|--------|------|
| ![Portfolio Detail](screenshots/04-Portfolio-Detail.png) | ![Market](screenshots/05-Market.png) | ![Help](screenshots/07-Help.png) |

| Voice Default | Voice Listening | Voice Response |
|--------------|----------------|----------------|
| ![Voice Default](screenshots/06a-Voice-Default.png) | ![Voice Listening](screenshots/06b-Voice-Listening.png) | ![Voice Response](screenshots/06c-Voice-Response.png) |

| Error No Internet | Error Timeout | Error General |
|------------------|---------------|---------------|
| ![No Internet](screenshots/08a-Error-NoInternet.png) | ![Timeout](screenshots/08b-Error-Timeout.png) | ![General Error](screenshots/08c-Error-General.png) |

## Documents

- [Design rationale](docs/design-rationale.md): each design decision,
  the reasoning behind it, and any evidence for or against it
- [Literature review](docs/literature-review.md): papers on interface
  design for users with low literacy

## Planned Study

The plan is a usability study with 8 participants across four literacy
levels, using a think-aloud protocol and five standardized tasks. It has
not been run.

## Current Status

- Done: 12 prototype screens (the onboarding illustration is still a
  placeholder)
- Done: design rationale and literature review
- Not yet in this repository: full study protocol
- Not done: usability study, which needs institutional support and
  ethics review first

## Why Institutional Support Is Required

The usability study requires ethics review, structured participant
compensation, and methodological supervision. This project is designed
to be continued within a graduate research environment.

## Limitations

This prototype was designed without institutional affiliation and
without direct input from its target users. No participant sessions have
been conducted, so nothing here shows that the design works. The
[design rationale](docs/design-rationale.md) lists the known weaknesses
of the current screens.

## Sources

1. Ethiopian Securities Exchange. The Ethiopian Securities Exchange
   (ESX) Makes Historic Debut. https://esx.et/?p=3716
2. World Bank, from UNESCO Institute for Statistics. Literacy rate,
   adult total, Ethiopia (60.46% in 2022, ages 15 and over).
   https://fred.stlouisfed.org/series/SEADTLITRZSETH
