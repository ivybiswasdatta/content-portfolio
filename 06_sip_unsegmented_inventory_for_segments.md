# Unsegmented inventory for segments

**Product:** IBM Sterling Intelligent Promising (SIP)\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/sip?topic=segment-unsegmented-inventory-segments)

## Overview

Sterling Intelligent Promising supports unsegmented inventory. By
default, all inventory is considered unsegmented.

A segment can normally sell only the inventory available to that
segment. A segment consumption rule can expand the inventory pool so
that the segment can also consume unsegmented inventory. This can be
useful for fast-selling items and can reduce the risk of stockouts.

## Safety-stock behavior

The IBM documentation notes that when a request is made for a segment
and it consumes unsegmented inventory with segment consumption
enabled: - Safety stock is considered for unsegmented inventory. -
Safety stock is ignored for the segment's own availability.

## Configuration

See the IBM documentation for enabling unsegmented consumption rules and
for scenario examples.

## Source note

This summary reflects the complete short excerpt returned by the
documentation page.
