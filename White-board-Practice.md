# Steps 
1. Problem Domain
2. I/O
3. Visualization
4. Algorithm: no code
5. Pseudo Code: should be able to write code almost perfectly given this step.
6. Code
7. Testing: run real values and try to break it.
8. Efficiency
(white board 

## If you get stuck, ask:
* Could you tell me the function signature?

***

08/15/2019 - Susanna
* If you rock the interview, the interviewer will make it more challenging. 
* Label sections: Problem Domain, I/O, Visualization, ect..
* Refer back to visualization to catch potential bugs

***

Q: Write function that takes in an array that takes in animal names and it returns an array that added 'isCute' to the function. Use a template literal and .map.

[squirrel, peacock, maramaduke, leopard] -------> [squirrel is cute, peacock is cute, maramaduke is cute, leopard is cute]

//define variables!
//create animalArray with animal names in strings.
//declare a new array named cuteArray.
//iterate over animalArray.
//Adding ' is cute.' to the end of each animal.
//.map will return my new array. 

let animalArray = ['squirrel', 'peacock', 'maramaduke', 'leopard'];
let cuteArray = [];
const result = animalArray.map(animal => `${animal} is cute.`)
console.log(result);


