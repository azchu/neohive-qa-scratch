# Receiving

Inbound trailers are booked against a dock appointment. The appointment carries
the purchase order and the advance ship notice, so the receiving clerk knows the
expected carton count before the doors open.

## Matching against the ASN
Scan the licence plate on each pallet. The system matches it to an ASN line and
increments the received count. A pallet with no matching ASN line is parked in
the discrepancy lane rather than received, because receiving it blind creates
inventory the buyer never ordered.

## Discrepancies
Three kinds come up. Short shipments close the receipt with a variance and
notify the buyer. Overages are quarantined until the buyer accepts them.
Damaged cartons are photographed at the dock, because a claim made later without
a dock photograph is almost always refused by the carrier.

## Putaway handoff
A received pallet is not available to pick until putaway completes. Receiving
hands off by printing the putaway label and dropping the pallet in the staging
lane for the putaway driver.
