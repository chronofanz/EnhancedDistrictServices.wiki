We would like to ship goods from Warehouse A to Warehouse B, and prevent Warehouse B from shipping goods back to Warehouse A.  This is a typical situation where we want Warehouse A to act as an intermediate region-wide distribution node, and Warehouse B to act as a local node.  Without this mod, the game would sometimes try and ship goods from Warehouse B back to Warehouse A.

To setup this one way shipment, simply add Warehouse B's building id to Warehouse A's Outgoing Supply Chain policy.
