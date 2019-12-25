This Enhanced District Services mod is a mod for Cities Skylines that allows more granular control of services and supply chains.  Previous other mods including the Enhanced Hearse AI, Service Vehicle Managers, and District Service Limit have enabled users to restrict local services to their home district, to prevent these services from servicing far away districts. This Enhanced District Services mod extends this functionality in the following ways:

* Allow users to allow services to serve multiple districts, including specific Campus, Park, and Industrial districts, including or excluding their home district.
* (Industries only) Allow users to restrict shipments between specific buildings as identified by their building ids.
* (Industries only) Allow users to restrict incoming shipments from specified districts.
* (Industries only) Allow users to restrict incoming shipments from or outgoing shipments to outside connections.
* (Industries only) Allow users to control the amount of traffic from outside connections.
* (Industries only) Allow users to reserve a percentage of goods to serve the user-specified districts or buildings.  Excess goods are sold to buildings in other districts or outside connections.

#### Buildings supported by this mod

* Police Stations & Prisons
* Fire Stations
* Medical Centers and Hospitals
* Cemeteries and Crematoriums
* Landfills and Incinerators
* Elementary and Secondary Schools
* Road maintenance depot
* Disaster Response Unit (Natural Disasters)
* Pumping Service (Natural Disasters)
* Large and Small Shelter (Natural Disasters)
* Helicopter Depots (Natural Disasters)
* Park Maintenance Building (Parklife)
* Post Offices (Industries)
* Extracting and Processing Buildings (Industries)
* Special Factories and Warehouses (Industries)

#### Incompatible Mods

Basically any other mod that tries to limit services to a district, or tries to improve matching of services to demand.

* Enhanced Hearse AI
* Service Vehicle Managers
* District Service Limit
* More Effective Transfer Manager

#### Recommended Mods

There are plenty of great and compatible mods, but in particular I will also recommend users use the Optimised Outside Connections 2.0 to deal with cargo trains clogging up the railways.

#### How to use the mod?

* Draw your districts with the base game's Paint District tool.
* Press Ctrl-D to toggle the policy tool on/off.  (Users can override the hotkey in the mod settings.)  The policies remain in effect when the policy tool is off.
* Click on a service building to configure service (and possibly supply chain) policies:

[[https://github.com/chronofanz/EnhancedDistrictServices/blob/master/Images/basic_usage_1.jpg|alt=basic_usage_1]]

1. BuildingId: The unique id of the building.  You can also enter a valid building id to select that building's policies.
2. All Local Areas: If selected, all local areas are serviceable and Supply Chain Out and District restrictions are ignored.
3. All Outside Connections: (Industries only) If selected, then shipments to outside connections are allowed.
4. Supply Reserve: (Industries only) Default 100.  Specifies the percentage of goods reserved to serve specified supply chain out and districts restrictions.  Excess goods is sold to other districts or outside connections.
5. Supply Chain In: (Industries only) If specified, then incoming shipments are restricted to this comma-delimited list of building ids.  Otherwise, this building is free to receive shipments from any source.
6. Supply Chain Out: (Industries only) If specified, then outgoing shipments are restricted to this comma-delimited list of building ids.  If All Local Areas is selected, this policy is ignored.  If not specified, then District restrictions are applied instead.
7. Districts served: The districts selected in this dropdown menu will be serviced by this building, provided that All Local Areas and Supply Chain Out is not specified.

[[https://github.com/chronofanz/EnhancedDistrictServices/blob/master/Images/basic_usage_2.jpg|alt=basic_usage_2]]