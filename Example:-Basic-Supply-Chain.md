Note that this example really micro-manages where shipments are sent to.  In most cases, however, it is sufficient to simply specify that incoming and outgoing district restrictions to industrial districts.

[[https://github.com/chronofanz/EnhancedDistrictServices/blob/master/Images/basic_supply_chain_1.jpg|alt=basic_supply_chain_1]]

In this example, I have a greenhouse (id = 17995) that has a Supply Chain Out restriction to a barn (id = 13651).  This greenhouse will only ship grain to that barn.

[[https://github.com/chronofanz/EnhancedDistrictServices/blob/master/Images/basic_supply_chain_2.jpg|alt=basic_supply_chain_2]]

That barn (id = 13651) in turn receives shipments only from 3 greenhouses (including id = 17995) and only ships that grain to the 6 flour mills whose ids are listed as a comma-delimited list in the Supply Chain Out field.

[[https://github.com/chronofanz/EnhancedDistrictServices/blob/master/Images/basic_supply_chain_3.jpg|alt=basic_supply_chain_3]]

Here is a warehouse that serves as a distribution node in this supply chain.  Shipments of food are accepted only from the 6 flour mills, but is able to serve regular RCI buildings in 5 districts.

