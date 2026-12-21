# UiPath Monitor · Monitor service

[![CI](https://github.com/oxakromax/Monitor_UipathMonitor/actions/workflows/ci.yml/badge.svg)](https://github.com/oxakromax/Monitor_UipathMonitor/actions/workflows/ci.yml)

Background service of **UiPath Monitor**, my degree project (Universidad Finis Terrae, 2023). It polls the
UiPath Orchestrator of every registered organization and opens a ticket in the central API whenever a robot
needs attention.

> **Status:** finished degree project, kept as a reference. It is not maintained or deployed.

## How it fits

| Repository | Role |
|---|---|
| [Backend_UipathMonitor](https://github.com/oxakromax/Backend_UipathMonitor) | REST API, data model and email; architecture diagram in its README |
| **Monitor_UipathMonitor** (this repo) | Polls Orchestrator and reports incidents |
| [Frontend_UipathMonitor](https://github.com/oxakromax/Frontend_UipathMonitor) | App for administrators, process owners and clients |

## What it detects

For each monitored process it reports an incident when:

- a job ends as **Faulted** or **Error**;
- a job's logs exceed the process's tolerance for **warning**, **error** or **fatal** entries;
- a job is still **Running** but has logged nothing for longer than the process's limit (a stuck robot).

## How it works

1. Logs in to the API with the monitor account and refreshes its token in the background.
2. Every minute, asks the API to resync each organization's folders and processes with Orchestrator.
3. Every 30 seconds, fetches the organizations from the API and checks their folders and jobs concurrently
   (one goroutine per organization and folder).
4. Decrypts each organization's UiPath app credentials with `DB_KEY` and calls Orchestrator with the OAuth
   client-credentials flow.
5. Sends new incidents and job history back to the API, which stores them and emails the people involved.

## Run it locally

Requirements: Go 1.21 or newer and a running [Backend_UipathMonitor](https://github.com/oxakromax/Backend_UipathMonitor).

```bash
git clone https://github.com/oxakromax/Monitor_UipathMonitor.git
cd Monitor_UipathMonitor
cp .env.example .env   # then fill in every value
go run .
```

### Docker

```Dockerfile
FROM golang:1.21 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /monitor .

FROM gcr.io/distroless/static
COPY --from=build /monitor /monitor
ENTRYPOINT ["/monitor"]
```

Pass the variables from `.env.example` with `--env-file .env`.

## Configuration

| Variable | Purpose |
|---|---|
| `API_URL` | Base URL of the central API |
| `DB_KEY` | Same AES key as the API; decrypts the stored UiPath credentials |
| `MONITOR_USER`, `MONITOR_PASS` | Monitor account defined on the API |

## Known limitations

- Polling intervals are fixed in code.
- There are no automated tests; CI only builds and vets the code.
- Log messages and some identifiers are in Spanish, as the project was written for a Chilean university.

## License

[MIT](LICENSE)
