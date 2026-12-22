# Reservations

**Product:** IBM Sterling Intelligent Promising (SIP)\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/sip?topic=data-reservations)

## Overview

A reservation guarantees that a quantity of supply is allotted to a
demand for later consumption. It helps prevent overselling when there is
a delay between order conversion on a storefront and processing in the
backend.

For example, when two shoppers attempt to purchase the last available
unit at the same time, reservation processing provides a deterministic
way to decide which request receives the quantity.

## Processing behavior

-   Reservation requests are processed in real time.
-   Availability is verified before a reservation is booked.
-   When competing requests target the same quantity, the first
    successful booking is accepted; later conflicting reservations are
    rolled back and rejected.
-   Accepted reservation quantities are included in subsequent
    future-availability lookups.

## Characteristics

-   Automatic rollback when a reservation is unsuccessful.
-   Configurable reservation expiry.
-   Reservations can be consumed as part of a demand update.
-   Reservations can be grouped by reference.
-   Partial reservations are supported.

## Related operations

The IBM page links to procedures for creating reservations for a node or
network, node-priority behavior, updating reservation quantity, defining
expiry, extending cart expiry, searching reservations, removing
reservations, reservation events, and reservation status.

## Source note

This is a summary of the page content retrieved. Use the IBM source for
complete API payloads, parameters, and operational procedures.
