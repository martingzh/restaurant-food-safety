# Restaurant Food Safety

**Phase 0 — Technical feasibility.** This repository contains the specifications for a free, open-source Chrome extension. There is no installable build yet. Data source validation and Chrome feasibility are pending.

Select a restaurant name and choose **Look up food inspections** in Chrome to search from the side panel. Confirm the location to see serious past findings alongside the latest inspection. Check more locations to compare them until you close the panel. You can also search from the toolbar. Reports link to official records, note gaps in coverage and give no safety certification.

We plan to start with Santa Clara County and validate a second regulatory authority before public launch.

## Project documents

- [Product requirements](docs/PRD.md) define the user experience and release criteria.
- [Architecture and security](docs/ARCHITECTURE.md) describes the proposed design and verification requirements.
- [Data sources](docs/DATA_SOURCES.md) lists candidate authorities and the evidence needed for each.
- [MVP decision](docs/adr/0001-selection-search.md) records why the project chose user-initiated lookup.
- [Roadmap](docs/ROADMAP.md) defines phase milestones. [GitHub Issues](https://github.com/martingzh/restaurant-food-safety/issues) tracks the work.
- [Engineering governance](AGENTS.md) covers approvals, testing and independent review.
- [Contributing](CONTRIBUTING.md) explains how to propose, verify and submit a change.
- [Draft privacy policy](PRIVACY.md) describes planned data handling for the extension and service.
- [Security reporting](SECURITY.md) describes the private disclosure procedure and its current availability.

The [Apache 2.0 license](LICENSE) covers the source code. Each authority's terms govern reuse of its records.
