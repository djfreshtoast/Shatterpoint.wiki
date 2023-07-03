# Schema Documentation
## Unit

The unit table holds one row per unit in Shatterpoint. An example is Lord Maul. 
* unit_id: auto-incrementing PK
* unit_name: The name of the unit, on the unit card. Ex: Lord Maul
* unit_type: Primary, Secondary, or Supporting
* unit_era: "Clone Wars", "Galactic Civil War", or "Both"
* unit_persona: int that references the persona table. The persona concept ties different units that represent the same Star Wars character together. i.e. Anakin Skywalker and Darth Vader, or Padawan Ahsoka and Ahsoka Tano

## Unit Group

The unit_group table holds unit groups, equivalent to a single product (i.e. the Core Set)
* unit_group_id - Varchar PK, this should be equivalent to the product code (i.e. SWP03 for the Twice the Pride pack)
* unit_group_name - Name of the product in full - i.e. Twice the Pride, Count Dooku Squad Pack
* unit_group_released - BIT column - 0 means the product is not yet available for purchase. Once the release date of the product passes, this should be changed to a 1

## Unit Group Assignment

The unit_group_assignment table ties units to unit_groups
* unit_id = foreign key to unit.unit_id
* unit_group_id = foreign key to unit_group.unit_group_id

## Persona

The persona table holds Persona definitions
* persona_id = auto-incrementing PK
* persona_name = A general name for a character (Anakin, Luke, etc)

## Primary Unit Attributes

The primary_unit_attributes table holds attributes of units with a unit_type of 'Primary'
* unit_id - a PK and FK to unit.unit_id
* force_points - a TINYINT that holds the # of force points the primary unit starts with (i.e. 3 for Lord Maul, 4 for Dooku)
* squad_points - a TINYINT that holds the primary unit's squad point allotment (i.e. 8 for Lord Maul, 7 for Dooku)

## Other Unit Attributes

The other_unit_attributes table holds attributes specific to non-primary units
* unit_id - a PK and FK to unit.unit_id
* points_cost - a TINYINT that contains the unit's points cost (i.e. 5 for Kalani, 4 for Bo-Katan)
