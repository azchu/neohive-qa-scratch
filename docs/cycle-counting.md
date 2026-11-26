# Cycle Counting

Cycle counting keeps perpetual inventory honest without shutting the floor for a
full stocktake.

## Count frequency
Count frequency follows the velocity band. Band A locations are counted monthly,
band B quarterly, band C twice a year. A location with a recent adjustment is
counted again sooner regardless of band.

## Blind counts
Counters are not shown the expected quantity. A blind count is slower but it is
the only kind that finds an error, because a counter shown the expected number
tends to confirm it.

## Variance handling
A variance inside tolerance posts automatically. Anything outside tolerance is
recounted by a second counter before any adjustment posts. Two counts that agree
with each other but not the system post an adjustment with a research note.

## Root cause
An adjustment without a cause is a number change, not a fix. The common causes
are mis-picks, unrecorded damage, and putaway confirmed to the wrong location.
