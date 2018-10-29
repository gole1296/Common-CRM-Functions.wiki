## Mark a field Required / Recommended / Not Required

```javascript
CRM.setRequired(field, requirementLevel);          // Mark the field with the given requirement level
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| field                 |   string           |  schema name of field    |
| requirementLevel      |   string           |  * "none" = Not Required<br>* "recommended" = Recommended<br>*"required" = Required    |

The CRM.setRequired function is run on the client side when viewing a form, which means it can overwrite the requirement level set on a field from within the system. Be careful to ensure that you are not disabling the requirement level for a field that is critical in a process down the line. The requirementLevel variable should be lowercase, but the function will convert to lowercase regardless.

***
## Mark an Array of Fields Required / Recommended / Not Required

```javascript
CRM.setRequiredArray(fieldArray, requirementLevel);          // Mark the fields in the array with the given requirement level
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| fieldArray            |   array            |  schema name of fields   |
| requirementLevel      |   string           |  * "none" = Not Required<br>* "recommended" = Recommended<br>*"required" = Required    |

This functions much like the above, but it allows you to pass in array of multiple fields to mark them all with the requirement Level at the same time. This can make it much easier to manage updating multiple fields with minimal lines of code. The CRM.setRequiredArray will loop through all fields, giving them the indicated Requirement Level.

### Example

```javascript
function requiredArrayTest() {
     var fieldArray = [                    // Declare the array, with all field schema names
          "account",
          "contactid",
          "new_additionalcosts",
          "new_crmid"
     ];
     CRM.setRequiredArray(fieldArray, "required");   //Mark all fields in array as required
}

````
