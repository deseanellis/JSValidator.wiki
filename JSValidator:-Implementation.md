### [Getting Started with JSValidator](https://github.com/deseanellis/JSValidator/wiki/Getting-Started-with-JSValidator) > [Installation](https://github.com/deseanellis/JSValidator/wiki/JSValidator:-Installation) > [Configuration](https://github.com/deseanellis/JSValidator/wiki/JSValidator:-Configuration) > Implementation
  
JSValidation methods required pre-defined options in order to execute. It is also recommended to place all methods to be executed in a main JavaScript function that can then be associated  with an onclick function either via pure JavaScript or JQuery. For this example we will use the onclick event handler in pure JavaScript and build one main function to hold our methods.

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
            capitalLetters: [0, 20],
            numbers: [1, 20],
            symbols: [0, 20],
            symbolsAllowed: false,
            symbolsDisallowed: false,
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
..* [check] - (boolean) Whether or not to perform length validation.
..* [min] - (integer) The minimum length for the content of the input.
..* [max] - (integer) The maximum length for the content of the input.
..* [errorMessage] - (string) The error message you would like returned if validation returns false.
* Characters - Defines the character types that are allowed/required within the content of the input.