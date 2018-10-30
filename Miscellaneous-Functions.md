These functions cover a lot of random ground, but can be very helpful when tied to your customizations. Some of them do not require any inputs, and some are much more complicated.

## Format Phone Number (10 digit US Format)
```javascript
CRM.formatPhone(field);                  //Attempt to format a field to (###) ###-####
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| field                 |   string           |  schema name of field    |

This is a unique function, in that you can run easily run it directly from the control and it will format the phone number field. It works great to quickly and seamlessly format for a user as soon as a number is added to the field. It works by doing the following:
1. Takes an input field, and first confirms that the field contains data
2. If data is present, it will remove all none-numeric characters and check if the length == 10
3. If there are 10 digits, it will return the numbers in the following format before automatically saving the record:  (###) ###-####
4. If there are not 10 digits, the function will end and will not change anything

***

## Save Record
```javascript
CRM.saveRecord();                  //Will save the current record when triggered
```

Pretty self explanatory. This function can be very helpful if you have updated something on the form and want to save it without the user being required to manually save (or wait for the auto-save to kick in). Some other functions in this library reference the save feature.

***

## Open Quick Create Form
```javascript
CRM.openQuickCreate(entityName);                  //opens a quick created form for the target entity
```
|Parameter Name         | Type               |    Notes                                            |
|-----------------------|--------------------|-----------------------------------------------------|
| entityName            |   string           |  Logical name of the entity to open the form for    |

The quick create form being opened will use all existing field mappings if there is an existing relationship between the two entities. You must make sure that quick create forms are enabled on your target entity, and that you have created at least one form of that type.

***
## Show or Hide Business Process Flow
```javascript
CRM.showBPF(visible);                  //Removes the entire business process flow ribbon from the form
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| visible               |  boolean           | true or false            |

This function will first do a check to make sure that there is an active Business Process flow on the record. If so, it will hide the entirety of the ribbon. NOTE: Even if hidden, the BPF will still be active on the record. This is a cosmetic change only

***
## Refresh Web Resource
```javascript
CRM.refreshWebResource(name);                  // Refreshes web resource without reloading form
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| name                  |  string            | Name of Web Resource     |

The use case for this function is limited in scope, but a great example would be if you use an HTML web resource to display information on a form (for example, current status reason). When the status of the record is updated via workflow or ribbon commands, the web resource would typically only show the new status after a full form refresh. This command, when tied to a change in the status reason field, will refresh the web resource to show the new value without reloading the entire window.

***
## Open the Contents of a Lookup Field 
```javascript
CRM.openLookupRecord(field, newWindow);                  // Automatically opens a record from a lookup field
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| field                 |  string            | schema name of field     |
| newWindow             |  boolean           | true or false            |

This code will check a lookup field to ensure it contains data, and then will open the record automatically for the user. The `newwindow` input allows you to indicate if you would like the record to open up in the same window (`true`) or a newly created window (`false`)

**NOTE:** I have had this function work great in Dynamics CRM 2016 and above, but the newWindow functionality seems to be hit or miss in CRM 2015. No matter what I do it always opens in the same window.

***
## Filter a lookup field based on another field value
```javascript
CRM.filterLookup(filterField, referenceField, criteriaField);    // Filters a lookup on Entity A to show only records on Entity B that contain the same value
```
|Parameter Name    | Type         |    Notes                 |
|------------------|--------------|--------------------------|
| filterField      |  string      | schema name of lookup field to Entity B [the lookup field to be filtered]    |
| referencefield   |  boolean     | schema name of field who's value is being checked in Entity B [filter value] |
| criteriaField    | string       | schema name of field to check on Entity B                                    |

All right, this one takes a bit of extra explaining. For those on CRM 2015 (version 7.0.3 or above), Microsoft added functionality to lookup fields that allows you to filter / limit the values that show in a lookup field based on another lookup field on your form.

EXAMPLE: I have an Opportunity, which has lookups to both my Account and Contact entities. In order to make it easier for my users to fill in the primary contact, I can limit the lookup to only show contact records where the Account matches the Account listed on the Opportunity.

This function is useful in 2 situations:
1. You are on an earlier version of Microsoft Dynamics and the system does not have the functionality built in
2. You want to filter a field in a Business Process flow the same way that you could on the main form

You see, while Microsoft allows you to set the filter if the lookup field is on the main form, you cannot do so if the field is up in the Business Process Flow ribbon. In that case, you can pass in your details to this function and achieve the same result.

```javascript
CRM.filterLookup("new_primarycontact", "customerid", "new_account");
// 'new_primarycontact' is the schema name of the field that I am planning to apply the filter to. It is a lookup field to the contact entity
// 'customerid' is the schema name of the lookup to my Account record. So this is my reference field for the filter
// 'new_account' is the schema name of the field on the Contact entity that links it to an Account record. This is the field I am checking using the value of my reference field to apply the filter
```
***
## Form Reload and Refresh
```javascript
CRM.formRefresh(type);      // Either refreshes or reloads the current form
```
|Parameter Name    | Type         |    Notes                           |
|------------------|--------------|------------------------------------|
| type             |  integer     | 1 = Refresh  <br>    2 = Reload    |

The function should be passed in either a '1' or a '2' integer to indicate the type of form refresh you would like to have occur. If possible, I always recommending doing just a refresh as it is quicker and less obtrusive than a full form reload. To avoid prompts or errors, ensure the record is saved before refreshing or reloading.

1. Refresh - This will refresh just the body of the form, while leaving headers, footers, and web resources alone. 
2. Reload - this will reaload the entire window, and is similiar to hitting F5 on your browser

***
## Field / Tab / Section Exists
```javascript
CRM.fieldExists(field);                  //Returns true if field is on form
CRM.tabExists(tab);                      //Returns true if tab exists on form
CRM.sectionExists(tab, section);         //Returns tue if section exists in tab on form
```
|Parameter Name         | Type               |    Notes                 |
|-----------------------|--------------------|--------------------------|
| field                 |   string           |  schema name of field    |
| tab                   |   string           |  tab ID                  |
| section               |   string           |  section ID              |

The function returns true if the given control exists on the form, and false if it does not. Helpful for doing a quick check before executing some other code. These functions are also used by almost every other function in this library, to prevent error alerts from popping up.

***
## Set or Clear notification Bar on Form
```javascript
CRM.notificationBar(message, type, ID);         //Set a notification bar on the form
CRM.clearNotification(ID);                      //Clear the notification bar with the given ID
```
|Parameter Name         | Type               |    Notes                                      |
|-----------------------|--------------------|-----------------------------------------------|
| message               |   string           |  Message to be displayed in bar               |
| type                  |   string           |  "INFORMATION" <BR> "WARNING" <BR> "ERROR"    |
| ID                    |   string           |  unique ID of the warning (ex: "1")           |

The notification bar displays just below the header of the form, but above any other sections. You can have multiple notification bars displaying on a single record, and each "type" will show a different icon (or in the case of "INFORMATION", no icon). The notification bar will always be a yellow bar. The clear notification function will remove it from the form.

***
## Field Warning
```javascript
CRM.fieldWarning(field, message);         //Sets a warning on the field. Prevents the record from saving while active
```
|Parameter Name         | Type               |    Notes                                      |
|-----------------------|--------------------|-----------------------------------------------|
| field                 |   string           |  schema name of field                         |
| message               |   string           |  Message to display in warning to user        |

This functionality is also available in Business Rules from CRM 2013 onward. It will display a warning message directly on a field on the form, and will prevent the form from saving while active. Set it to trigger on change of the field so that it will clear if a user fixes their error

***
## Open Form
```javascript
CRM.openForm(formName);         //Opens the form with the given name
```
|Parameter Name         | Type               |    Notes                                      |
|-----------------------|--------------------|-----------------------------------------------|
| formName              |   string           |  string value of the form name                |

The function will take the string value name of the form passed to it and navigate to the form, provided it exists and is not the form currently in use.

***
## Security Role Check
```javascript
CRM.roleCheck(roleGUID);         //Check if current user has security role assigned
```
|Parameter Name         | Type               |    Notes                                      |
|-----------------------|--------------------|-----------------------------------------------|
| roleGUID              |   string           |  GUID of the security role to check           |

This function will first return an array of all security roles assigned to the current user, then cycle through them to look for a match (based on GUID) to the one provided as a parameter. If it finds a match, it will return true. If not, it will return false.