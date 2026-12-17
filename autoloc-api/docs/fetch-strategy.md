# Fetch and cascade strategy

| Association | Fetch | Cascade | Justification |
|---|---|---|---|
| Contrat -> Paiement | LAZY | ALL + orphanRemoval | Payments depend on their contract and are deleted with it. |
| Agence -> Vehicle | LAZY | none | Vehicles survive the deletion of an agency. |
| Agence -> Employe | LAZY | none | Employees have their own lifecycle. |
| Vehicle <-> Equipement | LAZY | none | Equipment is shared between vehicles, so a Set is used. |
| Client -> Reservation | LAZY | PERSIST | Saving a client can save its new reservations. |
| Reservation -> Vehicle | LAZY | none | A reservation only refers to an existing vehicle. |
| Reservation <-> Contrat | LAZY | ALL (Reservation side) | A contract exists only for its reservation. |
| Vehicle -> Maintenance | LAZY | PERSIST | New maintenance records are saved with the vehicle. |

LAZY is used everywhere so that reading one object does not load a chain of related objects.