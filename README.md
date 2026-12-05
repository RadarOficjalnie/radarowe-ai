# Radarowe AI

Implementation, configuration, and maintenance of AI reception and automation for small businesses.

**Radarowe AI** is a sole-proprietor business (JDG) run by Radosław Kalisz in Rzeszów, Poland. The work is to implement and then maintain working systems for local service companies: an assistant on the website and Messenger, email handling, SMS reminders and Google review requests, calendar booking, a voicebot, and an owner panel with an AI assistant.

- Website: [radaroweai.pl](https://radaroweai.pl)
- X: [@OficjalnieRadar](https://x.com/OficjalnieRadar)
- GitHub: [RadarOficjalnie](https://github.com/RadarOficjalnie)

This repository is a short public showcase of the product and stack. It is not a client implementation. It does not include production source code, credentials, server details, or customer data.

## Radar Recepcja

Radar Recepcja is a subscription package. A business can implement the full set or only the parts it needs. After go-live, the same system is configured and maintained as the business changes.

1. **Website and Messenger assistant** — answers typical questions, collects inquiries, and hands unusual cases to a person.
2. **Email handling** — reads incoming mail, prepares reply drafts, and flags messages that need a human.
3. **SMS reminders and Google review requests** — sends appointment reminders and, only after the customer consents, asks for a Google review.
4. **Calendar booking** — writes appointments to the business calendar and helps avoid double bookings.
5. **Voicebot** — answers basic questions and can book appointments, including outside opening hours.
6. **Owner panel with an AI assistant** — a place for the owner and staff to review drafts, bookings, and follow-ups, and to talk with an assistant that uses the same business data.

The assistant says upfront that it is AI. It does not pretend to be a human receptionist. It does not give medical diagnoses. Complaints, unusual requests, and health questions are handed to a person.

## Architecture

```mermaid
flowchart TB
  subgraph channels [Customer channels]
    Web[Website chat]
    Messenger[Messenger]
    Email[Email]
    Voice[Voice calls]
  end

  subgraph runtime [Automation on a VPS]
    N8n[n8n workflows]
  end

  subgraph panel [Owner panel]
    Assistant[AI assistant for the owner]
    Inbox[Drafts, bookings, and follow-ups]
  end

  subgraph models [Models]
    LLM[Grok / xAI and other LLMs]
    Speech[ElevenLabs]
  end

  subgraph tools [Business tools]
    Calendar[Google Calendar]
    SMS[SMS gateway]
    Reviews[Google review requests after consent]
  end

  Web --> N8n
  Messenger --> N8n
  Email --> N8n
  Voice --> N8n
  N8n --> LLM
  N8n --> Speech
  N8n --> Calendar
  N8n --> SMS
  N8n --> Reviews
  N8n --> Inbox
  Assistant --> Inbox
  Assistant --> Calendar
  Assistant --> LLM
```

Customer messages stay in the business tools and in the owner panel. Workflows can hide phone numbers and email addresses before a model sees the text. Where possible, the automation runtime is hosted in the European Union.

## Stack

- Automation: n8n on a VPS
- Language models: Grok / xAI and other LLMs
- Voice: ElevenLabs
- Calendar: Google Calendar
- SMS: an SMS gateway
- Owner panel: a web application with an AI assistant

## Examples in this repository

The files below are sanitized illustrations. They are safe to read and are not production workflows.

- [`examples/n8n/inquiry-to-draft-reply.json`](examples/n8n/inquiry-to-draft-reply.json) — a minimal n8n workflow: inbound inquiry → hide contact details → language model → reply draft. It does not send mail, SMS, or chat messages, and it contains no credentials.
- [`examples/assistant/reception-tools.json`](examples/assistant/reception-tools.json) — a tiny example of a system prompt and tool definitions for checking availability, preparing a booking, and handing a case to a human. Placeholders only.

## Polish summary

Radarowe AI (Radosław Kalisz, Rzeszów) wdraża, konfiguruje i utrzymuje automatyzację obsługi klienta dla małych firm, w stałym abonamencie.

Pakiet **Radar Recepcja** obejmuje:

- asystenta na stronę i Messengera,
- obsługę maili,
- przypomnienia SMS i prośby o opinię Google (tylko po zgodzie),
- umawianie w kalendarzu,
- voicebot,
- panel właściciela z asystentem AI.

Asystent od razu mówi, że jest AI. Nietypowe sprawy, reklamacje i pytania o zdrowie oddaje człowiekowi. Nie stawia diagnozy.

To publiczne repozytorium jest krótką wizytówką produktu i stosu technicznego. Nie zawiera kodu produkcyjnego, danych klientów ani danych dostępowych.

Strona: [radaroweai.pl](https://radaroweai.pl) · X: [@OficjalnieRadar](https://x.com/OficjalnieRadar)

## License

MIT. See [LICENSE](LICENSE).

Contact: [kontakt@radaroweai.pl](mailto:kontakt@radaroweai.pl)
