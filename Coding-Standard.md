                                           ### Coding Standard For PEP-8 
# Naming Styles
when programming in Python, indentation is something that you will definitely use. However, you should be careful with it, as it can lead to syntax errors. The recommendation is therefore to use 4 spaces for indentation. For example, this statement uses 4 spaces of indentation:
if True:
    print("If works")
And also this for loop with print statement is indented with 4 spaces:
for element in range(0, 5):
    print(element)
When you write a big expression, it is best to keep the expression vertically aligned. When you do this, you'll create a "hanging indent".
Here are some examples of the hanging indent in big expressions, which show some variations of how you can use it:
1.	value = square_of_numbers(num1, num2,
2.	                       num3, num4)
3.	
4.	def square_of_number(
5.	     num1, num2, num3, 
6.	     num4):
7.	 return num1**2, num2**2, num3**2, num4**2
8.	
9.	value = square_of_numbers(
10.	              num1, num2,
11.	              num3, num4)

# How to Choose Names
Imagine you are storing a person’s name as a string, and you want to use string slicing to format their name differently. You could end up with something like this:
>>>
>>> # Not recommended
>>> x = 'John Smith'
>>> y, z = x.split()
>>> print(z, y, sep=', ')
'Smith, John'
This will work, but you’ll have to keep track of what x, y, and z represent. It may also be confusing for collaborators. A much clearer choice of names would be something like this:
>>>
>>> # Recommended
>>> name = 'John Smith'
>>> first_name, last_name = name.split()
>>> print(last_name, first_name, sep=', ')
'Smith, John'

# Not recommended
def db(x):
    return x * 2

# Recommended
def multiply_by_two(x):
    return x * 2
The same philosophy applies to all other data types and objects in Python. Always try to use the most concise but descriptive names possible.

# Code Layout
# Blank Lines
Surround top-level functions and classes with two blank lines. Top-level functions and classes should be fairly self-contained and handle separate functionality. It makes sense to put extra vertical space around them, so that it’s clear they are separate:
class MyFirstClass:
    pass


class MySecondClass:
    pass


def top_level_function():
    return None
Surround method definitions inside classes with a single blank line. Inside a class, functions are all related to one another. It’s good practice to leave only a single line between them:
class MyClass:
    def first_method(self):
        return None

    def second_method(self):
        return None

Below is an example of breaking before a binary operator:
# Recommended
total = (first_variable
         + second_variable
         - third_variable)
# Not Recommended
total = (first_variable +
         second_variable -
         third_variable)

# Indentation
Consider the following example:
x = 3
if x > 5:
    print('x is larger than 5')
The indented print statement lets Python know that it should only be executed if the if statement returns True. The same indentation applies to tell Python what code to execute when a function is called or what code belongs to a given class.
The key indentation rules laid out by PEP 8 are the following:
•	Use 4 consecutive spaces to indicate indentation.
•	Prefer spaces over tabs.
$ python3 code.py
  File "code.py", line 3
    print(i, j)
              ^
TabError: inconsistent use of tabs and spaces in indentation

# Not Recommended
var = function(arg_one, arg_two,
    arg_three, arg_four)

# Not Recommended
def function(
    arg_one, arg_two,
    arg_three, arg_four):
    return arg_one
Instead, it’s better to use a double indent on the line continuation. This helps you to distinguish between function arguments and the function body, improving readability:
def function(
        arg_one, arg_two,
        arg_three, arg_four):
    return arg_one
Where to Put the Closing Brace
•	Line up the closing brace with the first non-whitespace character of the previous line:
•	list_of_numbers = [
•	    1, 2, 3,
•	    4, 5, 6,
•	    7, 8, 9
•	    ]
•	Line up the closing brace with the first character of the line that starts the construct:
•	list_of_numbers = [
•	    1, 2, 3,
•	    4, 5, 6,
•	    7, 8, 9
•	]
You are free to choose which option you use. But, as always, consistency is key, so try to stick to one of the above methods.

# Comments
# Block Comments
PEP 8 provides the following rules for writing block comments:
•	Indent block comments to the same level as the code they describe.
•	Start each line with a # followed by a single space.
•	Separate paragraphs by a line containing a single #.
Here is a block comment explaining the function of a for loop. Note that the sentence wraps to a new line to preserve the 79 character line limit:
for i in range(0, 10):
    # Loop over i ten times and print out the value of i, followed by a
    # new line character
    print(i, '\n')
Sometimes, if the code is very technical, then it is necessary to use more than one paragraph in a block comment:
def quadratic(a, b, c, x):
    # Calculate the solution to a quadratic equation using the quadratic
    # formula.
    # There are always two solutions to a quadratic equation, x_1 and x_2.
    x_1 = (- b+(b**2-4*a*c)**(1/2)) / (2*a)
    x_2 = (- b-(b**2-4*a*c)**(1/2)) / (2*a)
    return x_1, x_2
# Inline Comments
•	Use inline comments sparingly.
•	Write inline comments on the same line as the statement they refer to.
•	Separate inline comments by two or more spaces from the statement.
•	Start inline comments with a # and a single space, like block comments.
•	Don’t use them to explain the obvious.
Below is an example of an inline comment:
x = 5  # This is an inline comment
Sometimes, inline comments can seem necessary, but you can use better naming conventions instead. Here’s an example:
x = 'John Smith'  # Student Name
Here, the inline comment does give extra information. However using x as a variable name for a person’s name is bad practice. There’s no need for the inline comment if you rename your variable:
student_name = 'John Smith'
Finally, inline comments such as these are bad practice as they state the obvious and clutter code:
empty_list = []  # Initialize empty list

x = 5
x = x * 5  # Multiply x by 5

# Documentation Strings
The most important rules applying to docstrings are the following:
•	Surround docstrings with three double quotes on either side, as in """This is a docstring""".
•	Write them for all public modules, functions, classes, and methods.
•	Put the """ that ends a multiline docstring on a line by itself:
•	def quadratic(a, b, c, x):
•	    """Solve quadratic equation via the quadratic formula.
•	
•	    A quadratic equation has the following form:
•	    ax**2 + bx + c = 0
•	
•	    There always two solutions to a quadratic equation: x_1 & x_2.
•	    """
•	    x_1 = (- b+(b**2-4*a*c)**(1/2)) / (2*a)
•	    x_2 = (- b-(b**2-4*a*c)**(1/2)) / (2*a)
•	
•	    return x_1, x_2
•	For one-line docstrings, keep the """ on the same line:
•	def quadratic(a, b, c, x):
•	    """Use the quadratic formula"""
•	    x_1 = (- b+(b**2-4*a*c)**(1/2)) / (2*a)
•	    x_2 = (- b-(b**2-4*a*c)**(1/2)) / (2*a)
•	
•	    return x_1, x_2

# Whitespace in Expressions and Statements
Surround the following binary operators with a single space on either side:
•	Assignment operators (=, +=, -=, and so forth)
•	Comparisons (==, !=, >, <. >=, <=) and (is, is not, in, not in)
•	Booleans (and, not, or)
Note: When = is used to assign a default value to a function argument, do not surround it with spaces.
# Recommended
def function(default_parameter=5):
    # ...


# Not recommended
def function(default_parameter = 5):
    # ...
# Recommended
y = x**2 + 5
z = (x+y) * (x-y)

# Not Recommended
y = x ** 2 + 5
z = (x + y) * (x - y)
You can also apply this to if statements where there are multiple conditions:
# Not recommended
if x > 5 and x % 2 == 0:
    print('x is larger than 5 and divisible by 2!')
In the above example, the and operator has lowest priority. It may therefore be clearer to express the if statement as below:
# Recommended
if x>5 and x%2==0:
    print('x is larger than 5 and divisible by 2!')
You are free to choose which is clearer, with the caveat that you must use the same amount of whitespace either side of the operator.
The following is not acceptable:
# Definitely do not do this!
if x >5 and x% 2== 0:
    print('x is larger than 5 and divisible by 2!')
list[3:4]

# Treat the colon as the operator with lowest priority
list[x+1 : x+2]

# In an extended slice, both colons must be
# surrounded by the same amount of whitespace
list[3:4:5]
list[x+1 : x+2 : x+3]

# The space is omitted if a slice parameter is omitted
list[x+1 : x+2 :]
# When to Avoid Adding Whitespace
The following list outlines some cases where you should avoid adding whitespace:
•	Immediately inside parentheses, brackets, or braces:
•	# Recommended
•	my_list = [1, 2, 3]
•	
•	# Not recommended
•	my_list = [ 1, 2, 3, ]
•	Before a comma, semicolon, or colon:
•	x = 5
•	y = 6
•	
•	# Recommended
•	print(x, y)
•	
•	# Not recommended
•	print(x , y)
•	Before the open parenthesis that starts the argument list of a function call:
•	def double(x):
•	    return x * 2
•	
•	# Recommended
•	double(3)
•	
•	# Not recommended
•	double (3)
•	Before the open bracket that starts an index or slice:
•	# Recommended
•	list[3]
•	
•	# Not recommended
•	list [3]
•	Between a trailing comma and a closing parenthesis:
•	# Recommended
•	tuple = (1,)
•	
•	# Not recommended
•	tuple = (1, )
•	To align assignment operators:
•	# Recommended
•	var1 = 5
•	var2 = 6
•	some_long_var = 7
•	
•	# Not recommended
•	var1          = 5
•	var2          = 6
•	some_long_var = 7

# Programming Recommendations
Don’t compare Boolean values to True or False using the equivalence operator. You’ll often need to check if a boolean value is True or False. When doing so, it is intuitive to do this with a statement like the one below:
# Not recommended
my_bool = 6 > 5
if my_bool == True:
    return '6 is bigger than 5'
The use of the equivalence operator, ==, is unnecessary here. bool can only take values True or False. It is enough to write the following:
# Recommended
if my_bool:
    return '6 is bigger than 5'
This way of performing an if statement with a boolean requires less code and is simpler, so PEP 8 encourages it.
Use the fact that empty sequences are falsy in if statements. If you want to check whether a list is empty, you might be tempted to check the length of the list. If the list is empty, it’s length is 0 which is equivalent to False when used in an if statement. Here’s an example:
# Not recommended
my_list = []
if not len(my_list):
    print('List is empty!')
However, in Python any empty list, string, or tuple is falsy. We can therefore come up with a simpler alternative to the above:
# Recommended
my_list = []
if not my_list:
    print('List is empty!')
While both examples will print out List is empty!, the second option is simpler, so PEP 8 encourages it.
Use is not rather than not ... is in if statements. If you are trying to check whether a variable has a defined value, there are two options. The first is to evaluate an if statement with x is not None, as in the example below:
# Recommended
if x is not None:
    return 'x exists!'
Don’t use if x: when you mean if x is not None:. Sometimes, you may have a function with arguments that are None by default. A common mistake when checking if such an argument, arg, has been given a different value is to use the following:
# Not Recommended
if arg:
    # Do something with arg...
This code checks that arg is truthy. Instead, you want to check that arg is not None, so it would be better to use the following:
# Recommended
if arg is not None:
    # Do something with arg...

Use .startswith() and .endswith() instead of slicing. If you were trying to check if a string word was prefixed, or suffixed, with the word cat, it might seem sensible to use list slicing. However, list slicing is prone to error, and you have to hardcode the number of characters in the prefix or suffix. It is also not clear to someone less familiar with Python list slicing what you are trying to achieve:
# Not recommended
if word[:3] == 'cat':
    print('The word starts with "cat"')
However, this is not as readable as using .startswith():
# Recommended
if word.startswith('cat'):
    print('The word starts with "cat"')
Similarly, the same principle applies when you’re checking for suffixes. The example below outlines how you might check whether a string ends in jpg:
# Not recommended
if file_name[-3:] == 'jpg':
    print('The file is a JPEG')
While the outcome is correct, the notation is a bit clunky and hard to read. Instead, you could use .endswith() as in the example below:
# Recommended
if file_name.endswith('jpg'):
    print('The file is a JPEG')


