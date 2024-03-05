# Standard Library Documentation

Welcome to the documentation for the standard library of ShortLang. This concise yet powerful language comes equipped with a range of functions to enhance your coding experience. Below are all the built-in functions you might need.
<br/>
<hr>

- ### $A <br> 
	Prints to stdout with a newline at the end.

<hr>

- ### $$A <br> 
	Prints to stdout without a newline at the end.

<hr>

- ### abs(A) <br> 
	Returns the absolute value of A.

<hr>

- ### args() <br> 
	Returns the command-line arguments given to the program.

<hr>

- ### ceil(A) <br> 
	Rounds up to the next integer.

<hr>

- ### chr(A) <br> 
	Returns the ascii value of A.

<hr>

- ### env [3 overloads]
	- ### env() <br> 
		Gets all the environment variables as an array of key-value pairs.
	- ### env(A) <br> 
		Gets the value of the specified environment variable.
	- ### env(A, B) <br> 
		Sets the value of the specified environment variable.

<hr>

- ### exit [2 overloads]
	- ### exit() <br> 
		Terminates the program with exit code 0.
	- ### exit(A) <br> 
		Terminates the program with the specified exit code.

<hr>

- ### fib(A) <br> 
	Returns the nth fibonacci number.

<hr>

- ### floor(A) <br> 
	Rounds down to the previous integer.

<hr>

- ### flt(A) <br> 
	Tries to convert A to a float, returns an error if it fails.

<hr>

- ### gcd(A, B) <br> 
	Returns the greatest common divisor of A and B.

<hr>

- ### inp [2 overloads]
	- ### inp() <br> 
		Read a line from stdin.
	- ### inp(A) <br> 
		Read a line from stdin, with a prompt.

<hr>

- ### int(A) <br> 
	Tries to convert A to an integer, returns an error if it fails.

<hr>

- ### isprime(A) <br> 
	Checks whether A is a prime.

<hr>

- ### lcm(A, B) <br> 
	Returns the least common multiple of A and B.

<hr>

- ### len(A) <br> 
	Returns the length of A.

<hr>

- ### lprime(A) <br> 
	Finds the previous prime number.

<hr>

- ### nprime(A) <br> 
	Finds the next prime number.

<hr>

- ### open(A) <br> 
	Opens a file.

<hr>

- ### ord(A) <br> 
	Returns the character associated with the ascii value of A.

<hr>

- ### prime(A) <br> 
	Returns the nth prime number.

<hr>

- ### rnd [3 overloads]
	- ### rnd() <br> 
		Returns a random number.
	- ### rnd(A) <br> 
		Returns a random number between 0 and A.
	- ### rnd(A, B) <br> 
		Returns a random number between A and B.

<hr>

- ### rng [2 overloads]
	- ### rng(A) <br> 
		Returns an array with values from 0 to A.
	- ### rng(A, B) <br> 
		Returns an array with values from A to B.

<hr>

- ### root(A, B) <br> 
	Calculates the nth root of A.

<hr>

- ### round [2 overloads]
	- ### round(A) <br> 
		Rounds to the nearest integer.
	- ### round(A, B) <br> 
		Rounds to the specified precision.

<hr>

- ### run(A) <br> 
	Executes a shell command.

<hr>

- ### sqrt(A) <br> 
	Calculates the square root of A.

<hr>

- ### str(A) <br> 
	Converts a value to a string.

<hr>

- ### type(A) <br> 
	Returns the type of A.

<hr>

