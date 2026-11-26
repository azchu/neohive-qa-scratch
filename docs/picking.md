# Picking

Three picking patterns are in use, chosen per wave rather than fixed.

## Wave picking
Orders are released in waves aligned to carrier cut-off times. A wave gives
predictable staging, but a late order misses its wave and waits for the next.

## Batch picking
One picker collects the same item across many orders in a single pass, then the
items are sorted to orders downstream. Batch picking cuts travel sharply on
small-line orders and is the default for single-line e-commerce.

## Zone picking
The floor is split into zones and each picker stays in one. Totes move between
zones on the conveyor. Zone picking scales with volume but adds handoffs, and a
blocked zone stalls every order passing through it.

## Choosing
The scheduler picks the pattern per wave on line count and item spread. Orders
with many lines across many zones go to zone picking; the rest batch.
