# Nepal Drone Response Team

An open-source AI skill for designing, recruiting, screening, training, and mobilizing a civilian drone-response team for Nepal.

The package supports workforce planning for:

- disaster reconnaissance and mapping;
- thermal search support;
- medical and cold-chain logistics;
- light and heavy cargo transport;
- field maintenance, communications, GIS, and community liaison;
- corridor pilots, provincial units, and national surge capacity.

## Package structure

```text
nepal-drone-response-team/
├── SKILL.md
└── references/
    ├── role-profiles.md
    ├── selection-and-readiness.md
    └── team-architecture.md
```

`SKILL.md` is the entry point. The references provide a scalable force structure, standard role library, candidate scorecard, competency states, training blocks, and a 30/60/90-day mobilization baseline.

## Using the skill

Place the repository folder in the skills directory supported by your AI coding or agent environment. Invoke it for requests such as:

> Design a 15-person drone-response team for a flood-prone corridor in Nepal. Prepare the organization chart, role descriptions, candidate scorecards, interview questions, practical assessments, training matrix, and 90-day mobilization plan.

Provide the operating scale, missions, geography, budget, time horizon, partner agencies, and employment model when known. The skill will state assumptions when important information is missing.

## Safety boundary

This project supports workforce and readiness planning. It does not authorize flights, certify personnel, establish medical protocols, or replace Nepal's aviation, disaster-management, health, security, privacy, labour, or local-government authorities.

Human evacuation and passenger-carrying eVTOL operations require a separate certified aviation programme. An interview, training course, or general drone certificate does not make someone qualified for BVLOS, night, heavy-lift, medical, mountain, or passenger operations.

Before field deployment, users must independently confirm current legal requirements, aircraft limitations, insurance, airspace approval, medical chain of custody, weather and altitude performance, maintenance release, incident command, communications, privacy, and emergency procedures.

## Contributing

Contributions are welcome, especially from Nepali emergency responders, aviation professionals, health-logistics teams, GIS specialists, local governments, community organizations, and experienced UAS operators. Proposals should distinguish verified requirements from recommendations and cite authoritative sources where rules or technical claims may change.

## Licence

Licensed under the Apache License 2.0. See [LICENSE](LICENSE).

