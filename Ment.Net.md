# Ment.Net(layers)

The Ment.Net object is a glorified container for layers. There are many ways to interact and use the network through the object.

## Constructor
The constructor takes two argument "layers" and "optimizer". This is an array of layer objects that define how your network behaves.
The optimizer is a string that defines which optimizer to use. Currently there is only 'SGD' which is the default. Here is an example on making a simple network

`new Ment.Net([  `  
`new Ment.FC(1,2),`  
`new Ment.Sig(),`  
`new Ment.FC(2,1)`  
`]);`



## Setting parameters
Some parameters can be set like learning rate and batch size.
<br>
`net.learningRate = 0.1; net.batchSize = 3;`
<be>


## Training
The network is trained on one-dimensional arrays. If you want to input an image format it like this, [r,r,r,g,g,g,b,b,b,b] not like [r,g,b,r,g,b]. You train with the train function.
`net.train(input array,expectedOutputArray);`  
`net.train([1,2,3],[4,5,6]);`

## Predicting / Forwarding / Propogating
There is a simple one-liner to forward data and get the output.   
This function returns a **Copy** of the last layers output so it's okay to make changes to it.  
`net.forward(inputarray);// [1,2,3]`  

## Accessing the layers
The layers are stored in a property called 'layers' You access them like so.  
`net.layers; // [FC(),Sig(),FC()]`  

## Editing the layers
You are free to add or remove layers as you see fit. BUT (big butt!) you must **ALWAYS**  
call the "connectLayers" function after editing the layers to connect them again.  
This function won't break anything no matter when you call it. 
`net.layers.push(FC())`  
`net.connectLayers()`  

## In and out data arrays
The net object has in and out data properties which are just references to the first and last layers in and out arrays.  
To access these arrays do this.
`net.inData`  
`net.outData`  

## mutate(rate, intensity)
This function randomly changes trainable parameters in every layer. This can be useful in implementing "genetic algorithms"  
`net.mutate(mutation rate, intensity)`    
For clarification the intensity is how much a parameter COULD change.  


## save / load
You can save models for later use with the save function  
`net.save(); //returns json string of model`  
`net.save(true, 'model.json');// returns json AND attempts to save file to your device.`  

The json strings can be used to load models.

`let net = Ment.load(savedjsonstring); //the network is loaded back in`




