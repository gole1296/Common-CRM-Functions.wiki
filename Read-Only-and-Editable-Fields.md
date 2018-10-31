Fields can easily be marked as read only via Business Rules in Dynamics CRM 2013 and beyond. However, it becomes much more difficult to use Business Rules once you have a large number of fields to update. The interface can quickly become burdensome and clunky. The following functions allow you to set not only fields, but tabs / sections / whole forms as read only with a single line of code.<br><br>
**IMPORTANT** - Client side scripting like this is not a secure way to lock down fields. If you have sensitive information (like Social Security numbers) that need strict controls, you should use Field Security within CRM to lock down the field by user
<br>
[Single Field Locking](https://github.com/gole1296/Common-CRM-Functions/wiki/set-a-field-to-be-read-only-non-editable)<br>
[Lock an Array of Fields](https://github.com/gole1296/Common-CRM-Functions/wiki/Read-Only-and-Editable-Fields#set-an-array-of-fields-to-be-read-only)<br>
[Lock All Fields in a Section](https://github.com/gole1296/Common-CRM-Functions/wiki/set-all-fields-in-a-section-to-be-read-only)<br>
[Lock All Fields in a Tab](https://github.com/gole1296/Common-CRM-Functions/wiki/set-all-fields-in-a-tab-to-be-read-only)<br>
[Lock All Fields on Form](https://github.com/gole1296/Common-CRM-Functions/wiki/set-all-fields-on-the-form-to-be-read-only)<br><br>
## Set a field to be Read Only (Non-Editable)
<br>

```javascript
CRM.setReadOnly(field, locked);          // Set a field as editable or read only
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| field                 |   string           |  schema name of field    |
| locked                |   boolean          |  * true = Read-Only<br> * false = Editable    |

Much like the setRequired functions, marking a field as Read-Only or editable will overwrite what has been set on the form functionally (through the field settings). Also be aware that this function does not discriminate between users, and the fields will be locked or unlocked regardless of if it is a base user or an admin viewing the form. (For more granular control, pair this with the CRM.pageContext function to check user security roles to leave fields unlocked for an admin).


***

## Set an Array of Fields to be Read Only
<br>

```javascript
CRM.setReadOnlyArray(fieldArray, locked);          // Set a field as editable or read only
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| fieldArray            |   array            |  schema names of fields  |
| locked                |   boolean          |  * true = Read-Only<br> * false = Editable    |

This function works similiar to the one above, but can handle an array with multiple fields being passed into it. Helpful if the fields that need to be changed exist in various sections on your form. The function will first check to see if the field exists on the form, and will bypass the action if it does not. Fields not present on the form will be logged in your console for reference.

### Example

```javascript
function lockedArrayTest() {
     var fieldArray = [                    // Declare the array, with all field schema names
          "account",
          "contactid",
          "new_additionalcosts",
          "new_crmid"
     ];
     CRM.setReadOnlyArray(fieldArray, true);   //Set all fields in the array to read only (non-editable)
}

````

***

## Set All Fields in a Section to be Read Only
<br>

```javascript
CRM.setReadOnlySection(tabName, sectionName, locked);          // Set all fields in section as editable or read only
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| tabName               |   string           |  tab ID                  |
| sectionName           |   string           |  section ID              |
| locked                |   boolean          |  * true = Read-Only<br> * false = Editable    |

This function loops through all of the controls on the form, and checks to see if they are in the given section ID. If so, they are locked or unlocked depending on the parameter passed in. I like this function, as it means all I have to do is add a field into a given section on my form, and it will automatically be marked as required without any modification to code or business rules.

### Example

```javascript
function lockedSectionTest() {
     CRM.setReadOnlySection("tab_6", "tab_6_section_2", false);   //Set all fields in Section 2 of Tab 6 to editable
}

````
***

## Set All Fields in a Tab to be Read Only
<br>

```javascript
CRM.setReadOnlyTab(tabName, locked);          // Set all fields in tab as editable or read only
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| tabName               |   string           |  tab ID                  |
| locked                |   boolean          |  * true = Read-Only<br> * false = Editable    |

Same as above, but for all fields in an entire tab

### Example

```javascript
function lockedSectionTest() {
     CRM.setReadOnlyTab("tab_6", false);   //Set all fields in Tab 6 to editable
}

````
***

## Set All Fields on the form to be Read Only
<br>

```javascript
CRM.setReadOnlyAllFields(locked);          // Set all fields to editable or read only
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| locked                |   boolean          |  * true = Read-Only<br> * false = Editable    |

This function will lock all fields on a form, or unlock them, as needed. This can be helpful if you would like to prevent users from changing information on a form without setting it to an inactive state, which has other side effects. You can also use this as an initial step to set all to read only, then unlock fields / sections / tabs as appropriate

### Example

```javascript
function lockedAll Fields() {
     CRM.setReadOnlyAllFields(true);   //All Fields on the form marked as read only
     CRM.setReadOnlySection("tab_6_section_2", false)   //Unlocks just the fields in this section
}

````
