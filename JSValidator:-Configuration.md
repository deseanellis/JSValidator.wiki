### [Getting Started with JSValidator](#) > Configuration

JSValidator can validate various types of information stored in HTML input elements. JSValidator is built on one main object titled "validate". From this validate object, different validation methods can be called. Below are a list of the validation methods available in the main validate object.  
  
* Required - Used to validate input elements where the user is required to enter information.
* Email- Used to validate e-mail addresses. Regular expression is pre-defined.
* Date - Used to validate date inputs.
* URL - Used to validate URLs.
* General - Used to validate various input elements by character size, character type and input character matching of another element.  
  
All validation methods return the integer **1** when the validation has failed. All validation methods require three parameters. E.g.  

* validate.required(**id**, **object**,**placeholder**);