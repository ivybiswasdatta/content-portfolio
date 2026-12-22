# Integration with IBM Sterling Intelligent Promising for enhanced pre-purchase experience

**Product:** IBM Sterling Order Management System Software 10.0.0\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/order-management-sw/10.0.0?topic=integration-promising)

## Overview

Sterling Intelligent Promising provides omnichannel fulfillment
capabilities including order promising, real-time inventory visibility,
and optimized fulfillment decisions.

Sterling Order Management System Software can integrate with SIP for
pre-purchase capabilities such as `Get EDD` and
`Get Checkout Shipment Plan`, using synchronized inventory availability.

## Integration flow

Inventory changes identified by the Real Time Availability Monitor
(RTAM) in Order Management are synchronized asynchronously to SIP. SIP
uses this information to support estimated delivery dates and sourcing
decisions.

## Enabling properties

The page identifies: -
`sip_integration.promising.syncNodeAvailability.enable` -
`sip_integration.promising.syncNodeAvailability.impl`

It also identifies supporting properties: -
`sip_integration.promising.baseUrl` -
`sip_integration.promising.nodeAvailability.service` -
`sip_integration.promising.nodeAvailability.apiUrl`

## Synchronization triggers

Synchronization occurs when RTAM raises
`REALTIME_AVAILABILITY_CHANGE_LIST`. Listed triggers include RTAM Full
Sync, RTAM Activity Sync, RTAM Quick Sync, and `monitorItemAvailablity`
API.

The documented interface is
`com.yantra.shared.sip.SIPNodeAvailabilitySync`; the default
implementation is
`com.ibm.iv.adapter.SIPNodeAvailabilitySyncDefaultImpl`.

## Version note

This file reflects the retrieved 10.0.0 documentation page. Verify
property values and implementation details against the exact deployed
fix pack and IBM source before use.
