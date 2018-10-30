## Get Field Value
```javascript
CRM.returnValue(field);                  //Will retrieve the value of the field
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| field                 |   string           |  schema name of field    |

Return Value will bring back different types of information based on the field type in CRM. Please refer to table below to see what value types are returned based on the field type.

|Field Type        |   Returned Value          |    Notes                       |
|------------------|---------------------------|--------------------------------|
|boolean           | true or false             |                                |
|text              | string                    |                                |
|date / time       | date and time as string   | Always the full date & time    |
|currency          | integer                   | Out to precision set on field  |
|decimal / float   | decimal / float           | Out to precision set on field  |
|option set        | integer                   | Option set numeric value       |

***
## Get Option Set Text Value
```javascript
CRM.optionSetText(field);                  //Retrieves text value of option set field
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| field                 |   string           |  schema name of field    |

While the first return value function brings back the numeric value, this will get the text value of the selected option set.

***
## Get Lookup Field Values
```javascript
CRM.getLookupValue(field);                  //Retrieves the id, name, and entity type of the lookup field in an array
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| field                 |   string           |  schema name of field    |

The function will return the lookup values for the field in an array. You will need to use this function to assign a value to a variable, then call each value as needed (See example)
```javascript
//EXAMPLE
var accountLookup = CRM.getLookupValue("account");                  //assign values to accountLookup variable
alert(accountLookup.id);                                  // Alert GUID of Account in lookup field
alert(accountLookup.name);                                // Alert string value of Account name in lookup field
alert(accountLookup.entityType);                          // Returns entity type (in this case, "account")
```
***
## Set Lookup Field Value
```javascript
CRM.setLookupValue(lookupField, name, id, entityType);                  //Sets a record into the given lookup field
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| lookupField           |   string           | schema name of field to have value set   |
| name                  | string             | string value of lookup record   |
| id                    | string             | GUID of lookup record |
|entityType             | string             | Entity type of lookup record|

The opposite of the above function. Lookup fields require the name, id, and entityType in order to properly assign a record. All 3 will need to be passed in, along with the schema name of the field to be set.