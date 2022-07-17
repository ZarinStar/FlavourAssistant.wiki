A big, big thank you to foodb.ca for a wonderful source of data for this project. All data credit goes to that organization. 

Version from website: Pre-release 1.0, April 7 2020

## AccessionNumber

Not relevant (maybe?)

## Compound (*)

Relevant, information about the compounds

* id
* public_id
* name
* state
* annotation_quality
* description
* cas_number
* moldb_smiles
* moldb_inchi
* moldb_mono_mass
* moldb_inchikey
* moldb_iupac
* kingdom
* superklass
* klass
* subklass

## CompoundAlternativeParent (*)

Not always 1:1 relation to Compound.json

* id
* name
* compound_id
* creator_id
* updater_id
* created_id
* created_at
* updated_at

## CompoundExternalDescriptor

Not relevant

## CompoundOntologyTerm 

Unsure

## CompoundsEnzyme

Unsure

## CompoundsFlavor (*)

Note, this table links the two json files together: Compound.json and Flavor.json

* id
* compound_id
* flavor_id
* citations
* created_at
* updated_at
* updater_id
* source_id
* source_type

## CompoundsHealthEffect

Not relevant now, could be fun later in future versions

## CompoundsPathway

Unsure

## CompoundsSubstituent

Unsure

## CompoundSynonym 

Not relevant

## Content

The file was too big to open (3419MB/3.419 GB) in desktop applications, but gigasheet.com can help! However, not relevant.

* id
* source_id
* source_type
* food_id
* orig_food_id
* orig_food_common_name
* orig_food_scientific_name
* orig_food_part
* orig_source_id
* orig_source_name
* orig_content
* orig_min
* orig_max
* orig_unit
* orig_citation
* citation
* citation_type
* creator_id
* updater_id
* created_at
* updated_at
* orig_method
* orig_unit_expression
* standard_content
* preparation_type
* export

## Enzyme

Not relevant

## EzymeSynonym

Not relevant

## Flavor (*)

Looks like the flavour wheel we know and love (14 aroma types and 70 descriptors).

* id 
* name
* flavor_group
* category (always odor)
* created_at
* updated_at
* creator_id
* updater_id

## Food

Might be relevant

## FoodTaxonomy

Not relevant

## HealthEffect

Not relevant now, could be fun later in future versions

## MapItemsPathway

Empty file

## NcbiTaxonomyMap

Not relevant

## Nutrient

Not relevant

## OntologySynonym

Not relevant

## OntologyTerm

Not relevant (a dictionary for diseases, food processes, and other terms for health/food)

## Pathway

Not relevant (biochemical processes in the body)

## PdbIndentifier

Empty file

## Pfam

Empty file

## PfamMembership

Empty file

## Reference

Not relevant (academic sources)

## Sequence 

Empty file



