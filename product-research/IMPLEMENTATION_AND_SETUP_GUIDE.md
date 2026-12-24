# Hexagon HxGN EAM — Implementation & Setup Guide

## 1. Implementation Phases
1. **Organization & Security Architecture:** Define Organizations, Departments, User Groups, Screen Security, and Multi-Org data visibility.
2. **Equipment & Hierarchy Setup:** Configure Equipment Types (Asset, Position, System, Location), Class/Category codes, and GIS/Linear Asset coordinates.
3. **Work Order & PM Configuration:** Configure Work Order Statuses, Closing Codes, Standard WOs, Checklists, Calibration templates, and PM Schedules.
4. **Integration & API Setup:** Configure HxGN EAM REST Web Services (API Key authentication mode or Infor ION / OAuth) or SOAP Web Services (`MP` XML messages wrapped by tools like `eam-wshub-core`).
5. **Data Migration, Testing & Cutover:** Load master data via DataBridge / Upload Utility, run UAT, train technicians on HxGN EAM Mobile, and go live.

## Verified Sources
- https://apis.io/apis/hexagon/hxgn-eam-api/
- https://github.com/cern-eam/eam-light-backend