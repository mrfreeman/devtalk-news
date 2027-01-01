Medusa published version 2.25.9 on December 31. The GitHub release notes highlight a change to manual order allocation. In Medusa Admin, the form now checks all requested quantities against available stock at the selected location before it can be submitted. The implementation also distinguishes a known quantity of zero from a missing stock value.

This matters when staff edit a multi-item order and then assign inventory to it manually. Suppose a warehouse has ten units of one item and zero of another. If both lines request one unit, changing the first line should leave the shortage on the second line visible and keep submission blocked. The previous form could lose an item's error when another line was edited.

Teams with a customized admin can use that two-line order to test the upgrade. In a multi-warehouse setup, include a second location with enough stock and verify that changing locations recalculates both lines. Keep handling a failed allocation after submission as well. Inventory can change between the time the form loads and the time the request reaches the server.

https://github.com/medusajs/medusa/releases/tag/v2.25.9
