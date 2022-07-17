Flavour notes (also known as aroma) are determined by certain chemical compounds. Each chemical compound has an aroma, and a food item (such as apples) or status of the food (roast) are made up of many aromatic compounds.

Despite the distinct aroma a herb or spice might have, it will contain many aroma compounds, though some may be more predominate than others. For example, coriander seed is both flowery (due to linalool) and lemony (due to citral).

Because of this nature, the data structure for a food item (herb or spice) would be the following:

* Name (string)
* > Food Type (foodTypeUid)
* > Aroma 1 (aromaUid)
* > > Chemical Compound 1 (chemicalCompoundUid)
* > > Chemical Compound 2 (chemicalCompoundUid)
* > Aroma 2 (aromaUid)
* > > Chemical Compound 1 (chemicalCompoundUid)

A real example would be:

* Lemongrass
* > 001
* > 001
* > > 001
* > > 002
* > 002
* > > 002

***

For the chemical compound itself, we would have the following structure
* chemicalCompoundUid (numerical)
* > Name (string)
* > Flavour Family (string)
* > Chemical Structure (string)
* > Aroma (string)

A real example would be:

* 0001
* > Pinenes
* > Terpenes
* > C10H16
* > Pine needles and bark

