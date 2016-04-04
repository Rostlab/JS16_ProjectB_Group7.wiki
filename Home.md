Welcome to the JS16_ProjectB_Group7 wiki!

# Usage of the packet

### copy prediction files

the packet requires two json files for the predictions and for the attribute contributions. To do so go on the directory where the program will run and do 

`
cp <path-to-node_modules>/gotarffplod/top.json ./
cp <path-to-node_modules>/gotarffplod/attribute_contribution.json ./
cp <path-to-node_modules>/gotarffplod/predictions.json ./
`

### init data structures

after require, we will need to init the data structures.

`
gotarffplod.init();
`

now we are ready to use all the functionality. This example shows how to get all the plods and prints one of them

`
var chars = gotarffplod.getAllCharPredictions();
console.log(chars['edmure tully']);
`