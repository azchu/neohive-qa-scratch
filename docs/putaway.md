# Directed Putaway

Putaway is directed rather than chosen by the driver. The system proposes a
location and the driver confirms by scanning it.

## Location selection
The proposal considers three things: whether the item already has stock in a
pickable location, the cube of the pallet against the free cube of the bay, and
the weight limit of the rack beam. A bay that would exceed its beam rating is
never proposed, even when the cube fits.

## Overflow
When no pickable location can take the pallet, it goes to reserve. Reserve is
addressed by aisle and level but not velocity banded, so a pallet in reserve
costs a replenishment move before it can be picked.

## Confirmation
The driver scans the location barcode. A mismatch between the proposed and
scanned location is allowed, with a reason code, because the floor is often
right when the system is stale. The reason codes are reviewed weekly.
