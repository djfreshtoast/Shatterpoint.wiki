# Schema Documentation
## Unit

The unit table holds one row per unit in Shatterpoint. An example is Lord Maul. 
* unit_id: auto-incrementing PK
* unit_name: The name of the unit, on the unit card. Ex: Lord Maul
* unit_type: Primary, Secondary, or Supporting
* unit_era: "Clone Wars", "Galactic Civil War", or "Both"
* unit_persona: int that references the persona table. The persona concept ties different units that represent the same Star Wars character together. i.e. Anakin Skywalker and Darth Vader, or Padawan Ahsoka and Ahsoka Tano
