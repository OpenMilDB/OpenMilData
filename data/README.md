# Project Data Structure & Contribution Guide

This document outlines the directory structure and schema patterns for the OpenMilData project. Follow these conventions when generating or updating data for new or existing entities.

## Directory Structure

```text
data/
├── equipment/              # Platform and munition definitions
├── organization/
│   ├── templates/          # Standardized TO&E (Table of Organization & Equipment)
│   └── oobs/               # Order of Battle (Specific unit instances & locations) (Note: moved to orbats/)
├── orbats/                 # Scenario-specific unit deployments
├── factbook-training/      # Narrative and geopolitical context (Factbook style)
├── fictional-entities.json # Registry of fictional countries/factions
└── schemas/                # JSON Schemas for validation (moved to root)

external/                   # External data sources and submodules
└── factbook.json/          # Submodule: CIA World Factbook in JSON (github.com/factbook/factbook.json)
```

## Metadata Header
All JSON data files in `data/` must include a top-level `metadata` header for licensing and description:

```json
{
  "metadata": {
    "license": "CC0-1.0",
    "description": "Public domain military data for [Entity]."
  },
  ...
}
```

---

## 0. Entities (`data/fictional-entities.json`)
Registry of all entities (countries, factions) used in the project. Validated by `entities.schema.json`.

**Key Fields:**
- `iso_code`: 3-letter unique identifier (e.g., `EMU`, `DON`).
- `name`: Full name of the entity.
- `region`: Geographic region.
- `is_fictional`: `1` for fictional, `0` for real-world.

---

## 1. Equipment Data (`data/equipment/`)
Defines the "blueprints" for vehicles, aircraft, and ships. Validated by `equipment.schema.json`.

**File:** `[entity]-platforms.json`
**Key Fields:**
- `id`: Unique string (e.g., `EMU-V-ET-99-REDBACK`).
- `name`: Human-readable name.
- `category`: `LAND_VEHICLE`, `AIRCRAFT`, or `NAVAL`.
- `subcategory`: `TANK`, `FIGHTER`, `DESTROYER`, etc.
- `originCountryCode`: 3-letter ISO country code (e.g., `USA`, `EMU`).
- `defaultSidc`: 15-character MIL-STD-2525 symbol code.
- `specs`: Object containing performance data. Nested objects (e.g., `kinematics`, `signatures`) are validated by specific sub-schemas in `data/schemas/`.
- `components`: (Optional) Array of `{ "componentId": "...", "quantity": 1 }`.

**File:** `munitions.json`
Defines missiles, shells, and bombs. Validated by `equipment.schema.json`.

---

## 2. Organization Templates (`data/organization/templates/`)
Defines the hierarchical structure of unit types (TO&E). Validated by `organization.schema.json`.

**File:** `[entity]-templates.json`
**Key Fields:**
- `id`: Template identifier (e.g., `TEMPLATE-EMU-COMBINED-ARMS-BRIGADE-HEAVY`).
- `domain`: `LAND`, `AIR`, or `SEA`.
- `units`: Array of unit definitions.
    - `id`: Unique ID within the template.
    - `parent_id`: ID of the parent unit in the hierarchy.
    - `echelon`: `SQUADRON`, `BATTALION`, `BRIGADE`, `DIVISION`, etc.
    - `sidc`: 15-character MIL-STD-2525 symbol code.
    - `equipment`: (Optional) Array of `{ "name": "...", "quantity": 0, "equipment_id": "..." }`.
    - `template_id`: (Optional) Links a unit to a sub-template (e.g., a Company within a Battalion).

---

## 3. Order of Battle (`data/orbats/`)
Defines unit instances, locations, and affiliations for specific scenarios. Validated by `orbat.schema.json`.

**File:** `[scenario].json`
**Key Fields:**
- `orbatId`: Unique identifier for the scenario.
- `units`: Array of unit instances.
    - `template_id`: Links to a root unit or template in `organization/templates/`.
    - `coordinates`: `{ "lat": 0.0, "lon": 0.0, "elevationMsl": 0 }`.
    - `affiliation`: `FRIENDLY`, `HOSTILE`, `NEUTRAL`, or `UNKNOWN`.

---

## 4. Factbook Training (`data/factbook-training/`)
Geopolitical context used for AI training and RAG. Validated by `factbook.schema.json`.

**File:** `[iso_code].json`
**Format:** Follows the CIA World Factbook structure.
**Required Fields:** `iso_code` (3-letter), `name`, `is_fictional`.

---

## 5. Validation Schemas (`schemas/`)
Data is validated using JSON Schemas.
- `common.schema.json`: Shared types (Metadata, Coordinates).
- `entities.schema.json`: Schema for `fictional-entities.json`.
- `equipment.schema.json`: Root schema for platforms, munitions, and components.
- `factbook.schema.json`: Schema for geopolitical narrative data.
- `organization.schema.json`: Schema for TO&E templates.
- `orbat.schema.json`: Schema for unit instances and locations.
- `kinematics.schema.json`, `lethality.schema.json`, `sensor.schema.json`, `signatures.schema.json`: Detailed spec schemas for equipment.

---

## Workflow: Adding a New Entity
To add a new fictional country (e.g., "Atlantia" - `ATL`):

1. **Register Entity:** Add `ATL` to `data/fictional-entities.json`.
2. **Factbook Context:** Create `data/factbook-training/ATL.json` using `factbook.schema.json`.
3. **Equipment:** Create `data/equipment/ATL-platforms.json` defining their unique vehicles/systems.
4. **Templates:** Create `data/organization/templates/ATL-templates.json` for their military structure.
5. **ORBAT:** (Optional) Add `ATL` units to a scenario in `data/orbats/`.

---

## Naming Conventions
- **IDs:** Upper case, hyphen-separated, prefixed by entity code. 
    - Equipment: `[ENTITY]-[TYPE]-[MODEL]` (e.g., `EMU-V-ET-20`)
    - Templates: `TEMPLATE-[ENTITY]-[NAME]`
    - Units: `UNIT-[ENTITY]-[NAME]`
- **Categories:** Use valid enums (e.g., `LAND_VEHICLE`, `AIRCRAFT`, `NAVAL`).
- **Country Codes:** Always use 3-letter ISO 3166-1 alpha-3 codes (e.g., `USA`, `DON`, `EMU`).
- **SIDC:** Always provide a valid 15-character MIL-STD-2525 symbol code.
