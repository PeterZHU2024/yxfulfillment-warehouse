# How to Check Duplicate Orders Before Connecting a China 3PL

When a store sends an order to a China 3PL, a network timeout can make the store retry even though the warehouse already received it. Agree on a stable order ID that both systems recognize. Check whether the warehouse uses it to prevent a second pick ticket and a second inventory reservation.

In a test store, send the same order twice and verify that there is still one warehouse order with the correct SKU and quantity. Then see how an address correction or cancellation is handled before picking starts. Save the expected results with your integration handoff so the same checks can be rerun after an update.

[Read the full China sourcing and 3PL fulfillment guide](https://yxfulfillment.blogspot.com/2026/12/how-to-source-products-from-china-and.html).
