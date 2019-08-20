https://repl.it/@ncarignan/ins-and-outs

// Ins, outs, and your extras (what else does it do)


// Input(string)
// Output(boolean)
// tests to see if the regex matches
const reg = /a/;
const input = 'cat' // string
const output = reg.test('cat'); // output === boolean
console.log(output);

const string = 'cat bat'; // string
const input2 = /a/; // regex
const output2 = string.match(input2); // [ 'a', index: 1, input: 'cat bat', groups: undefined ]
// array, with some key value pairs too
console.log(output2); 

// forEach
const original = ['a', 'b', 'c'];
const input3 = function(){}; // input of "forEach" is a function, callback function
// Extra : call the input function on each element in the array FULL STOP
original.forEach(input3);

// forEach
const original3 = ['a', 'b', 'c'];
const input4 = function(a,b,c){return 2}; // input of "forEach" is a function, callback function
// Extra : call the input function on each element in the array and sticks the return in a new array FULL STOP
const output3 = original.forEach(input4); //[2, 2, 2]

// forEach, map callback
const original2 = ['a', 'b', 'c'];
const inputVal = original2[0];
const inputIdx = 0;
const inputArr = original2;
const callback = function(val, idx, arr){
  return [val, idx, arr];
}
const output3 = callback(inputVal, inputIdx, inputArr); // [ 'a', 0, [ 'a', 'b', 'c' ] ] exactlyu what is in the return statement
console.log(output3);