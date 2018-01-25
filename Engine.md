# Purpose

The purpose of the engine is to access, perform operations on, and save data in our RDBMS. Having an engine allows our database to prevent applications from directly accessing data, thus ensuring that data is not corrupted from unintentional user methods. Since the engine only accepts input parsed by the parser, applications must use the pseudo-SQL grammar to access the engine, which means that applications need not worry about the data structures and engine methods behind the scences. This provides developers with a clean methodology that any application can use to store, retrieve, and perform queries on data.

# `class Engine`

## Data Structures

### dictionary

    private Hashmap<Integer, Table> dictionary
Contains the set of Tables currently stored in the database. Each table has a unique integer value that acts as its primary key, and can be accessed using this value.

## Constructor

### `Engine()`
Initializes the engine and its dictionary.

## Public Methods

### `boolean loadAllTables()`
Loads all *.db files in current directory to Engine.  Mostly for testing purposes.
**Returns**:
 - false if no .db files found.

### `Table select(Table t, Condition c)`
Given a `Table` and a `Condition`, return a new `Table` that only contains relations that satisfy the condition.

The function uses `evalCondition()` to recursively create tables that satisfy the base-level `Comparison` objects within the `Condition`. Those tables are combined using `unite()` and `intersect()`, depending on whether logical AND or logical OR is needed. The final result will be a `Table` that satisfies the given Condition.

### `Table projection(Table t, ArrayList<String> a)`
Given a `Table` and a list of `Attribute`s, return a `Table` that only contains the given attributes for each relation. That is, return the projection of `a` onto `t`.

### `boolean rename(Table t, ArrayList<String> names)`  
Replaces Table t's TitleRow with AttributeList names. Returns true if the operation completed successfully. 
NOTE:  names must be same length as the t's TitleRow 
**Parameters**:  
 - t - table to rename  
 - names - ArrayList<String> of new attribute names

**Returns**:
 - true if successful

### `Table setUnion(Table t1, Table t2)`
Perform set union on two `Table` objects. That is, return a table containing all relations that are in either t1 or t2, but not both.
NOTE:  Keys of t2 must be different from t1 to work properly. 
**Parameters**:  
 - t1 - first table
 - t1 - second table

**Returns**:
 - union of `t1` and `t2`
 
### `Table setIntersect(Table t1, Table t2)`
Perform set intersection on two `Table` objects. That is, return a table containing all relations that are in both t1 and t2.   
**Parameters**:  
 - t1 - first table
 - t1 - second table

**Returns**:
 - intersection of `t1` and `t2`
 
### `Table setDifference(Table t1, Table t2)`
Perform set difference on two `Table` objects. That is, return a table containing all relations that are in t1, but not in t2.    
**Parameters**:  
 - t1 - first table
 - t1 - second table

**Returns**:
 - set difference of `t1` and `t2`
 
### `Table crossProduct(Table t1, Table t2)`
Perform a Cartesian product on two `Table` objects. That is, return a table containing all relations that are in t1, but not in t2.    
**Parameters**:  
 - t1 - first table
 - t1 - second table

**Returns**:
 - Cartesian product of `t1` and `t2`    

### `Table naturalJoin(Table t1, Table t2)`
Perform a natual join on two `Table` objects. That is, return a table containing...     
**Parameters**:  
 - t1 - first table
 - t1 - second table

**Returns**:
 - Cartesian product of `t1` and `t2`    
 
### `void createTable(String name, ArrayList<String> attributeList, boolean state)`    
Adds new table to dictionary with name and a title Row containing the strings in attributeList.  Table's save state is set to state.   
**Parameters**:  
 - name - name of new Table
 - attributeList - names of attributes in new Table
 - state - save state of new Table

### `int keyFinder(String tableName)`
Finds the key in dictionary of the table with the passed in name. 
**Parameters**:  
 - tableName - name of desired Table

**Returns**:
 - key of desired Table or -1 if tableName not found    

### `boolean dropTable(int key)`    
Removes Table mapped to key from dictionary
**Parameters**:  
 - key - key of table to be removed    

**Returns**:
 - true if successful    
 
### `boolean insertRecord(int tableKey, int key, String atType, String atValue)`    
Add an attribute to a key in `Table`.
**Parameters**:  
 - tableKey - key of table being accessed
 - key - key of relation being added
 - atType - desired name of attribute
 - atValue - desired name of value    

**Returns**:
 - true if successful

### `boolean insertRecord(String tableName, int key, ArrayList<String> row)`
Adds new row into tableName with PrimaryKey key and data from row.
NOTE:  row must have data in order by attribute and length <= length of titleRow
**Parameters**:  
 - tableName- name of table being accessed
 - key - key of relation being added
 - row - desired data for row  

**Returns**:
 - true if successful

### `void addTable(Table t, boolean state)`
Adds Table t to dictionary with save state set to state
**Parameters**:  
 - t - table to be added to Engine
 - state - desired state of t 

### `boolean updateRecord(String tableName, ArrayList<String> attNames, ArrayList<String> attValues, Condition c)`    
In table with tableName, it takes list of attributeNames in attNames that want to be changed
	and the list of new values for those attributes and edits rows that match Condition c
**Parameters**:  
 - tableName - name of table being accessed
 - attNames - list of attribute names that want to be changed
 - attValues- list of values for the corresponding attribute names in attNames
 - c- rows that match c will be updated   

**Returns**:
 - true if successful    
 
### `boolean deleteRecord(String tableName, Condition c)`
Deletes all rows in Table with tableName that match Condition c. 
**Parameters**:  
 - tableName - name of table being accessed
 - c- rows that match c will be removed

**Returns**:
 - true if successful    
 
### `void showTable(int key)`    
Outputs to the console a graphical representation of Table with key   
**Parameters**:  
 - key - key of table to show  

### `void showTable(String relationName)`    
Outputs to the console a graphical representation of Table with relationName    
**Parameters**:  
 - relationName - name of table to show

### `void showTable(Table t)`    
Outputs to the console a graphical representation of Table t    
**Parameters**:  
 - t - table to show    
 
### `boolean loadTable(String tableName)`    
Loads table stored in .db file by searching for tableName.db in current directory and adds it to dictionary.  Only one table is stored in a .db file.  Sets save state of loaded table to true.  
**Parameters**:  
 - tableName - name of table to load

**Returns**:
 - true if successful   
 
### `boolean saveTable(String tableName)`    
Saves table in tableName.db in current directory.  Only one table is stored in a .db file.  Sets save state of saved table to true.  
**Parameters**:  
 - tableName - name of table to load

**Returns**:
 - true if successful

### `void saveAllTables()`
Saves all tables in dictionary with save state = true.  Each table is stored in their own tableName.db file.  Used with EXIT command.      

### `boolean deleteSaveFile(String tableName)`
Deletes file in currentDirectory named tableName.db.  Used for testing.
**Parameters**:  
 - tableName - name of table to delete from current directory   

**Returns**:
 - true if successful

### `Table getTable(int key)`    
Returns the `Table` at the given `dictionary` key.    
**Parameters**:  
 - key - key of table to get    

**Returns**:
 - table found

### `Table getTable(String tableName)`
Returns the table with tableName.
**Parameters**:  
 - tableName - name of table to get    

**Returns**:
 - table found

### `boolean containsTable(int key)`    
Returns if the table is in dictionary
**Parameters**:  
 - key - key of table to search
    
**Returns**:
 - true if table exists in dictionary

### `void clearEngine()`    
Clears dictionary of all tables.

### `int numOfTables()`
Returns number of tables currently in dictionary.
**Returns**:
 - int number of tables.

### `void setTable(int key, Table t, boolean state)`
Changes Table key maps to in dictionary.  Sets state of Table to state.
**Parameters**:  
 - key - key that will map to t
 - t - Table key will map to
 - state - desired save state of t  

### `ArrayList<Integer> keyList()`    
Returns an ArrayList of all of the table keys stored in dictionary.      

**Returns**:
 - ArrayList of the table keys