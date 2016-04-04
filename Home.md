Welcome to the JS16_ProjectB_Group7 wiki!

# Usage of the packet

after require, we will need to init the data structures.

`
gotarffplod.init();
`

now we are ready to use all the functionality. This example get all the plods and print one of them

`
var chars = gotarffplod.getAllCharPredictions();
console.log(chars['edmure tully']);
`

### getPlod
`
gotarffplod.getPlod('name');
`

given a name, returns his plod, if he is still alive.

returns undefined if the name does not exist or is a dead character 

### getTop
`
gotarffplod.getTop(num_top);
`

return num_top charachters with the highest PLOD.

The default value is 10 

### geTopPredicted
`
gotarffplod.getTopPredicted(num_top);
`

return num_top charachters with the highest predicted probability.

The default value is 10

### getAttrRank
`
gotarffplod.getAttrRank('attr_name');
`

return the current ranking of the specified attribute.

The ranking is how much the attribute is important for the prediction

### getAllCharPredictions
`
gotarffplod.getAllCharPredictions();
`

Return all the predictions of the alive characters in a map (name->plod)

### getAllAttrRanks
`
gotarffplod.getAllAttrRanks();
`

Return all the ranks of the attributes in a map (attr_name->rank)