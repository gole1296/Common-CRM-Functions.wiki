Showing or Hiding fields in Microsoft Dynamics CRM can be controlled by Business Rules (Dynamics 2013 or later) or JavaScript. The benefit to using JavaScript is the ability to hide multiple fields at once, or even entire sections/tabs. Meanwhile, Business Rules require you to change the visibility on individual fields, which can be time consuming and difficult to manage.

```javascript
CRM.showField(field, visible);                                // Show or hide a single field
CRM.showSection(tab, section, visible);                       // Show or hide an entire section
CRM.showTab(tab, visible);                                    // Show or hide a tab
CRM.showFieldArray(fieldArray, visible);                      // Show or hide all fields in an array
```

***

## INPUT PARAMETERS

|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| field                 |   string           |  schema name of field    |
| tab                   |   string           | Name of tab on form      |
| section               |   string           | Name of section          |
| visible               |  boolean           | true or false            |

When inputting paramaters, always be sure to use the schema name or ID, rather than the display name. You can find the schema names in the field / control sections of the form editor if you do not know them. If a field or section does not exist on the form, a message will print to the console log notifying you of which control does not exist. No other visible error will be thrown.

***
## EXAMPLES

```javascript
// shows a field that was otherwise hidden
CRM.showField("telephone1", true);
```


```javascript
// Hides an entire section on a form by giving tab name, section name, and the boolean
CRM.showSection("Summary", "Summary_section_3", false);
```


```javascript
// Shows the entire summary tab if it was hidden
CRM.showTab("Summary", true);
```


```javascript
// Creates an array of fields and passes them into the function to hide all at once
var fieldsToHide = [
    "telephone1",
    "new_businessphone",
    "description",
    "new_country"
];

CRM.showFieldArray(fieldsToHide, false);
```

