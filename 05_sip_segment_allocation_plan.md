# Segment allocation plan

**Product:** IBM Sterling Intelligent Promising (SIP)\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/sip?topic=segment-allocation-plan)

## Overview

A segment allocation plan distributes inventory across segments
automatically. Allocation can run on a schedule, be triggered manually,
or occur after an action such as supply synchronization. Rules can
prioritize the percentage of inventory assigned to different channels or
segments.

## Plan components

An allocation plan consists of: 1. **Allocation rules:** Conditions that
determine which items participate in the allocation process. For
example, rules can restrict allocation to a particular node and item. 2.
**Allocation strategy:** Instructions for distributing inventory among
participating segments. The documented strategy supports priority,
percentage, and minimum allocation quantity. 3. **Rebalancing
frequency:** Determines how often inventory is redistributed, such as
every 12 hours, or when triggered manually or by an external system.

## Execution

When activated, the plan evaluates allocation rules, identifies the
eligible inventory pool, and distributes inventory according to the
configured strategy. As demand is processed, allocation is based on
real-time availability rather than supply alone.

## Operational consideration

Choose rules, priorities, percentages, minimum quantities, and rebalance
timing to reflect business value and channel commitments. Validate the
resulting availability across segments after activation.

## Source note

The retrieved excerpt exposes the plan structure and initial strategy
details. Consult the IBM page for the complete configuration guidance.
