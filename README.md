# lift-craft-erd
lift-craft-erd 

<img width="2605" height="1969" alt="diagram-export-4-10-2026-9_55_18-PM" src="https://github.com/user-attachments/assets/a90d3eb5-b6fb-4691-9924-477f2d2f0282" />

## Key Design Annotations:
### Shaft vs. Elevator Separation
The elevator_shafts table tracks the permanent structural tunnel, while elevators tracks the replaceable car unit. This allows equipment replacement (old car out, new car in same shaft) without losing location context or maintenance history continuity.
### Status Isolation
elevator_status is separated from elevators because the control system updates position/direction every 100ms. Keeping volatile data separate prevents row locking on the configuration table and allows caching strategies for static elevator data.
### Request-Ride Split
floor_requests handles the active queue (hallway button presses), while ride_logs stores immutable completed trips. This separation allows analytics on historical performance without scanning active queues, and preserves records of cancelled requests (deleted from requests, never added to logs).
### Maintenance as Temporal Records
Instead of an is_under_maintenance boolean that destroys history, the system queries maintenance_records WHERE end_time IS NULL to find disabled elevators. This supports analytics like "average downtime per month per elevator" and tracks modernization projects.

## Entity 
| Entity                         | Business Role                                      | Key Design Decision                                                                                                                          |
| ------------------------------ | -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **buildings**                  | Root organizational unit for multi-tenant platform | Independent floor numbering schemes per building (Hospital vs Mall vs Airport)                                                               |
| **floors**                     | Physical levels within buildings                   | `floor_number` (int for sorting) vs `floor_name` (display label); supports non-sequential labeling (B1, G, L, Sky)                           |
| **elevator\_shafts**           | Permanent structural infrastructure ("the hole")   | Tracks physical location ("North Bank"), dimensions, and machine room; exists independently of elevator car                                  |
| **elevators**                  | The replaceable elevator car units ("the box")     | Links to shaft (1:1) but separate entity; stores capacity, model, serial number; supports equipment replacement without losing shaft history |
| **elevator\_serviced\_floors** | Junction enabling elevator banks configuration     | N:M relationship allowing multiple elevators per floor; includes `stop_order` for optimizing travel sequences                                |
| **elevator\_status**           | Real-time operational snapshot (volatile state)    | Isolated 1:1 table updated every 100ms by control system; prevents locking on static `elevators` table                                       |
| **floor\_requests**            | Active queue of hallway button presses             | Captures intent (direction, time, priority); `assigned_elevator_id` is nullable until control system allocates                               |
| **ride\_logs**                 | Immutable history of completed trips               | Append-only fact table; stores actual pickup/arrival times for analytics; separates execution from intent                                    |
| **maintenance\_records**       | Lifecycle service history                          | Temporal records with nullable `end_time`; open records indicate disabled status without boolean flags                                       |



## Relation 

| Parent           | Child                      | Cardinality | Business Justification                                                                               |
| ---------------- | -------------------------- | ----------- | ---------------------------------------------------------------------------------------------------- |
| buildings        | floors                     | **1:N**     | One building contains many floors with independent numbering schemes                                 |
| buildings        | elevator\_shafts           | **1:N**     | One building contains multiple structural shafts (banks/zones)                                       |
| buildings        | elevators                  | **1:N**     | Denormalized FK for quick querying without joining through shafts                                    |
| elevator\_shafts | elevators                  | **1:1**     | One shaft houses exactly one active elevator car (nullable during modernization when shaft is empty) |
| elevators        | elevator\_status           | **1:1**     | One elevator has exactly one current state record (position, direction, door status)                 |
| elevators        | elevator\_serviced\_floors | **1:N**     | One elevator serves multiple floors (via junction table)                                             |
| floors           | elevator\_serviced\_floors | **1:N**     | One floor is served by multiple elevators (elevator banks)                                           |
| floors           | floor\_requests            | **1:N**     | One floor generates many button-press requests throughout the day                                    |
| elevators        | floor\_requests            | **1:N**     | One elevator handles many assigned requests in its active queue                                      |
| elevators        | ride\_logs                 | **1:N**     | One elevator completes many trips daily (analytics: "rides per day")                                 |
| floor\_requests  | ride\_logs                 | **1:0..1**  | One request results in one completed ride (cancelled requests have no log)                           |
| elevators        | maintenance\_records       | **1:N**     | One elevator has service history over its lifetime (preventive, emergency, modernization)            |
