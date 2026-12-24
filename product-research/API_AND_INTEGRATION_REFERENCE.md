# Hexagon HxGN EAM — API & Integration Reference

## 1. API Surfaces
- **HxGN EAM REST Web Services:** Modern JSON REST API supporting Asset/Equipment CRUD, Work Orders, Checklists, Parts, and Custom Field Extensions. Supports **User API Key authentication mode**, OAuth 2.0 (ION API Gateway), and tenant/organization headers.
- **SOAP Web Services (MP XML):** Comprehensive legacy/enterprise XML web services (`MP0023_AddWorkOrder`, `MP0301_GetAssetEquipment`, etc.) covering virtually 100% of EAM screens.
- **DataBridge / ION BODs:** Asynchronous XML Business Object Documents for ERP integration.

## 2. Forked Public Code in `@Marll22`
- `Marll22/infor-eam` — Infor/HxGN EAM reference repo
- `Marll22/eam-wshub-core` — CERN's Java Web Services Hub wrapping HxGN EAM SOAP/REST
- `Marll22/eam-light-backend` & `Marll22/eam-light-frontend` — CERN's full-stack lightweight EAM web app
- `Marll22/eam-components` — Reusable React EAM UI components

## Verified Sources
- https://apis.io/apis/hexagon/hxgn-eam-api/
- https://github.com/cern-eam/eam-wshub-core