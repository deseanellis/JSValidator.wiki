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
        validate.required("#email", options, "E-Mail");
    </script>
```