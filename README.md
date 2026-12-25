# OpportunityRadar — Opportunity Discovery for Students

**OutSystems Developer Cloud · Web application · Student productivity**

[View the development app](https://personal-kfpv7rij-dev.outsystems.app/OpportunityRadar) · [Architecture](docs/architecture.md) · [Data model](docs/data-model.md) · [Roadmap](docs/roadmap.md)

OpportunityRadar explores a simple idea: students should not have to check dozens of websites to find scholarships, research studies, events, and career opportunities.

## Project at a glance

- **Problem:** opportunities are fragmented across university pages and organizations.
- **Approach:** a student-focused dashboard to browse, filter, save, and track opportunities.
- **Stack:** OutSystems Developer Cloud (ODC), server-side entities/actions, and bootstrap sample data.
- **Status:** prototype/demo, not a verified live aggregation service.

### Implemented in the ODC model

The current model contains six MainFlow screens and four application entities, covering:

- Dashboard summaries and featured or recent opportunities
- Opportunity browsing with search and filters
- Opportunity detail views and application links
- Saved opportunities and application tracking
- Student profile and demo-data notices

These are **model-level features**; not every end-to-end runtime workflow has been independently verified.

## Architecture

```text
ODC web screens
   |
Navigation, search, filters, tracking
   |
ODC server-side actions / entities
   |
Sample-data bootstrap (12 defined demo opportunities)
```

## Important implementation boundaries

This repository currently contains **documentation only**, not an exported, runnable ODC model. The published app is in the Development environment. The 12 demonstration opportunities have been defined in bootstrap logic; successful insertion of all records has not been verified.

**Not implemented yet:** live source ingestion, automatic source synchronization, integrations with GitHub/LeetCode or external opportunity APIs, and production-ready notifications. None of those capabilities are represented as finished functionality here.

## Engineering roadmap

1. Export and version the application model when the development environment supports it.
2. Add reliable, documented data-source adapters.
3. Deduplicate records and track provenance/last-checked timestamps.
4. Add automated tests, error monitoring, and source freshness indicators.
5. Add user-consented preferences and notifications with clear privacy controls.

See [the roadmap](docs/roadmap.md) for more detail.

## Built by

[Gokul Eswaran Sabapathy](https://github.com/GokZ465) · [Portfolio](https://gokz-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/gokul465/)

An independent student project; not affiliated with the University of Waterloo.
