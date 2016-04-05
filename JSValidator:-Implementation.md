### [Getting Started with JSValidator](https://github.com/deseanellis/JSValidator/wiki/Getting-Started-with-JSValidator) > [Installation](https://github.com/deseanellis/JSValidator/wiki/JSValidator:-Installation) > [Configuration](https://github.com/deseanellis/JSValidator/wiki/JSValidator:-Configuration) > Implementation
  
JSValidation methods required pre-defined options in order to execute. It is also recommended to place all methods to be executed in a main JavaScript function that can then be associated  with an onclick function either via pure JavaScript or JQuery. For this example we will use the onclick event handler in pure JavaScript and build one main function to hold our methods.
## JSValidator Styles
The JSValidator CSS stylesheet is required for the colouring of text and inputs after the validation process. Below is all the code required for the CSS stylesheet along with inline commenting on how JSValidator uses these styles. You can change the colours used in the stylesheet to suit your needs.  
  
```css
.errorInput {
        /* The border color of the HTML element input when the validation returns an error*/
	border-color: #990000;
}

.successInput {
        /* The border color of the HTML element input when the validation returns a success*/
	border-color: #5CB85C;
}

.errorLabel {
        /* The text color of input's label for aa error message */
	color: #990000;
}

.successLabel {
        /* The text color of input's label for a success message */
	color: #5CB85C;
}

.inputWrapper {
        /* The positioning attribute of the input element. DO NOT CHANGE */
	position: relative;
}

.errorIcon {
        /* The text color of the HTML span tag inner text created to display the input's error icon */
	color: #990000;
}

.successIcon {
        /* The text color of the HTML span tag inner text created to display the input's success icon */
	color: #5CB85C;
}

.errorBlock {
        /* The text color of the HTML span tag inner text created to display the input's error message */
	color: #990000;
}

.successBlock {
        /* The text color of the HTML span tag inner text created to display the input's success message */
	color: #5CB85C;
}
```  
## JSValidator Options
**Required**  
  
```javascript
    <script>
    var options = {
      errorMessage: "Enter your [placeholder].",
      successMessage: "You have entered your [placeholder]."
    };
    </script>
```

For the required method only the properties **errorMessage** and **successMessage** need to be set. These options are stored in the JavaScript object "options". To execute the required method on an input used for users to enter their usernames, using this pre-defined options object we do the following:  
  
```javascript
    <script>
        validate.required("#username", options, "Username");
    </script>
```
***
**E-Mail**  
  
For e-mail validation, the email method only requires the properties **errorMessage** and **successMessage**. Therefore for the example below we can use the same options object we created earlier.
  
```javascript
    <script>
        validate.email("#email", options, "E-Mail");
    </script>
```
***
**Date**  
  
For date validation, the date method requires the same properties as [required] and [email] with the addition of **dateFormat**. The Date Format specifies the format of the date in the input field. As of version 1.3 only mm/dd/yyyy is supported. The Date validation does not support hours, minutes and or seconds.

```javascript
    <script>
    var dateOptions = {
      errorMessage: "Enter your [placeholder].",
      successMessage: "You have entered your [placeholder].",
      dateFormat: "mm/dd/yyyy"
    };
    </script>
```

The following code defines how to execute a date validation:
  
```javascript
    <script>
        validate.date("#startdate", dateOptions, "Start Date");
    </script>
```
***
**URL**  
  
For URL (Universal Resource Locators), commonly referred to as web links, the same options object used for [required] and [email] can be used. The following code defines how to execute a URL validation:
  
```javascript
    <script>
        validate.date("#startdate", dateOptions, "Start Date");
    </script>
```
***
**General**  
  
General validation is the most powerful validation method within the main validate object. General validation can valid input character sizes, character types and has the ability to validate content matches with other input elements. The options for general validation is quite lengthy. Please see below:

```javascript
    <script>
    /*****************************************
    Validation Options for Password Validation
    ******************************************/
    var generalOptions = {
        errorMessage: "Your [placeholder] is not valid.",
        successMessage: "",
        length: {
            check: true,
            min: 5,
            max: 20,
            errorMessage: "Your [placeholder] must be between 6 and 20 characters"
        },
        characters: {
            check: true,
            commonLetters: [0, 20],
            capitalLetters: [1, 20],
            numbers: [1, 20],
            symbols: [1, 20],
            symbolsAllowed: false,
            symbolsDisallowed: true,
            symbolsList: [
               "@", "$", "%"
            ],
            errorMessage: "Your [placeholder] must contain at least one digit."
        },
        confirm: {
            check: false,
            fieldId: "#confirm-password",
            errorMessage: "Your confirmed password does not match."
        };
    </script>
```  
**Options Explained**  
  
In the example above we have defined a list of new properties to the options object we used in our earlier examples. These are explained below:  
  
* Length - Defines the required length for the content of the input. 
  * **[check]** - _(boolean)_ Whether or not to perform length validation.  
  * **[min]** - _(integer)_ The minimum length (Greater than 5, therefore must be 6 and over) for the content of the input.  
  * **[max]** - _(integer)_ The maximum length for the content of the input.  
  * **[errorMessage]** - _(string)_ The error message you would like returned if validation returns false.  
* Characters - Defines the character types that are allowed/required within the content of the input.
  *  **[check]** - _(boolean)_ Whether or not to perform character type validation.  
  *  **[commonLetters]** - _(array: integer)_ First value is the minimum amount of common letters that are required. Second value is the maximum amount of common letters that are required.  
  *  **[capitalLetters]** - _(array: integer)_ First value is the minimum amount of capital letters that are required. Second value is the maximum amount of capital letters that are required.  
  *  **[numbers]** - _(array: integer)_ First value is the minimum amount of digits(integers) that are required. Second value is the maximum amount of digits that are required.  
  *  **[symbols]** - _(array: integer)_ First value is the minimum amount of symbols that are required. Second value is the maximum amount of symbols that are required.  
  *  **[symbolsAllowed]** - _(boolean)_ Treat [symbolsList] values as the only symbols that are allowed within the content of the input.  
  *  **[symbolsDisallowed]** - _(boolean)_ Treat [symbolsList] values as the only symbols that are **NOT** allowed within the content of the input.  
  *  **[symbolsList]** - _(array: string)_ The list of symbols that are governed by the declared rules in [symbolsAllowed] or [symbolsDisallowed].  
  *  **[errorMessage]** - _(string)_ The error message you would like returned if validation returns false.  
* Confirm - Match the content of input with the content of another input.
  *  **[check]** - _(boolean)_ Whether or not to perform character type validation.  
  *  **[fieldId]** - _(string)_ The ID of the input field that is to be matched with the main field. IDs must begin with number sign (#).  
  *  **[errorMessage]** - _(string)_ The error message you would like returned if validation returns false.  
  
The above options define the following rule  
> The input field must be between 6 and 20 characters in length, contain at least 1 capital letter, 1 number and 1 symbol. But the symbol used cannot be one of the following: "@,$,%".  
  
The following code defines how to execute a URL validation:
  
```javascript
    <script>
        validate.general("#password", generalOptions, "Password");
    </script>
```
***
**Build Single Function to Handle Full Form Validation**  
  
The perform full form validation, it is best to store all methods in a function that will return true or false depending on the results of each validation request. An example of the code to implement this can be found below:  
  
```javascript
    <script>
        function formValid(){
            if (validate.required("#username", options, "Username") == 1) {return false;}
            if (validate.required("#password", options, "Password") == 1) {return false;}
            if (validate.general("#password", generalOptions, "Password") == 1) {return false;}
            
            return true; //If all validation requests succeeded
        }
    </script>
```  
  
```html
<form method="post" action="">
    <div>
        <label for="username">Username: </label>
        <input id="username" type="text" />
    </div>

    <div>
        <label for="password">Password: </label>
        <input id="password" type="password" />
    </div>

    <div>
        <button type="submit" onclick="formValid()">Login</button>
    </div>
</form>
```  
  
On ASP.NET you can use the following for your submit button:  
  
```html
    <asp:LinkButton ID="btnSubmit" runat="server" Text="Login" OnClientClick="if (!formValid()) return (false);" OnClick="btnSubmit_Click" />
```  
_(Replace btnSubmit_Click with your code-behind function.)_