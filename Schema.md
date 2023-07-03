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