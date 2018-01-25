# Purpose
The purpose of the Table file is to directly handle the creation, updating, and manipulating of `Table` objects. Many of the methods here are helper methods used by the `Engine` class.

# `class Table`

## Data Structures   

### `Hashmap<Integer, ArrayList<String>> hmap`   
Contains the set of primary keys and their attribute values. The first row is the "title row", which defines the types of each attribute in the `Table`. 

### `boolean save`
Determines whether engine saves Table on exit or not.

### `String name`
Name of table.  

### `final int TITLE_KEY = -1`   
A placeholder key for the title row. Only positive values are accepted as relations in a `Table`.

## Constructors

### `Table(String tableName)`
Constructs an empty table with tableName and an empty title row initialized.  Save state is initialized to false.
**Parameters:**
 - tableName - name of new Table.

### `Table(Table t, String tableName)`
Constructs a copy of the Table passed in with tableName.  Save state is initialized to false.
**Parameters:**
 - t - Table you want to copy into your new Table.
 - tableName - name of new Table

## Public Methods   

### `boolean getSave()`   
Returns save state of Table.    
**Returns:**   
- save state of Table 

### `String getName()`   
Returns name of Table.    
**Returns:**   
- name of Table 

### `void setSave(boolean tableSave)`
Sets save state of Table to tableSave.
**Parameters:**   
- tableSave - desired save state 

### `void addEntity(int key)`   
Adds a relation to the `Table`    
**Parameters:**   
- key - desired key value   
 
### `void addAttribute(int key, String value)`    
Adds an attribute to the `Table` for the given key   
**Parameters:**    
- key - key to add attribute to   
- value - desire attribute value

### `String tableToText()`   
This takes all of the data of the table and makes a text representation of it for a .db file   
**Returns:**   
- text-based representation of the table

### `int attributeCount()`   
**Returns:**   
- number of attributes in the `Table`

### `ArrayList<Integer> keyList()`   
Gives an ArrayList of all keys in `Table`    
**Returns:**   
- list of keys in `Table` 

### `ArrayList<String> attributeList(int key)`   
Gives an ArrayList of all attributes associated with the passed in entity key in `Table`   
**Parameters:**    
- key - key of desired relation   

**Returns**:   
- list of attributes in `Table`

### `void updateElement(int key, int attrIndex, String newValue)`   
Changes the value of a relation's attribute, given its index.    
**Parameters:**    
- key - key of desired relation     
- attrIndex - index of attribute to change    
- newValue - desired new value    

### `boolean attributeCheck(Table t2)`
Checks if the current `Table` has the same attributes as a given `Table`. Useful for checking `Table` compatibility.    
**Parameters:**    
- t2 - table to check against    

**Returns:**   
- true if current table and t2 have the same attributes   

### `void unite(Table t1, Table t2)`
Performs set union on the two tables provided, and updates the current `Table`. **Must be called on a new `Table`, with no keys or attributes.**   
**Parameters:**    
- t1 - first table to unite   
- t2 - second table to unite   

### `void intersect(Table t1, Table t2)`   
Performs set intersection on the two tables provided, and updates the current `Table`. **Must be called on a new `Table`, with no keys or attributes.**    
**Parameters:**    
- t1 - first table to intersect   
- t2 - second table to intersect   

### `void difference(Table t1, Table t2)`   
Performs set difference on the two tables provided, and updates the current `Table`. **Must be called on a new `Table`, with no keys or attributes.**    
**Parameters:**    
- t1 - first table to difference   
- t2 - second table to differnce   

### `void selectEQ(Table t1, String attrType, String attrValue)`   
Performs a simple select operation, selecting each relation for which the given attribute type is equal to the given attribute value.    
**Parameters:**   
- t1 - table to select from    
- attrType - attribute type   
- attrValue - value of attribute   

### `void selectNTEQ(Table t1, String attrType, String attrValue)`   
Performs a simple select operation, selecting each relation for which the given attribute type is not equal to the given attribute value.    
**Parameters:**   
- t1 - table to select from    
- attrType - attribute type   
- attrValue - value of attribute   

### `void selectGT(Table t1, String attrType, String attrValue)`   
Performs a simple select operation, selecting each relation for which the given attribute type is greater than the given attribute value.    
**Parameters:**   
- t1 - table to select from    
- attrType - attribute type   
- attrValue - value of attribute   

### `void selectLT(Table t1, String attrType, String attrValue)`   
Performs a simple select operation, selecting each relation for which the given attribute type is less than the given attribute value.    
**Parameters:**   
- t1 - table to select from    
- attrType - attribute type   
- attrValue - value of attribute   

### `void selectGTEQ(Table t1, String attrType, String attrValue)`   
Performs a simple select operation, selecting each relation for which the given attribute type is greater than or equal to the given attribute value.    
**Parameters:**   
- t1 - table to select from    
- attrType - attribute type   
- attrValue - value of attribute   

### `void selectLTEQ(Table t1, String attrType, String attrValue)`   
Performs a simple select operation, selecting each relation for which the given attribute type is less than or equal to the given attribute value.    
**Parameters:**   
- t1 - table to select from    
- attrType - attribute type   
- attrValue - value of attribute   

## `String toString()`   
**Returns:**    
- String representation of the `Table`

## `Boolean equals(Objectt2)` 
Determines of the current Table is equal (by value) to Table t2
Used with assertEquals()  
**Parameters:**   
- t2 - The table to compare to