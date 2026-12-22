# Integration with IBM Sterling Intelligent Promising for enhanced pre-purchase experience

**Product:** IBM Sterling Order Management\
**Source:** [IBM
Documentation](https://www.ibm.com/docs/en/order-management?topic=integration-promising)

## Overview

Sterling Intelligent Promising provides omnichannel fulfillment
capabilities through services for order promising, real-time inventory
visibility, and optimized fulfillment decisions.

Sterling Selling and Fulfillment Suite can integrate with Sterling
Intelligent Promising for pre-purchase capabilities such as `Get EDD`
and `Get Checkout Shipment Plan`. Inventory availability is synchronized
into SIP to support these experiences.

## Integration flow

Inventory changes identified by the Real Time Availability Monitor
(RTAM) in Order Management are synchronized asynchronously to Sterling
Intelligent Promising. SIP can then use the inventory information for
estimated delivery dates and sourcing decisions.

## Enabling the integration

The documentation identifies these properties: -
`sip_integration.promising.syncNodeAvailability.enable` -
`sip_integration.promising.syncNodeAvailability.impl`

It also identifies supporting properties for the SIP base URL and
service/API configuration: - `sip_integration.promising.baseUrl` -
`sip_integration.promising.nodeAvailability.service` -
`sip_integration.promising.nodeAvailability.apiUrl`

## Availability synchronization

Synchronization occurs when RTAM raises
`REALTIME_AVAILABILITY_CHANGE_LIST`. The page lists these triggers: -
RTAM Full Sync. - RTAM Activity Sync. - RTAM Quick Sync. -
`monitorItemAvailablity` API.

Order Management provides the
`com.yantra.shared.sip.SIPNodeAvailabilitySync` interface for publishing
node availability events and an out-of-the-box reference implementation,
`com.ibm.iv.adapter.SIPNodeAvailabilitySyncDefaultImpl`.

## Source note

Refer to IBM's current page for the remaining implementation details and
exact configuration guidance.
