# Updating existing reservations

**Product:** IBM Sterling Intelligent Promising (SIP)\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/sip?topic=reservations-updating-existing)

## Overview

The page describes reservation capabilities for creating and updating
reservations. The visible sections include: - Creating reservations with
a custom reservation ID. - Using full quantities for a reservation. -
Reserving quantity without safety stocking.

## Custom reservation IDs

Reservation APIs can accept a caller-supplied reservation ID, for
example `CUSTOMER01 | CART01 | LINE01`. If an ID is not supplied in the
request, a UUID is generated.

A custom reservation ID can be used to increase the current reservation
quantity subject to item availability, update reservation requests, and
extend the expiry of the current reservation.

For node reservations, the node reservation ID corresponds to the
supplied reservation ID. Bundle reservations can include a
`_childItemId` suffix. Network reservations can generate IDs for
subsequent priority nodes; the page's example describes a postfix such
as `RSVR_02` for a subsequent reservation.

## Important implementation note

The complete details for full-quantity reservation and reservation
without safety stocking were not fully available in the retrieved page
excerpt. Refer to the IBM source before implementing these behaviors.

## Source note

This file intentionally distinguishes confirmed visible content from
sections requiring consultation of the original IBM page.
