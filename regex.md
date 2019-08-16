https://regex101.com/

/ _regex goes here_ /g


-----> the g means global to find all the things
-----> the i means case INsensitive when looking for all the things


\s finds the space 

\w finds any letter or number

\d finds numbers

\D finds all !numbers

[] means find this or this or this...
[a-z] finds all lowercase letters

\sl\w+ finds all words that start with l

## Three Methods on REGEX

let str = 'my name if julie and I like cats..'

1. REGEX.test(str)
//returns true or false

2. str.match(REGEX)

3. str.replace(REGEX, thing to replace it with);
   let myRegEx = /\s/gi
   str.replace(myRegEx, 'MEOW'

------------------

How do we turn a string into an array?
It is a method on a string...
A: str.split()

------------------

Capture Group
/[bB]an(ana)?/g ------> might have ana at the end or might not. 
will select: banana Banana ban Ban

