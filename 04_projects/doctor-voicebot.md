# Doctor Voicebot

**What:** Voice-first WhatsApp prototype for doctor follow-ups.

**Repo:** `c:/Projects/05_doctor_voicebot/doctor-voicebot`
**Status:** Active development — first manual test done (5-step voice flow)

## Stack

- Node 24, SQLite
- Twilio (WhatsApp Sandbox)
- OpenAI transcription
- Optional S3
- Caddy (TLS + reverse proxy)

## Features

- Inbound webhook handling
- Session state management
- Worker queue with heartbeat
- Local/S3 object storage
- Transcription + extraction
- Admin console with replay + manual correction

## Related

- [[physician-workspace]] — the web frontend for physicians
- [[imunity-calendar]] — adjacent voice bot for vaccination tracking

## Next Steps

<!-- Update when working -->
