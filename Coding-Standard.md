# Coding Standards: (Python)
### Naming Conventions:

### Variable Name:
Variable name should follow camelCase coding standard. For multiple word variable the first word should be in **“lower case”** and the next word will start with **capital letter**. 
##### Example: 
thresholdOfSalt<br/>
myName<br/>
for Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use general naming convention).<br/>
Examples
isIngridient = True

### Constants Name:
Constants are usually defined on a module level and written in all capital letters with underscores separating words. <br/>
#### Examples
SALT_THRESHOLD <br/>
TOTAL_ORDER <br/>

### Method Name:
Method name should in lower case. For multiple word variable the should in **“lower_case_with_underscores”**.  <br/>
#### Example: 
def is_vendor():<br/>
 ….print("Hello from a function")<br/>

### Package and Module Names:
Package or module name should in lower case and short. For multiple word variable the should in **“lower_case_with_underscores”**. <br/>

### Class Name:
 Class names should normally use the **Pascal Casing** convention.<br/>
#### Example:
class AddVendor:<br/>
….x = 5

### Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

### Indentation:
Use 4 spaces per indentation level.
#### Example:
if (thisOneThing and thatAnotherThing): <br/>
….do_something() <br/>
