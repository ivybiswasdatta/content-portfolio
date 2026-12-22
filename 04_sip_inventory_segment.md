# Inventory segment

**Product:** IBM Sterling Intelligent Promising (SIP)\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/sip?topic=service-inventory-segment)

## Overview

Inventory segmentation logically separates inventory so that fulfillment
can be managed across channels, brands, and customer tiers. Without
segmentation, a shared inventory pool may not reliably enforce
fulfillment priorities or sequences.

Segmentation lets a business plan how much inventory should be assigned
to each customer or channel group, supporting more controlled
fulfillment and improved profitability.

## Segment fields

A segment is defined using: - **Segment type:** The category associated
with the segment. - **Segment value:** The specific value or name within
that category.

Examples shown in the IBM documentation include:

  Segment type    Example values
  --------------- --------------------------------------
  Customer Tier   `Gold`, `Platinum`, `Diamond`
  Brand           `IBM OMS`
  Channel         `E-commerce`, `Walk-in`, `3rd party`

## Configuration and transactions

Segments can be defined through the user interface or the Create
segments API. Supply and demand requests can then include the segment
type and segment value to explicitly associate a transaction with the
intended segment.

The IBM page includes a sample supply adjustment payload with
`segmentType`, `segment`, `itemId`, `shipNode`, and `changedQuantity`.

## Source note

Refer to the IBM source for the full configuration workflow, API
details, and additional examples.
