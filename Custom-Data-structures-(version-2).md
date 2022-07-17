Flavour notes (also known as aroma) are determined by certain chemical compounds. Each chemical compound has an aroma, and a food item (such as apples) or status of the food (roast) are made up of many aromatic compounds.

Despite the distinct aroma a herb or spice might have, it will contain many aroma compounds, though some may be more predominate than others. For example, coriander seed is both flowery (due to linalool) and lemony (due to citral).

**However, the datasources from foodb.ca has been discovered, and as such, the custom data structures in our json files has evolved.**

A structure for a food item (e.g. tomato, basil, cinnamon) will be informed by processing the Compound.json file and the Food.json file by a custom python file.

### Step 1 

Create columns based on the "name" variable (or the "id" variable) from Compound.json in a new csv file. We only care about those that are in the klass of flavonoids.

### Step 2

Create rows based on the "name" variable (or the "id" variable) from Food.json.

### Step 3

Analyze the "description" variable for the name of the foods (without cap sensitivity) that are in the klass of flavonoids.

For example, we can get "lowbush blueberry" and "highbush blueberry" from the variable:

`{"id":4,"public_id":"FDB000004","name":"Cyanidin 3-(6''-acetyl-galactoside)","state":null,"annotation_quality":"low","description":"Constituent of the leaves of Nymphaea alba [CCD]. Cyanidin 3-(6''-acetyl-galactoside) is found in lowbush blueberry and highbush blueberry.","cas_number":"350602-26-5","moldb_smiles":"[H][C@]1(COC(C)=O)O[C@@]([H])(OC2=CC3=C(O)C=C(O)C=C3[O+]=C2C2=CC=C(O)C(O)=C2)[C@]([H])(O)[C@@]([H])(O)[C@@]1([H])O","moldb_inchi":"InChI=1S/C23H22O12/c1-9(24)32-8-18-19(29)20(30)21(31)23(35-18)34-17-7-12-14(27)5-11(25)6-16(12)33-22(17)10-2-3-13(26)15(28)4-10/h2-7,18-21,23,29-31H,8H2,1H3,(H3-,25,26,27,28)/p+1/t18-,19+,20+,21-,23-/m1/s1","moldb_mono_mass":"491.1189512","moldb_inchikey":"HBXXDBKJLPLXPR-DLBZZEGUSA-O","moldb_iupac":"3-{[(2S,3R,4S,5R,6R)-6-[(acetyloxy)methyl]-3,4,5-trihydroxyoxan-2-yl]oxy}-2-(3,4-dihydroxyphenyl)-5,7-dihydroxy-1lambda4-chromen-1-ylium","kingdom":"Organic compounds","superklass":"Phenylpropanoids and polyketides","klass":"Flavonoids","subklass":"Flavonoid glycosides"}
`

Then we populate the table in a binary fashion to show whether that compound exists or not.

,4 (flavor_id),13,4147,...

189 (lowbush),1,0,1,...

191 (highland),1,0,0,...

Note that not all foods will have flavonoids connecting to it.

### Step 4

Use the file to inform the program of flavour pairings. 

### Step 5 (with more data)

Instead of binary, we have strength or make up inside each food (which flavours are stronger and weaker) 