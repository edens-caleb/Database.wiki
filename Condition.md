## Purpose

The purpose of the Condition file is to provide a methodology for passing complex conditional statements into the Engine for queries. While easy for humans to understand, strings like `x == 5 && y < 4` prove difficult to represent without a framework of some sort. Condition is this framework.

There are three classes that work together to form the condition for a query operation:
- `Condition` - Holds a Conjunction, or two Conjunctions (represents logical OR)
- `Conjunction` - Holds a Comparison, or two Comparisons (represents logical AND)
- `Comparison` - Holds an operator and its two operands, or a Condition (in case logic needs to be nested or is out of this order)

A few things to note:    
 1. Start with a Condition, and work your way down as needed. The expression will be uglier, but most Engine commands will require a Condition object initially    
 2. Similarly, ensure that every Condition ends with Comparisons    
 3. Be careful with nested logic, make sure you are properly cycling through Condition -> Conjunction -> Comparison -> Condition -> etc...   
 
Finally a few examples:   

If we wanted to represent the condition:   
    `(x == 5) OR (y <= 3)`   
	
We could do represent it like so:    
    `new Condition( new Conjunction(new Comparison("x", "==", "5") ), new Conjunction( new Comparison("y", "<=", "3") ) )`    
	
However, things get a bit uglier when an OR (`Condition`) is nested below an AND (`Conjunction`)...   
For example:     
    `((x == 5) AND ((y > 4) OR (z <= 3)))`     
	
Would be:    
    `new Condition( new Conjunction( new Comparison("x", "==", "5") , new Comparison( new Condition( new Conjunction( new Comparison("y", ">", "4") ), new Conjunction( new Comparison("z", "<=", "3") ) ) ) ) )`   

# `class Condition`

## Data Structures    

### `Conjunction conj1, conj2`
Holds one or two `Conjunction` objects, depending on which constructor is called.   

## Public Methods   

### `public Condition(Conjunction c1)`
Initializes `conj1`, and sets `conj2` to `null`

### `public Condition(Conjunction c1, Conjunction c2)`
Initializes `conj1` and `conj2`

### `Conjunction getConj1()`
**Returns:**
- conj1

### `Conjunction getConj2()`
**Returns:**
- conj2

### `String toString()`
**Returns:**
- String representation of `Condition`

# `class Conjunction`

## Data Structures   

### `Comparison comp1, comp2`
Holds one or two `Comparison` objects, depending on which constructor is called.    

## Public Methods

### `Conjunction(Comparison c1)`
Initializes `comp1`, and sets `comp2` to `null`

### `Conjunction(Comparison c1, Comparison c2)`
Initializes `comp1` and `conj2`

### `String toString()`
**Returns:**
- String representation of `Conjunction`

# `class Comparison`

## Data Structures    

### `String operator`
Holds the operator of the `Comparison`. If there is an `operator` defined, `cond` will be `null`.

### `String operand1, operand2`
Holds the operands of the `Comparison`. If `operand1` and `operand2` are defined, `cond` will be `null`.

### `Condition cond`
Holds a `Condition`, needed for repeating logic cycle. If there is a `Condition` defined, then `operator`, `operand1`, and `operand2` will be `null`.

### `String[] valid_ops`
Holds an array of all valid operators possible for a `Comparison`. Used for error-checking.

## Public Methods

### `Comparison(String oprnd1, String op, String oprnd2)`
Initializes `operand1`, `operator`, and `operand2`. Sets `cond` to `null`.

### `Comparison(Condition c)`
Initializes `cond`. Sets `operand1`, `operator`, and `operand2` to `null`.

### `String getOperand1()`   
**Returns:**    
- `operand1`

### `String getOperand2()`   
**Returns:**    
- `operand2`

### `String getOperator()`   
**Returns:**    
- `operator`

### `String getCondition()`   
**Returns:**    
- `cond`

### `String toString()`
**Returns:** 
- String representation of `Comparison`