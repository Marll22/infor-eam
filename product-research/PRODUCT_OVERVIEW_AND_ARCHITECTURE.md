# Hexagon HxGN EAM (formerly Infor EAM) — Product Overview & Architecture

**Target @Marll22 Repository:** `Marll22/infor-eam` (alongside CERN's `eam-light-backend`, `eam-light-frontend`, `eam-wshub-core`, `eam-components`)
**Category:** Enterprise Asset Management (EAM) / Asset Investment Planning
**Primary Industries:** Industrial Manufacturing, Transit/Rail, Healthcare, Utilities, Public Sector, Research Facilities (e.g., CERN)

## 1. Core Architecture & Data Model
HxGN EAM (formerly Infor EAM / Datastream 7i) is a deeply configurable enterprise EAM with multi-organization partitioning, linear asset management, reliability-centered maintenance (RCM), calibration, and investment planning.

### Primary Entities
- **Equipment / Assets:** Assets, Positions, Systems, and Locations (`R5OBJECTS`) with parent-child hierarchies, linear references, GIS/ESRI integration, and custom fields.
- **Work Management:** Work Orders (`R5EVENTS`), Activities, Checklists, Booked Labor, Parts Usage, Closing Codes (Problem/Failure/Cause/Action), and Standard Work Orders.
- **Preventive Maintenance & Calibration:** Calendar/meter PM schedules, Routes, Calibration test point sets (vital for life sciences/healthcare).
- **Materials & Purchasing:** Parts (`R5PARTS`), Stores, Bins, Requisitions, Purchase Orders, and Suppliers.
- **Extensibility:** FlexSQL (database trigger-like business rules), Extensible Framework (JavaScript UI extensions), User Defined Screens (UDS), and REST/SOAP Web Services.

## 2. Standout Differentiators for Nuvolo Bot to Study
1. **CERN Open-Source EAM Light Ecosystem:** CERN published full production Java/React codebases (`eam-wshub-core`, `eam-light-backend`, `eam-light-frontend`, `eam-components`) wrapping HxGN EAM SOAP/REST services—an extraordinary real-world blueprint for building a clean modern UI & microservice layer over a complex EAM.
2. **Unified `R5OBJECTS` Model:** Modeling Assets, Positions, Systems, and Locations cleanly with distinct behavior while sharing hierarchy/PM/WO mechanics.
3. **Built-in Calibration & Case Management:** Native test-point calibration workflows and Reliability/Asset Investment Planning.

## Verified Sources
- https://apis.io/apis/hexagon/hxgn-eam-api/
- https://github.com/cern-eam/eam-wshub-core
- https://github.com/infor-cloud/infor-eam