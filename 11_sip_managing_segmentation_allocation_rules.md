# Managing inventory segmentation allocation rules

**Product:** IBM Sterling Intelligent Promising (SIP)\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/sip?topic=inventory-managing-segmentation-allocation-rules)

## Overview

Segmentation allocation rules control how inventory is distributed to
appropriate segments. They can also define unsegmented inventory as a
secondary source for custom segment types.

When both segment type and segment are undefined, inventory is
recognized as unsegmented.

## Managing segments

The IBM page notes that the Order Hub user interface and Segment
management APIs can be used to create, edit, and delete segments.
Segments must be defined before they are used for transactional
processing.

## Allocation strategy

Segmentation allocation rules define the allocation strategy and
percentage assigned to each segment. Creating rules can automatically
redistribute inventory according to segment definitions and priorities.

For example, a business might allocate a larger share of inventory to a
vendor and a smaller share to a web channel, while ranking the vendor at
a higher priority so it receives inventory when new stock arrives.

## Source note

Consult IBM's source for the complete rule conditions and the linked
procedures for creating and updating allocation rules.
