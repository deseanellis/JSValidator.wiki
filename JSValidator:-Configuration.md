### [Getting Started with JSValidator](https://github.com/deseanellis/JSValidator/wiki/Getting-Started-with-JSValidator) > [Installation](https://github.com/deseanellis/JSValidator/wiki/JSValidator:-Installation) > Configuration

JSValidator can validate various types of information stored in HTML input elements. JSValidator is built on one main object titled "validate". From this validate object, different validation methods can be called. Below are a list of the validation methods available in the main validate object.  
  
* Required - Used to validate input elements where the user is required to enter information.
* Email- Used to validate e-mail addresses. Regular expression is pre-defined.
* Date - Used to validate date inputs.
* URL - Used to validate URLs.
* General - Used to validate various input elements by character size, character type and input character matching of another element.  
  
All validation methods return the integer **1** when the validation has failed. All validation methods require three parameters. E.g.  

* validate.required(**id**, **options**, **placeholder**);  
  
  
  

## Method Definition
**Parameters Explained**  
_[data_type]_  

* id **[string]** - the HTML ID of the element to be validated. The ID must include the number sign(#). e.g. #username
* options **[object]** - an JavaScript object with properties and arrays of properties that are used to define the validation options for elements to be validated.
* placeholder **[string]** - a user-friendly name to be used in error/success messages are validation has been performed.

***  
**Error Messages**  
  
Error messages are displayed in a **[DIV]** with an ID of "frm-err". So create this DIV in a location where you want your error messages to be displayed. See code example below (the JS hideMsg function, closes the message when the user clicks on it).

```javascript
    <script>
    function hideMsg(id) {
        $(id).attr("style", "display:none");
    }
    </script>
```

`<div id="frm-err" style="text-align:center;" onclick="hideMsg(this)"></div>`  
***
**Method Execution**
  
The following code illustrates the required method of the main validate object:

```javascript
validate.required("#username", userOptions, "Username");
```