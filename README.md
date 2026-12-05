# (Project) ContribuTrack — Earlier Implementation

This repository contains a separate implementation of a contribution-tracking workspace under contributrack-main11/. The relationship to the newer ContribuTrack repository has not been formally established.

## Architecture

```mermaid
flowchart LR
    U[React workspace] --> S[Supabase client]
    D[IoT observations] --> F[Edge functions]
    S --> B[(Database)]
    F --> B
    B --> U
```

The source includes authentication, dashboard, members, sessions, document and device pages, plus database migrations and contribution-analysis functions.

## Local development

```sh
cd contributrack-main11
npm ci
npm run dev
```

Use npm run typecheck, npm run lint and npm run build for the available checks. Review the Supabase configuration and migration policies before connecting a test database. No runtime checks were executed for this update.

## Data and privacy

The project includes biometric-related fields and voice and expression observations. Do not collect real participant data without appropriate permission, access controls and retention rules. Such observations are not reliable proof of individual contribution, attention or ability.

See also the [ContribuTrack repository](https://github.com/kasanket64-prog/contributrack). No migration or consolidation between repositories is assumed.
