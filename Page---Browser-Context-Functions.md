## Page Context Function

You can glean a lot of information on a user and how they are viewing CRM using this function. It can be helpful to customize functions depending on the browser being viewed, a user's security role, and more.  All possible values will be listed below the example.


```javascript
/* The example on this page shows not only the CRM Common 
functions call, but also how it can be used in your own code. 
The function returns an array with values that provide context 
into the user or page. In order to access them, you need to create 
a new variable to assign the array to. The variable can be named 
anything you want, here I used "demo" and pass the value into an alert. */

function contextDemo() {
     var demo = CRM.pageContext();              //Assigning the returned array to a new variable
     alert(demo.entity);                        //Pop up alert window with logical name of current entity
     alert(demo.userGUID);                      //Pop up alert window with GUID of current user
}
```
<br>

|Array Field Name        | Returns            |    Description           |
|------------------------|--------------------|--------------------------|
| entity                 |   string           |  logical name of current entity |
| recordID               |   string           |  GUID of current record    |
| recordName             |   string           |  name of current record. If a user, will be Full Name    |
| orgName                |   string           |  name of the CRM Org     |
| clientURL              |   string           |   URL of current CRM   |
| userGUID               |   string           |  GUID of current user    |
| userRoles              |   array            |  array of all security role GUIDs assigned to current user    |
| userName               |   string           |  Full name of current user    |
| isDirty                |   boolean          |  returns true if any field on the form has been modified but not saved  |
| clientType             |   string           | "Web", "Outlook", or "Mobile"    |
| formName               |   string           |  string value of the form name current being used    |

<br>
As mentioned in the code comment above, you must assign the return results of this function to a variable in order to access the information. It returns an array, and each value can be called by using your variable name, a period, and the Array field name (see example above). This function allows you to store a bunch of helpful information in a single variable call within your code, then use clear and easy-to-read calls to access it moving forward.
<br><br>

```javascript
function anotherDemo() {
     var context = CRM.pageContext();   
     if (context.entity == "account") {
          alert("You are looking at an Account Record in CRM!");
     }
     else {
          alert("This is not an Account, it is the " + context.entity + " entity in CRM");
     }     
}
```