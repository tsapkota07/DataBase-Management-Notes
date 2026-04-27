# chapter 1: Introduction to PL/SQL

The six benefits of PL SQL Are: 

- **Integration of procedural constructs with SQL.** Adds IF/ELSE, loops,, cursors to SQL.
- **Modularized program development.** code is organized into blocks. (DECLARE/ BEGIN/ EXCEPTION/ END)
- **Improved Performance.** sends an entire block to the DB in one call instead of the many separate SQL Calls. No data conversion needed and runs in the same memory space as Oracle.
- **Integration with Oracle Tools.** works with Forms Developer, Report Builder, Application Express
- **Portability.** Runs on any platform where Oracle runs (such as Linux, Solaris, IBM z/OS, etc)
- **Exception Handling.** Handles runtime errors (no data found, too many rows, invalid number) gracefully without crashing the system.

Quick Fire: 

- PL SQL is 3GL, SQL is 4GL.
- PL/SQL is Oracle proprietary.
- The **primary** benefit of PL/SQL is integration of procedural constructs with SQL.
- An **exception =** a runtime error (not a compile error)
- PL SQL runs in the same **memory space** as Oracle. This is why it’s faster than C or java for oracle tasks.
- PL/SQL is based on Ada, not C or Java.

# chapter 2: Variables and Lexical Units

The declaration syntax of a variable is: 

```
identifier [CONSTANT] datatype [NOT NULL] [:= expr | DEFAULT expr];
```

Only the identifier and datatype is required. eg: v_myname VARCHAR2(20);

Where variables live: 

- **Declared and initialized** → Declare Section
- **Used and Reassigned** → BEGIN section (executable section)
- A non initialized variable automatically holds NULL.

**Common Data Types to know:** 

| Type | Use |
| --- | --- |
| VARCHAR2(n) | Variable length character string |
| NUMBER(p,s) | Numeric Values |
| INTEGER/ PLS_INTEGER | Whole numbers |
| DATE | Date Values |
| BOOLEAN | TRUE, FALSE, or NULL |
| CONSTANT | values that cannot be changed after declaration |

**Key rules:** 

- **Constant** variables **must** be initialized when declared
- **NOT NULL** variables **must** have a value. They can’t be left empty.
- Use **:=** to assign a value, or **DEFAULT** keyword
- Convention: Variables start with **v_** .Constants start with **c_**

**Lexical Units:** 

There are 5 types of lexical units. They are: Identifiers, Reserved Words, Delimiters, Literals, and Comments 

**Identifiers**

Identifiers are names you give to variables, cursors, procedures, functions, packages, exceptions, constants, records, etc. There are rules that must be followed while giving out these names: 

- max of **30 characters**
- **must** start with a letter
- Can contain digits but mustn’t start with it.
- Can contain $, _ or #
- Cannot contain spaces or - or %
- Not Case Sensitive. So, v_name and V_NAME is the same.
- Some valid examples:
    - First_Name
    - ID#
    - Total_$
- Some invalid examples:
    - First Name    → Contains a space
    - Last-Name    → Contains a -
    - 1st_address      → Starts with a number.
    - Total_%          → Contains a %
    - primary_building_department_contact        →over 30 characters.

**Reserved Words**

Reserved Words are keywords that oracle owns. So, we can’t use them as variable names. Eg: BEGIN, END, DATE, SELECT, FROM, IF, THEN, ELSE, NULL, NUMBER, etc. Using one as an identifier will cause a error during compiling. 

**Delimiters**

Delimiters are symbols with special meaning. There are two kinds: Simple (1 character) and compound (2 character) 

Simple delimiters: `+` `-` `*` `/` `=` `'` `;`

Compound delimiters and their meanings are: 

| **Symbol** | **Meaning** |
| --- | --- |
| :=  | Assignment Operator |
| | | | Concatenation |
| - - | Single line comment |
| /* */  | Multi line comment |
| < > or ! = | Inequality |
| **  | Exponent  |

**Literals** 

Literals are hard coded values (they are not variables) 

- **Character literals :** enclosed in single quotes. Eg: ‘John’, ‘12C’. They are **case sensitive.** So, ‘PL/SQL’ ≠ ‘pl/sql’.
- **Numeric Literals:** just numbers. 5, -32.5, 2E5. no quotes needed.
- **Boolean Literals:** TRUE, FALSE, NULL. No quotes needed.

**Comments**

Comments are ignored by PL/SQL at runtime. 

- Single line: `-- this is a comment`
- Multi line: `/* This is a comment */`

**Quick Fire:** 

- A variable not initialized means NULL. Not zero or empty string.
- CONSTANT must be assigned at declaration. You cannot change it later.
- Identifiers are not case sensitive, but character literals are.
- `:=` is the assignment operator. `=` is equality comparison.
- `||` is how you concatenate strings in PL/SQL (not `+`)
- NOT NULL variables **must** be initialized when declared.
- Reserved words like DATE cannot be used as variable names. It causes an compile time error.
    - The DECLARE section is **optional** if you have no variables. BEGIN/END are always required.

# Chapter 3: SQL in PL/SQL

DDL (Data Definition Language) is used when you create, change, or delete objects- the structures themselves. Think CREATE TABLES, ALTER TABLE, DROP TABLE. 

DML (Data Manipulation Language) is used when you change data inside those objects- inserting rows, updating values, deleting records. The four DML commands are INSERT, UPDATE, DELETE, and MERGE. 

This matters because PL/SQL lets you embed DML directly in your blocks, but DDL is not directly allowed inside PL/SQL. 

**INSERT** adds new rows to a table. You can use two styles: 

- Explicit (recommended) : you list the column names, and then the values in matching order. You only list the columns that can’t be NULL, plus any optional ones you might want to set.
- Implicit: you skip the column list entirely, but you must then supply values for every column in the table, in the exact order that they appear.

**UPDATE** modifies the existing rows. You name the table, use `SET` to assign new values, and almost always include a `WHERE` clause to target specific rows. If you omit `WHERE`, every single row in the table gets updated- which is a very common and painful mistake. 

**DELETE** - removes rows from a table. Same caution required while using it, with almost always including a `WHERE` clause as in UPDATE. 

**MERGE** - the most powerful and the least common of the four. It compares a source table against a target table. If a matching row exists in the target, it can update it (`WHEN MATCHED THEN UPDATE`). If no matching row exists, it can insert the source row into the target (`WHEN NOT MATCHED THEN INSERT`). It’s essentially a smart “upsert” (update or insert). 

**COMMIT, ROLLBACK, AND AUTOCOMMIT** 

DML changes are not automatically permanent. They need to be committed. IN APEX’s online (iAcademy-hosted) version, AUTOCOMMIT is on by default. In a locally installed APEX, you can turn AUTOCOMMIT off. If yo uclose the browser before committing, the changes are rolled back automatically. 

**Retrieving Data in PL/SQL** 

Inside of a PL/SQL `BEGIN ... END` block, you can use: 

- `SELECT` (with INTO)
- DML: `INSERT, UPDATE, DELETE, MERGE`
- Transaction Control: `COMMIT, ROLLBACK, SAVEPOINT`

You **cannot** use DDL or DCL (Data Control Language such as `GRANT, REVOKE` ) directly. The reason is that DDL is dynamic (constructed and executed at runtime, which conflicts with how PL/SQL compiles. 

**SELECT INTO** Statement

IN plain SQL, SELECT just displays results. Inside PL/SQL, you can’t just display results, you also need to capture them into variables so that your code can work with them. That’s what `SELECT INTO` does. The syntax is: 

```
SELECT column_1, column_2
INTO v_variable1, v_variable2
FROM table_name
WHERE condition; 
```

The INTO clause sits between the SELECT and FROM and is mandatory. The number of variables must match the number of columns selected, in the same order, with compatible data types. The critical rule is that A SELECT INTO inside PL/SQL must return exactly one row. If it returns zero rows → error (`NO_DATA_FOUND`). If it returns more than one row→ error (`TOO_MANY_ROWS`). This is called as the *embedded SQL rule.* The exception is aggregate functions such as SUM() or COUNT() always return exactly one row, (even if it’s zero), so they’re safe without a WHERE clause. 

**The %TYPE attribute** 

To ensure that your variable’s data type always matches the column it will receive data from, declare it using %TYPE. 

```
v_emp1_name = employees.last_name%TYPE;
```

This means that even if the column’s data type ever changes, your variable automatically adapts. This is the recommended best practice. 

Inside SQL statements, within a PL/SQL block, if your PL/SQL variable has the same name as a database column, the column name wins and the variable is ignored. This causes bugs that can be hard to trace. The solution is that you should always prefix your variable names with `v_`. This keeps them clearly distinct from column names. 

# Chapter 4:

A condition is a Boolean expression that returns TRUE, FALSE, or NULL. IF statements let your PL/SQL block make decisions, only executing the certain code when a condition is met. 

There are three Forms: 

**Form 1 Simple IF** 

```sql
IF condition THEN 
	statements;
END IF;
```

This executes only if condition is TRUE. If FALSE or NULL → Skipped entirely. 

**Form 2- IF THEN ELSE**

```sql
IF condition THEN 
	statements;
ELSE 
	statements; 
END IF;
```

One path or the other. One always executes. 

**Form 3- IF ELSIF ELSE**

```sql
IF condition THEN 
	statements;
ELSIF condition THEN 
	statements;
ELSE
	statements;
END IF;
```

Conditions evaluated top to bottom. First TRUE wins the rest are skipped. 

NOTE: When NULL is compared to anything, the the result is also NULL. So if a condition of a IF statement has NULL value, then the corresponding statements are skipped entirely. Only one IF and ELSE allowed. As many ELSIF as needed allowed. Also, NULL = NULL evaluates to NULL and not TRUE. 

There are three types of loops in PL/SQL: 

| Loop Type | Use When |
| --- | --- |
| Basic LOOP | Statements must execute **at least once** |
| WHILE loop | Condition evaluated **at the start** of each iteration |
| FOR loop | Number of iterations is **known** |

**WHILE** Loop 

```sql
**WHILE condition LOOP 
	statement1;
	statement2;
END LOOP;**
```

Eg: 

```sql
DECLARE 
	v_counter NUMBER := 1;
BEGIN 
	WHILE v_counter <= 3 LOOP
		DBMS_OUTPUT.PUT_LINE('Counter: ' || v_counter);
		v_counter := v_counter + 1;  -- must do this yourself!
	END LOOp;
END;
```

Prints counter 1, 2, 3 then stops. 

- Condition is checked **before** each iteration
- If condition is FALSE or NULL on the **first check,** then the loop never executes.
- You must **manually increment** the counter inside the loop or it runs forever.

**FOR** Loop

```sql
FOR counter IN [REVERSE] loser_bound..upper_bound LOOP
	statement1;
	statement2;
END LOOP;
```

Same example in FOR Loop: 

```sql
BEGIN
	FOR i IN 1..3 LOOP
		DBMS_OUTPUT.PUT_LINE('Counter: ' || i );
	END LOOP;
END;
```

- Much cleaner. No manual counter is needed.

Note: REVERSE counts down from upper bound to lower bound. If the WHILE condition isn’t true at start(either NULL or FALSE), it is bypassed entirely. Loop bounds can also be variables as long as they’re numbers. The scope of the counter (i in the case above) is jus within that loop (FOR loop in the case above). 

# Chapter 5: Introduction To Explicit Cursors

To understand cursors, first of all it is important that we know that a regular `SELECT INTO` only works if it returns exactly one row. If more than one row is returned, then we run into a runtime error. Zero rows gives us another rows. Thus, for multi row results, we need an explicit cursor. 

**The Mental Model: The Box Analogy** 

Think of a cursor as a labeled box: 

- **DECLARE** describes what goes in the box (write the SELECT query)
- **OPEN** fills out the box with data, pointer moves to row 1
- **FETCH** takes out one row at a time
- **CLOSE** empties and seals the box

There are two cursor types. They are Implicit and Explicit Cursors. 

- Implicit cursors are created and controlled by Oracle automatically. They are used For DML (such as INSERT, UPDATE, DELETE, MERGE) plus single SELECT.
- Explicit cursors are created and controlled by you, the programmer. They are used for multi row SELECT.

**Full Syntax Pattern:** 

```sql
DECLARE
	CURSOR cur_emps IS
		SELECT employee_id, last_name FROM employees
		WHERE department_id = 30;    -- no INTO here!
	
	v_empno employees.employee_id%TYPE;
	v_lname employess.last_name%TYPE;
BEGIN
	OPEN cur_emps;
	LOOP 
		FETCH cur_emps INTO v_empno, v_lname;
		EXIT WHEN cur_emps%NOTFOUND  -- check AFTER each fetch. 
		DBMS_OUTPUT.PUT_LINE(v_empno || ' ' || v_lname);
	END LOOP;
	CLOSE cur_emps;
END;
```

**KEY RULES:** 

**DECLARE phase:** 

- NO `INTO` clause in the cursor definition. (INTO goes in FETCH)
- Variables referenced in the cursor must be declared **before** the cursor.
- Can include JOINS, GROUP BY, ORDER BY, subqueries- any valid SELECT basically.

**OPEN phase:** 

- allocates memory; executes the SELECT, fills the active set, positions pointer at row 1.

**FETCH phase:** 

- Retrieves one row per execution
- Number of variables in `INTO` must match the number of columns in the cursor SELECT
- Use %TYPE to ensure type compatibility.
- After the last row is fetched, `%NOTFOUND` becomes true

**CLOSE phase:**

- Releases the active set (empties the box)
- Fetching from a closed cursor → `INVALID_CURSOR` exception
- You can OPEN a closed cursor again (re executes the SELECT fresh)

**Active Set**

The Active set is the full result stored in memory when you OPEN a cursor. Its size = number of rows matching the WHERE clause. The cursor pointer moves through it one row at a time with each fetch. 

# Chapter 7: Handling Exceptions

Even perfectly written code can fail at runtime due to bad data, missing rows, or too many rows. The EXCEPTION section lets you catch these errors gracefully instead of crashing. 

**What happens when an exception is raised?** 

1. The rest of the BEGIN section stops immediately. No more statements execute. 
2. Control jumps to the EXCEPTION section
3. The matching handler runs
4. The block ends with normal, successful completion (not an abrupt crash)

This is the critical flow to memorize: `error -> skip rest of BEGIN -> jump to EXCEPTION -> block ends cleanly`

**Block Structure with Exception Handling:** 

```sql
DECLARE v_lname employees.last_name%TYPE;
BEGIN
	SELECT last_name INTO v_lname 
	FROM employees 
	WHERE job_id = 'ST_CLERK';   -- could fail
	
	DBMS_OUTPUT.PUT_LINE(v_lname); -- Point A: SKIPPED if exception raised above. 

EXCEPTION
	WHEN NO_DATA_FOUND THEN
		DBMS_OUTPUT.PUT_LINE('No employee found');
	WHEN TOO_MANY_ROWS THEN
		DBMS_OUTPUT.PUT_LINE('Multiple rows are returned. Use a cursor');
	WHEN OTHERS THEN
		DBMS_OUTPUT.PUT_LINE('An unexpected error occured.');
END;
```

The Two key named exceptions are: 

- `NO_DATA_FOUND` which is raised when SELECT INTO returns zero rows.
- `TOO_MANY_ROWS` which is raised when SELECT INTO returns more than one row.

**`OTHERS` the catch all exception:**

- Traps any exception not already handled by a named WHEN clause
- **Must always be the last handler.** Putting anything after OTHERS causes a compile time error.
- This is an optional exception, but is a best practice safety net.

**Combining Multiple Exceptions in one handler:** Using `OR`

```sql
WHEN NO_DATA_FOUND or TOO_MANY_ROWS THEN
	DBMS_OUTPUT.PUT_LINE('Data Error Occured.');
```

NOTE: An handled exception means block ends successfully. An unhandled exception means block terminates abruptly with an ORA error. 

# Chapter 8: Creating Procedures

**What is a subprogram?** 

Everything we’ve written so far has been **anonymous blocks:** unnamed, not stored, recompiled every time. A **subprogram** is a named, stored PL/SQL block. There are two types of subprograms: **procedures** and **functions.** 

| **Features** | **Anonymous Block** | **Procedure(SubProgram)** |
| --- | --- | --- |
| Named?  | No | Yes |
| Stored in DB? | No  | Yes |
| Compiled? | Every execution | Once, when created |
| Invokable by others? | No | Yes |
| Takes parameters? | No | Yes |
| Returns value?  | No  | Functions must. Procedures use OUT |

**Procedure Syntax:** 

```sql
CREATE [OR REPLACE] PROCEDURE procedure_name
	[(parameter1 [mode] datatype1, parameter2 [mode] datatype2, ...)]
IS | AS 
	[local variable declarations;]
BEGIN
	-- executable statements;
EXCEPTION
	WHEN ... THEN ...;
END [procedure_name];
```

**Critical Rules for a procedure:**

- `DECLARE` is never used in a procedure (throws a compile time error). It is replaced by the header + `IS|AS`  (IS and AS are the same and both do the same thing)
- Variables are declared between `IS` and `BEGIN`
- `OR REPLACE` overwrites an existing procedure without needing to DROP it first
- `END` can optionally repeat the procedure name: `END add_dept;`

A procedure can be called from: 

- An anonymous block (`BEGIN add_dept; END;`)
- Another procedure
- A calling application

You **cannot** call a procedure from inside a SQL statement like SELECT(only functions can go in SQL). 

**Procedures VS Functions**

|  | **Procedure** | **Function** |
| --- | --- | --- |
| RETURN | Optional (exits early)  | **Mandatory (**must return a value) |
| Called From SQL?  | No  | Yes |
| Is an expression?  | No  | Yes |
| Returns data how?  | OUT/ IN OUT params | RETURN statement  |

**Local (nested) subprocedures**

A procedure can be defined inside another procedure’s declarative section (between `IS` and `BEGIN`. This is called a **local subprogram.** 

```sql
CREATE OR REPLACE PROCEDURE mainproc IS 
	PROCEDURE subproc (... ) IS 
	BEGIN 
	... 
	END subproc;  -- <- nested here. Before the BEGIN of main proc
BEGIN
	subproc(...);       -- called from mainproc only
END mainproc;
```

**Key Rule:** A local subprogram’s scope is limited. It can only be called from within the procedure it’s defined in. 

**Data Dictionary views for procedures:**

- `USER_OBJECTS` shows object type = PROCEDURE
- `USER_PROCEDURES` shows more details
- `USER_SOURCE` is the actual PL/SQL source code.

# Chapter 9: Creating Functions

**What is a stored function?** 

A function is a named PL/SQL subprogram that **must return exactly one value** and must be called as a part of a PL/SQL **expression.** Like procedures, functions are compiled and stored in the database. 

**Function Syntax:**

```sql
CREATE [OR REPLACE] FUNCTION function_name
	[(parameter1 [mode] datatype1, ...)]
RETURN datatype IS|AS
	[local variable declaration;]
BEGIN
	-- actions; 
	RETURN expresssion;
EXCEPTION 
	WHEN ... THEN RETURN ...;
END [function_name]; 
```

**Two things different in functions as compared to procedures:** 

- `RETURN datatype` declares what type the function returns.
- Parameters should only be `IN` mode (no OUT in the header)

**The Return Statement:** Two locations

- **In the header:** `RETURN datatype` - mandatory, declares the return type (no value here)
- **In the Body:** `RETURN expression;` mandatory, at least one required, actually returns the value.
- **In the EXCEPTION section:** also valid. you can `RETURN NULL;` on error

**Example:** 

```sql
CREATE OR REPLACE FUNCTION get_sal 
	(p_id IN employees.employee_id%TYPE)
RETURN NUMBER IS       -- header RETURN (type only)
	v_sal employees.salary%TYPE := 0;
BEGIN
	SELECT salary INTO v_sal
	FROM employees WHERE employee_id = p_id; 
	RETURN v_sal;      -- body RETURN (actual value)
EXCEPTION 
	WHEN NO_DATA_FOUND THEN RETURN NULL;   -- exception RETURN (also valid)
END get_sal; 
```

**Three Ways to Invoke a function**

1. **In a PL/ SQL expression (assign it to a variable):** 

```sql
DECLARE v_sal employees.salary%TYPE;
BEGIN 
	v_sal := get_sal (100); 
END;
```

1. **As a parameter to another subprogram:** 

```sql
DBMS_OUTPUT.PUT_LINE (get_sal(100));
```

1. **In a SQL statement (as a single row function):**

```sql
SELECT job_id, get_sal(employee_id) FROM employees;
```

**Critical Restrictions for Functions in SQL.** When called from SQL, a function **MUST NOT:** 

- Perform any DML (INSERT, UPDATE, DELETE)
- Use COMMIT or ROLLBACK
- Alter global variables
- Use OUT or IN OUT parameters
- Return a PL/SQL only type like BOOLEAN or RECORD

BOOLEAN functions can only be called from PL/SQL, not from SQL statements

**Procedure vs Function - The complete Picture**

|  | **Procedure** | **Function** |
| --- | --- | --- |
| Called How?  | As a statement  | As part of an expression |
| RETURN in header?  | No  | **Yes- mandatory** |
| Must return a value?  | No  | **Yes- exactly one** |
| RETURN in body?  | Optional (exits early) | **At least one mandatory** |
| Parameters |  IN, OUT, IN OUT | IN only (for SQL use)  |
| Usable in SELECT?  | **No**  | Yes (with restrictions)  |

# Chapter 10: Creating Packages

**What is a Package?** 

A packed is a **named schema object** that groups related PL/SQL subprograms, variables, cursors, constants, and exceptions together into a single database object. Think of this as a container or library. 

**Two Components: Always Created Separately**

|  | **Package Specification** | **Package Body** |
| --- | --- | --- |
| What it is | The **public interface** | The **implementation** |
| What it contains  | Declarations only (names + parameters) | Full code of all subprograms |
| Created First?  | **Yes- always** | After the spec |
| Visible to callers?  | **Yes** | No. Hidden |
| Can exist alone?  | **Yes** | **No. Needs spec first.**  |

This two part structure is called **encapsulation.** 

**Package Specification Syntax:**

```sql
CREATE [OR REPLACE] PACKAGE package_name IS | AS
	-- public variable/ constant/ cursor/ exception declarations
	-- subprogram headers only (name + params + semicolon)
END [package_name];
```

Key points: 

- Only declarations go here. No actual code.
- Everything declared here is **public** (visible/ callable from outside)
- Variables declared here are initialized to NULL by default.
- Subprogram entries end with ; (NOT their full code)

Example: 

```sql
CREATE OR REPLACE PACKAGE check_emp_pkg IS 
	g_max_length_of_service CONSTANT NUMBER := 100; -- public constant
	PROCEDURE chk_hiredate (p_date IN employees.hire_date%TYPE); -- declaration only
	PROCEDURE chk_dept_mgr (p_empid IN employees.employee_id%TYPE
											p_mgr IN employees.manager_id%TYPE);
END check_emp_pkg;
```

**Package Body Syntax:**

```sql
CREATE [OR REPLACE] PACKAGE BODY package_name IS | AS
	-- private variable declaratios (optional)
	-- full subprogram code(all public + any private ones)
[BEGIN initialization statements]
END [package_name];
```

Key Points: 

- Uses `PACKAGE BODY` not just `PACKAGE`
- Package body name must match the specification name exactly
- Must implement every subprogram declared in the spec
- Can also contain private subprograms not listed in the spec.

Example: 

```sql
CREATE OR REPLACE PACKAGE BODY check_emp_pkg IS

	PROCEDURE chk_hiredate (p_date IN employees.hire_date%TYPE) IS
	BEGIN
		IF MONTHS_BETWEEN(SYSDATE, p_date) > g_max_length_of_service * 12 THEN
		  RAISE_APPLICATION_ERROR(-20200, 'Invalid Hiredate');
		END IF;
	END chk_hiredate;
	
	PROCEDURE chk_dept_mgr(p...) IS 
	BEGIN 
		....
	END chk_dept_mgr;
	
END check_emp_pkg;
```

**Invoking a Package Construct:** Use `package_name.subprogram_name` dot notation: 

```sql
BEGIN
	check_emp_pkg.chk_hiredate('01-JAN-1900');
END;
```

**Updating Package Body Without Breaking Callers**

If you change only the body (not the spec), caller’s don’t need to recompile. This is the power of encapsulation. The spec is a stable contract, which the body follows as a hidden implementation. 

**Reasons to use packages:** 

- **Modularity:** group related code together
- **Hiding Information:** body code is invisible to the callers
- **Easier Maintenance:** change body without recompiling spec or callers
- **Better Performance:** entire package loads into memory at once.

Q. Write a package specification called `math_pkg` that declares one public function `square` that takes a NUMBER parameter `p_num` and returns a NUMBER. Then write the package body that implements it — returning `p_num * p_num`. Finally write the anonymous block that calls it and prints the result.

```sql
CREATE OR REPLACE PACKAGE math_pkg IS 
  FUNCTION square (p_num IN NUMBER) RETURN NUM; 
END math_pkg;

CREATE OR REPLACE PACKAGE BODY math_pkg IS 

  FUNCTION square 
	  (p_num IN NUMBER) 
	RETURN NUMBER IS
	  v_num NUMBER := 0;
  BEGIN 
    v_num := p_num * p_num;
    RETURN v_num;
  END square;
  
END math_pkg;

BEGIN 
	DBMS_OUTPUT.PUT_LINE(math_pkg.square(5));
END;
```

# chapter 14: Introduction to dependencies

**What are dependencies?**

When a stored subprogram (procedure, function, package) references another database object (a table, view, sequence, another procedure, etc), a **dependency relationship** is created

- The object doing the referencing = **dependent object**
- The object being referenced = **referenced object**

Example: A procedure that SELECTs from the EMPLOYEE table. That procedure is dependent, EMPLOYEES is referenced

**Direct vs Indirect Dependencies**

- **Direct Dependency:** Object A directly references Object B
- **Indirect Dependency:** Object A references Object B, which references Object C. So A has an indirect dependency on C.

Example: Think of the chain : `ProcedureA → EMP_VW (view) → EMPLOYEES(table)` 

- ProcedureA has a **direct** dependency on EMP_VW
- ProcedureA has an **indirect** dependency on EMPLOYEES

**Valid vs Invalid Status:**

Every schema has a status stored in USER_OBJECTS: either VALID or INVALID

- When a referenced object is modified or dropped, Oracle automatically marks all the dependent objects as INVALID
- The next time an INVALID object is called, Oracle **automatically attempts to recompile it** (implicit recompilation)
- If recompilation is successful, the status becomes VALID
- If recompilation fails, object stays INVALID and an error is returned.

**Local vs Remote Dependencies**

- **Local Dependency:** Both objects are in the same database. Oracle manages these automatically
- **Remote Dependency:** Referenced objects in a different database. Automatic management works differently.

**Viewing Dependencies**

Direct Dependencies → query `USER_DEPENDENCIES` or `ALL_DEPENDENCIES`:

```sql
SELECT name, type, referenced_ame, referenced_type 
FROM user_dependencies
WHERE referenced_name IN ('EMPLOYEES', 'EMP_VW');
```

Direct **and** Indirect Dependencies → use the UTLDTREE script which creates:

- `DEPTREE_TEMPTAB` table that holds dependency data
- `DEPTREE_FILL` procedure to populate it.
- `DEPTREE`  and `IDEPTREE` views to display the results.

**WorkFlow:** 

```sql
-- Step 1: populate for a specific referenced object
BEGIN 
	deptree_fill ('TABLE', 'SCOTT', 'EMPLOYEES');
END;

-- Step 2: Query the tree
SELECT nested_level, type, name
FROM deptree
ORDER BY seq#;
```

`NESTED_LEVEL` tells you how many hops away from the referenced object. Level 0 means the referenced object itself. 

**Explicit Recompilation (ALTER … COMPILE)**

Instead of waiting for implicit recompilation, you can force it. When you recompile an object, oracle first recompiles any invalid dependencies it has

```sql
ALTER PROCEDURE procedure_name COMPILE;
ALTER FUNCTION function_name COMPILE;
ALTER PACKAGE package_name COMPILE [PACKAGE | SPECIFICATION | BODY];
ALTER TRIGGER trigger_name COMPILE;
```

**When Recompilation :** 

FAILS (Stays Invalid)

- Referenced object was dropped or renamed
- Data type of a referenced column was changed
- A referenced column was dropped
- A referenced view was replaced with different columns
- A parameter list of a referenced procedure was modified.

SUCCEEDS (becomes VALID again)

- New columns were **aded** to a referenced table (as long as INSERTs have column list and no new NOT NULL constraint)
- A private table was dropped but a public table with the same name and structure exists.
- Only the PL/SQL body of a referenced procedure was modified (not the spec/signature)

**Minimizing Dependency Failures (Best Practices)**

- Use `%ROWTYPE` for record declarations
- Use `%TYPE` for variable declarations
- Use `SELECT *` instead of listing specific columns
- Always include a column list in INSERT statements

**Key Rule:** When a standalone procedure references a packaged subprogram:

| **What changed**  | **Effect on Standalone procedure** |
| --- | --- |
| Package **body** only changed  | Standalone procedure stays VALID |
| Package **specification** changed | Standalone procedure becomes INVALID |

The reverse also applies. If a standalone procedure referenced inside a package body changes, the package body becomes invalid but the package specification stays VALID. Bottom line is that you should put related subprograms together to minimize the invalidation cascades.