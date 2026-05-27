# level-4-week-4-
Driver (1) ──────── (1) Vehicle
   │                    │
   │                    │
   └───────┐        ┌───┘
           │        │
           ▼        ▼

DriverRouteAssignment (M)
   │ DriverID (FK)
   │ RouteID (FK)
   │ AssignmentDate
   │ AssignmentID (PK)
           │
           ▼

DeliveryRoute (1) ──────── (M) Package


## 🎯 Purpose of the Model
This ERD ensures:
- Accurate tracking of drivers and their assigned vehicles  
- Clear mapping of packages to delivery routes  
- Daily assignment of drivers to routes  
- A normalized structure that avoids redundancy and supports efficient queries  

## 📁 Files Included
- `ERD.png` or `ERD.pdf` (diagram of the model)
- `README.md` (this file)
- SQL scripts or documentation (if required by instructor)

## ✔ Status
Completed and ready for submission.
