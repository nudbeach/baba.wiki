According to MNS guide on portal (https://www.alibabacloud.com/help/doc-detail/28613.htm), The structure of monitoring events from CMS looks like below

`CMS --(1. provide events)-> Queue on MNS <-(2. consume events)-- User clients`

but for now, #1 is not allowed at any intl regions and Event Subscription configuration is not available

