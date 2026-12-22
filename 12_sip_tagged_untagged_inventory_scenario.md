# Scenario: Tagged and untagged inventory management

**Product:** IBM Sterling Intelligent Promising (SIP)\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/sip?topic=tags-scenario-tagged-untagged-inventory-management)

## Overview

The page explains how tagged and untagged inventory availability is
calculated under different business scenarios and configuration
settings.

In the documented scenario: - Untagged demand can be fulfilled from both
untagged and tagged availability. - Tagged demand can be fulfilled only
by availability carrying the matching tag.

## Configuration shown

``` properties
tagControlledInventory.enabled=true
considerTaggedForUntagged=true
```

## Example: aggregated untagged availability

The page describes a ship node with 20 units of untagged on-hand supply
and tagged purchase orders for 15 and 25 units, arriving on different
dates.

With `considerTaggedForUntagged=true`, the example reports: - Tagged net
availability: 40 units. - Untagged net availability: 60 units (40 tagged
units plus 20 untagged units).

The page also introduces a scenario in which untagged shortages are
fulfilled by tagged availability.

## Integration note

The source links to tenant settings for inventory tags and the Get Node
Availability by date V2 API response format.

## Source note

Consult the IBM source for the remaining scenarios, exact availability
calculations, and API response details.
