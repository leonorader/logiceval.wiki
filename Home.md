# Welcome to the logiceval wiki!

logiceval : logical expression parser and evaluator

## TODO:
- implementing the switch between console mode and GUI mode
- implementing the GUI (visual draft later)
- validator class and methods 
- parser class and methods
- expression class and methods 
- logical methods
- evaluator class and methods
- tests and test data for each step
- documentation (+ readme where we show the use cases)
- basic structure, maven

### validator class and methods
when we get the input from the user we have to validate the expression itself

ExpressionValidator main method: isValid
- check for balanced parentheses
- check for valid symbols

### parser class and methods
if we have a valid expression we can parse it to fit our model

ExpressionParser main method: parse (it gives back an Expression object)
- creates the expression itself
- check for valid use of logical operators (note the difference between unary and binary operators)

### expression class and methods
our representation of the expression

Expression main methods: the constructor
- difference between the operators and keys 
- needs a nice representation

### logical methods
creating a class containing our own methods to evaluate expressions

Logical main methods: the operator functions (check the list of supported functions)

### evaluator class and methods
ExpressionEvaluator main methods: evaluate
- ability to evaluate expressions with given dataset
- ability to decide if the expression is a tautology, a contradiction or satisfiable  
- not the precedence of logical operators

### gui mode
simple gui for the app (draft later)
- input the expression
- input the data
- validate 
- evaluate
- describe

### console mode
- create a simple syntax 
- find out how to show the results in console
- show structure of expression 

eg.: a implies (b implies c):

    "implies"
    |
    |--"a"
    |
    |--"implies"
        |
        |--"b"
        |
        |--"c"

### testers

### test data

***

## Supported symbols:

- "0", "false" are used for false
- "1", "true" are used for true
- ">" and "implies" are used for implication
- "!" and "not" are used for NOT.
- "&", "^" and "and" are used for AND.
- "|", "v" and "or" are used for OR.

***
## In progress: 

Please write here [what you are working on], specify the (exact methods or features), optionally {planned deadline}:

#### Nóri : 

- [documentation](specification and visual plan){2017.03.21.}

- [basic structure, maven](creating the base classes, structure){2017.03.23.}

## Done:

if something is ready just copy the whole line from above):

***
2017/2. Project tools - ELTE, Budapest Hungary

Java 8, Maven 3.3.*
