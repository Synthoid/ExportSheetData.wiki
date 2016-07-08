File Structure
--------------

Export Sheet Data's code is split into three files:

**ExportSheetData.gs**

This is were data is formatted and exported. Parameters are passed in by the sidebar then examined to properly format exported data. Overall, there's not much to say about this file besides it's the core of Export Sheet Data.

**Sidebar.html**

This file creates the HTML needed for the sidebar to function. While ExportSheetData.gs handles the actual formatting, Sidebar.html is the front end of the add-on. In other words, the options available for users to adjust are all displayed through this file, and passed to the backend to properly format data as expected.

Sidebar.html is designed to be as lightweight as possible. This means using only CSS, HTML, and JavaScript to create a responsive interface. Use of heaver jQuery or AJAX libraries are best avoided to keep load and response times small.

**Spinner.html**

This file creates the spinner displayed while data is being compiled. The script is licensed under the MIT Licence from [Felix Gnass](http://spin.js.org/).