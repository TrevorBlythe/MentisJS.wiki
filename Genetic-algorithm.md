<h2> Implementing the genetic algorithm.</h2>
There are built in functions and classes that can make it easier to do this. 
<br><br><br>

1.
You need to make a "population", which is basically just a bunch of neural networks that compete to be the best at the task you give it. There is already an object in the library for this.

```javascript
let population = new Ment.Population(net_Layers, population_size, elitism, mutation rate, mutation_Intensity)
```
EX:
```javascript
let pop = new Ment.Population([new Ment.FC(3, 3), new Ment.FC(3, 9), new Ment.Sig(9)], 10, 3);
```
The only required parameter is Net Layers and Population Size.

<br><br><br>
2. Rate each Network. Test all the networks and give each of them a score. The highest-scored ones will go on to the next generation. The networks are stored in an array in the population object called "networks"
```javascript
for(var i = 0;i<pop.networks.length;i++){
      let net = pop.networks[i];
      net.score = //However good the network is at completing your task.
}
```

<br><br><br>

3. "breed" the best ones. There is an in-built function to do this that does it automatically. The networks will be compared by their score values and the worst ones will be replaced by the best ones with mutations.
```javascript
pop.cullAndBreed();
```
The score values all get automatically set to zero. 


<br><br><br>
4. Repeat steps 2 and 3
You will probably have to do this hundreds of times with a loop before any good results come in. 

<br><br><br>

<h2> Acessing the networks </h2>
The networks in a population are stored in a feild called "networks." This feild is an array of networks. After calling "cullAndBreed" The best networks are sorted near the beginning of the array.

<h2> Saving progress </h2>
This uses the same method as normal networks.\

```javascript
pop.networks[0].save(); //returns a string of the network.
```

<h2> Loading in a network to a population </h2>

```javascript
pop.networks[0].load(networkString);
```
