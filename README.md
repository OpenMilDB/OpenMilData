# OpenMilData

OpenMilData is the primary source-of-truth repository for open-source military data used in the OpenMil project. It contains structured JSON data for equipment, military organizations, orders of battle, and geopolitical context.

The repository is designed to be a lightweight, data-only source that feeds into the [OpenMilDB](https://github.com/OpenMilDB/OpenMilDB) build pipeline, which compiles these JSON sources into a high-performance SQLite database for application use.

## Project Structure

- **`data/`**: The core data repository.
  - `equipment/`: Definitions for platforms (vehicles, aircraft, ships), munitions, and components.
  - `organization/`: Table of Organization and Equipment (TO&E) templates.
  - `orbats/`: Scenario-specific Order of Battle unit deployments.
  - `factbook-training/`: Narrative geopolitical context for fictional and real entities.
  - `fictional-entities.json`: Registry of fictional countries and factions.
- **`schemas/`**: JSON Schemas used to validate all data within the project.
- **`external/`**: Managed external data sources, including the `factbook.json` submodule.

## Contribution Guide

Detailed information on data formats, naming conventions, and the workflow for adding new entities (fictional countries) can be found in [data/README.md](data/README.md).

## Usage in OpenMilDB

This repository is typically included as a submodule or linked sibling to the `OpenMilDB` project. The `data-pipeline` in that project uses the schemas and data found here to generate the final `openmil.db` artifact.

## Licensing

- **Data**: All original military data in this repository is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- **Code/Schemas**: Any automation scripts or JSON schemas are licensed under the [Upstream Compatibility License 1.0 (UCL-1.0)](https://opensource.org/license/ucl-1-0).

See [LICENSE.md](LICENSE.md) for full details.
