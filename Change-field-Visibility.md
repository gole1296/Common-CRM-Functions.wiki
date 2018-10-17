Showing or Hiding fields in Microsoft Dynamics CRM can be controlled by Business Rules (Dynamics 2013 or later) or JavaScript. The benefit to using JavaScript is the ability to hide multiple fields at once, or even entire sections/tabs. Meanwhile, Business Rules require you to change the visibility on individual fields, which can be time consuming and difficult to manage.

**Show / Hide Field**

`CRM.showfield (field, visible);`

* **Parameter 1** - Field schema name, should be enclosed in quotes ("new_account")
* **Parameter 2** - Boolean to indicate if the field should be visible (true or false)

`EXAMPLE:  CRM.showField("new_example", false);                     //This will hide a custom field named "example".`
***

Show / Hide Section


Show / Hide Tab

Show / Hide Array of Fields

