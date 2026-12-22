# Event formats

**Product:** IBM Sterling Intelligent Promising (SIP) --- Inventory
service\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/sip?topic=events-event-formats)

## Overview

The Inventory service supports a newer event format while existing
events continue to be delivered in the older format, referred to as the
legacy format. IBM indicates that legacy events are expected to migrate
to the new format in the future, with notice to users.

## Event delivery

When changes occur, the Inventory service publishes events to a
configured endpoint. Events can be referenced by their event code.

A single file is not guaranteed to contain events for only one
combination of item, ship node, distribution group, and delivery method.
Different combinations may occur: - In the same file and same
`eventbatch` object. - In the same file but in separate `eventbatch`
objects. - Across different files.

## Format families

The page links to documentation for: - Legacy event formats. - New event
formats.

## Integration consideration

Consumers should not assume that one event file maps to a single
item/node/distribution-group/delivery-method combination. Event
processing should account for multiple batches and combinations.

## Source note

Refer to IBM's linked format specifications for exact schemas, event
codes, and payload structures.
