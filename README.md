# Code-Commit-Create-Python-GitHub
# PYTHON FOR ABSOLUTE BIGGENERS
```
https://colab.research.google.com/drive/1Xk4HRSOGKB_KazbJMOdPlMy8Jv4eSTn9?usp=sharing
```
### 1. print()
### 2. SEP AND END
### 3. Escape charectors
### 4. print *
### 5. comments
### 6. Errors


# VARIABLES AND DATA TYPES
1 assigning values
```
__Habit: when code confuse you . trace the code line by line and write values in table
```
2.Multiple assignment and swap

3. Naming rules
   cannot start with a digit
   no spaces. use an underscore instead
   python keywords(class, if, for , True..) are reserved
   Names are case-sensitive
   no hypehn, python read as subtraction
   Age,age both are 2 variables
```
**Good style: use meaningful, lowercase names with underscores(snake_case):marks_total not mt or x1. camelCase, Pascal_case
```
Data types:
  int, float, str, bool

type(): provides the data type name
```
print(type(21))
print(type(False))
print(type("21"))

<class 'int'>
<class 'bool'>
<class 'str'>
```
## Operations, input & type conversions

  Addition +
  Subtraction -
  multiplication *
  Division /
  Floor division //  --> the whole number part, decimals throw away
  modulus %  --> Remainder

  ### // and % in real life
    Time: 125 Min = 125//60  hours and 125 % 60 minuites
    Even or Odd  = n % 2
    Last digit = n % 10 gives last digit of a number

  ### Precedence and shortcut operators
    BODMAS --> left to right
    ORDER: (), **Exponential power, / , * ,  //, %, + , -
    print(2 ** 3  ** 2 )---> this is the exception case right to left
    512
    When unsure, add brackets. they make code clearer too.
    count +=5  --> indicates count = count + 5

  ### Simple intrest calculator
    SI = P * T * R / 100

  ## COMPARISON OPERATORS
    Gives output as BOOL:- True/False
    <, >, == , !=, >=, <=,
    in --> membership operator
  
  ## Combining conditions 
    and, or , not
  ## input()
    To provide the input at runtime.
    it always receive as string<class, 'str'>, even if you provide number also.
    Use type conversion to work on further operations.
  ## Changing one type into another
    int("42")  --> str to int conversion
    int()
    sloat()
    str()
    int() on a float
    round() --> round(9.99)  --> 10
    text vs numbers --> "5" + "5"  vs int("5")+ int("5")
# String: working with texts
  ## Indexing
    Stirng is a sequence of charencters. Each one has and INDEX. counting start at 0.
    Positive index: left start at 0
    Negative index: right starting at -1
    word = "PYTHON"
    word[0] --> P
    word[1] --> Y
    word[-1] or word[len(word)-1] --> N
    len(word)--> Gives number of charecters
  ## SLICING
    word[sart:stop:step]
    word[0:3]
    word[ : :-1] --> reverse entire text
    stop index is never included. 
    Leave start empty= from the beginning, leave stop empty= till the ending
  ## JOINING TEXT
    Concatenation --> "" + ""
    Repetition --> "=" * 3
  ## STRING METHODS
    .upper() / .lower()
    .strip() --> remove spaces at both end
    .replace(a, b)  --> Replaces a with b
    .count(x) --> counting x count in the string
    .find(x) --> index where x first appears (-1 if absent)
    .title() --> Each work first letter changed as CAPITAL.
    .isdigit() --> digit validation
    .isalpha() --> char validation
    .isalnum() --> char digit validation
    .startswith("ABC") --> True/False
    .endswith("*.csv") --> True/False

    split() join()

  ## Strings are immutable
    not allowed to change any string
```
pythontutor.com  --> for code execution visualization (frames, objects)
```

  ## f-Strings
    print(f"{name})

## Presentaion slide:
```
https://docs.google.com/presentation/d/1LgOI1s6z9zNUd0MnhGEMIhFRmZllBYd8zPJ2_Y4vjqw/edit?usp=sharing
 ```
## worksheet slide: 
``` 
https://colab.research.google.com/drive/1STC7TkVoO6WWPRKODbrEN6Jzf4NscZ1I?usp=sharing
```


# Conditions: making decisions
  1. if/else--> Python expects indented block, if condition ends with __colon__.else runs when conditon is __False__.
  ```
  is_raining = False
  if is_raining:
    print("take umbrella")
  else:
    print("wear sunglasses")
  ```
  2. Nested if possible
  3. elif
  4. python checks from top to bottom and condition satisfied runs only that True block. The rest are skipped.
  5. *ORDER MATTERTS* With elif, only the first **True** branch runs. Put the strictest(Highest) condition first.
  6. Combining conditions is possible.
  7. one line if/else
      ``` value_if_true if condition else value_if_false ```
# Loops: repeating work
  1. for loop tells python to repeat a block of code. Each round is called an **Iteration**.
  2. range() --> can be used to provide input. ``range(start,stop,step)``
  3. Loop condition end with **colon** and body is **indented**
      ```
      number = range(3)
      iterator=iter(number)

      print(next(iterator))
      print(next(iterator))
      print(next(iterator))
      print(next(iterator))
      output:
      0
      1
      2
      ---------------------------------------------------------------------------
      StopIteration                             Traceback (most recent call last)
      /tmp/ipykernel_1306/1442926169.py in <cell line: 0>()
            5 print(next(iterator))
            6 print(next(iterator))
      ----> 7 print(next(iterator))

      StopIteration: 
      ```
    ## Accumulator pattern
      +=  keep on adding the total value.
    ## String input to loop
       ``for i in "python":
            print(i)```
    ## countdown
      count values down ``range(10,0,-1)``

    ## Nested loop.
      Inner loop runs **completely** for every singel round of outer loop.
  
  # WHILE LOOP
    ``while condition: checks the condition before every round``

  # CONTINUE
    Skipping the particular iteration loop
    ```
    for i in range(1,11):
      if i ==5:
        continue
      print(i)
    ```  
  # BREAK
    ```
    for i in range(1,11):
      if i ==5:
        BREAK
      print(i)
    ```
    ```
    import random
    secret = random.randint(1,20)
    attempts = 0
    while True:
      guess = int(input("guess (1-20):"))
      attempts += 1
      if guess < secret:
        print(" Too low!")
      elif guess > secret:
        print("too high")
      else:
        print(f"Correct {attempts} attempts.")
        break
    ```
# Colletions: storing many values
  ## Lists:
    Lists are used to store multiple items in a single variable.
    any types it can hold, even mixed.
    indexing and slicing work exactly like strings.
    analogy: a train starting at **index 0 **
    `` list = ["a", 12, "banana", True] ``
    unlike sstrings, lists are mutable: you can chagne them in place
    sum(), max(),min(), len(), marks.sort(), marks.sort(reverse=True),
    iterable in loops
    [expression for item in sequence if condition]


  ## Tuples
    use for fixed data: cooridantes, RGB colours, date of birth.
    written with round brackets().

  ## Dictionaries
    Key --> value pairs
    written in curly braces {key:value}
    get()  --> used to get the values.if it not available provide output as "None". it deals o/p properly. if default msg provided it will display.
    item() --> returns list of tuples(each tuple is a key value pair)
    keys()
    values()

  ## SET
    Set keeps only unique values. Duplicates  disappear.
    Set have no order and no indexing.
    & in both, | in either, - only in first.

# Function: reusable blocks of code
    Take input and provide output.
    def <fn_name>(): -> followed by arguments
    <fn_name>() Arg1, Arg2 --> calling the function.
    
    return() --> send values back
    function stops as soon as it reached return.
    docstring:
    docstring is a string right below the def line that explains what the function does.
    print(help(<fn_name>))

kubra colab
```
https://colab.research.google.com/drive/17GwEmOOLn8then2uM5RDHpyXtEzGpEeX?usp=sharing

https://docs.google.com/presentation/d/1LgOI1s6z9zNUd0MnhGEMIhFRmZllBYd8zPJ2_Y4vjqw/edit?usp=sharing
```
vishal colab
```
https://colab.research.google.com/drive/1UE1v2JiAca549tAGeU5LtHM0hQ83_jrv?usp=sharing
```









