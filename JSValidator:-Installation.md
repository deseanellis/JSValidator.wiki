### [Getting Started with JSValidator](https://github.com/deseanellis/JSValidator/wiki/Getting-Started-with-JSValidator) > Installation

JSValidator is simple to install and use in your project. You can download the plugin from the JSValidator repository here on GitHub or use the direct link below:

[JSValidator Minified](https://github.com/deseanellis/JSValidator)

Since JSValidator is dependent on jQuery and Bootstrap 3 you will have to include the library. You can either download the JS and CSS files required for Bootstrap from the Bootstrap website or use the CDN.

[jQuery Website](https://code.jquery.com/)  
[Bootstrap 3 Website](http://getbootstrap.com/getting-started/)

The example below shows how your configuration should look for JSValidator to work. For simplicity you can just copy and paste the code below in the **[HEAD]** section of your HTML document.

```html
<!-- jQuery needs to be included first -->
<script src="https://code.jquery.com/jquery-1.12.2.min.js"></script>

<!-- Then includes bootstrap css and js files -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" />
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>

<!-- Finally include JSValidator JS Files -->
<link rel="stylesheet" href="https://liveapps.ellissol.com/cdn/JSValidator.styles.css" />
<script src="https://liveapps.ellissol.com/cdn/JSValidator.min.js"></script>
```