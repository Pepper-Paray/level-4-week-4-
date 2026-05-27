┌──────────────┐        1 ─────────── 1        ┌──────────────┐
│    DRIVER     │──────────────────────────────▶│    VEHICLE    │
├──────────────┤                                 ├──────────────┤
│ DriverID (PK) │                                 │ VehicleID(PK)│
│ Name          │                                 │ LicensePlate │
│ LicenseType   │                                 │ Model        │
└───────┬──────┘                                 │ DriverID (FK)│
        │                                         └───────┬──────┘
        │ 1                                             1 │
        │                                                 │
        ▼                                                 ▼
┌──────────────────────┐       M ─────────── 1      ┌──────────────────────┐
│ DRIVER_ROUTE_ASSIGN  │────────────────────────────▶│    DELIVERY ROUTE    │
├──────────────────────┤                              ├──────────────────────┤
│ AssignmentID (PK)    │                              │ RouteID (PK)         │
│ DriverID (FK)        │                              │ Date                 │
│ RouteID (FK)         │                              │ ServiceZone          │
│ AssignmentDate        │                              └──────────┬──────────┘
└───────────┬──────────┘                                         1 │
            │                                                     │
            ▼                                                     ▼
                         ┌──────────────────────┐
                         │       PACKAGE        │
                         ├──────────────────────┤
                         │ PackageID (PK)       │
                         │ Description          │
                         │ Weight               │
                         │ RouteID (FK)         │
                         └──────────────────────┘
 
