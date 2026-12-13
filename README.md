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




   
