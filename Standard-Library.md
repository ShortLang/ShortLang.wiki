Welcome to the documentation for the standard library of ShortLang. This concise yet powerful language comes equipped with a range of functions to enhance your coding experience. Below are all the built-in functions you might need.


# Functions

## $A <br> 
Prints to stdout with a newline at the end.
## $$A <br> 
Prints to stdout without a newline at the end.
## abs(A) <br> 
Returns the absolute value of A.
## args() <br> 
Returns the command-line arguments given to the program.
## ceil(A) <br> 
Rounds up to the next integer.
## chr(A) <br> 
Returns the ascii value of A.
## env [3 overloads]
- ### env() <br> 
	Gets all the environment variables as an array of key-value pairs.
- ### env(A) <br> 
	Gets the value of the specified environment variable.
- ### env(A, B) <br> 
	Sets the value of the specified environment variable.
## exit [2 overloads]
- ### exit() <br> 
	Terminates the program with exit code 0.
- ### exit(A) <br> 
	Terminates the program with the specified exit code.
## fib(A) <br> 
Returns the nth fibonacci number.
## floor(A) <br> 
Rounds down to the previous integer.
## flt(A) <br> 
Tries to convert A to a float, returns an error if it fails.
## gcd(A, B) <br> 
Returns the greatest common divisor of A and B.
## inp [2 overloads]
- ### inp() <br> 
	Read a line from stdin.
- ### inp(A) <br> 
	Read a line from stdin, with a prompt.
## int(A) <br> 
Tries to convert A to an integer, returns an error if it fails.
## isprime(A) <br> 
Checks whether A is a prime.
## lcm(A, B) <br> 
Returns the least common multiple of A and B.
## len(A) <br> 
Returns the length of A.
## lprime(A) <br> 
Finds the previous prime number.
## nprime(A) <br> 
Finds the next prime number.
## open(A) <br> 
Opens a file.
## ord(A) <br> 
Returns the character associated with the ascii value of A.
## prime(A) <br> 
Returns the nth prime number.
## rnd [3 overloads]
- ### rnd() <br> 
	Returns a random number.
- ### rnd(A) <br> 
	Returns a random number between 0 and A.
- ### rnd(A, B) <br> 
	Returns a random number between A and B.
## rng [2 overloads]
- ### rng(A) <br> 
	Returns an array with values from 0 to A.
- ### rng(A, B) <br> 
	Returns an array with values from A to B.
## root(A, B) <br> 
Calculates the nth root of A.
## round [2 overloads]
- ### round(A) <br> 
	Rounds to the nearest integer.
- ### round(A, B) <br> 
	Rounds to the specified precision.
## run(A) <br> 
Executes a shell command.
## sqrt(A) <br> 
Calculates the square root of A.
## str(A) <br> 
Converts a value to a string.
## type(A) <br> 
Returns the type of A.

<hr>

# Methods

## array

- ### clear() <br> 
	Removes all the elements from the array or string.
- ### join(A) <br> 
	Flattens an array a single value string, placing a given separator between each element.
- ### max() <br> 
	Finds the largest element in the array.
- ### min() <br> 
	Finds the smallest element in the array.
- ### mul() <br> 
	Calculates the product of all the values of the array.
- ### pop() <br> 
	Pops the last element and returns it.
- ### push(A) <br> 
	Pushes a value to the end of the array or string.
- ### sort() <br> 
	Sorts the array.
- ### sub() <br> 
	Subtracts all the elements from the first one.
- ### sum() <br> 
	Calculates the sum of all the values inside an array.
- ### type() <br> 
	Returns the value type.
## bool

- ### type() <br> 
	Returns the value type.
## file

- ### a(A) <br> 
	Appends the contents to the file.
- ### r() <br> 
	Reads everything from the file.
- ### type() <br> 
	Returns the value type.
- ### w(A) <br> 
	Writes the contents to the file.
## float

- ### cos() <br> 
	Computes the cosine.
- ### cot() <br> 
	Computes the cotangent.
- ### csc() <br> 
	Computes the cosecant.
- ### sec() <br> 
	Computes the secant.
- ### sin() <br> 
	Computes the sine.
- ### tan() <br> 
	Computes the tangent.
- ### type() <br> 
	Returns the value type.
## int

- ### cos() <br> 
	Computes the cosine.
- ### cot() <br> 
	Computes the cotangent.
- ### csc() <br> 
	Computes the cosecant.
- ### sec() <br> 
	Computes the secant.
- ### sin() <br> 
	Computes the sine.
- ### tan() <br> 
	Computes the tangent.
- ### type() <br> 
	Returns the value type.
## nil

- ### type() <br> 
	Returns the value type.
## str

- ### clear() <br> 
	Removes all the elements from the array or string.
- ### pop() <br> 
	Pops the last element and returns it.
- ### push(A) <br> 
	Pushes a value to the end of the array or string.
- ### split(A) <br> 
	Returns an array containing the substrings of a string, separated by specified character.
- ### type() <br> 
	Returns the value type.
