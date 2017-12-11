# Intermediate HTML

## Objectives
* Write valid HTML tables
* Write validated HTML forms

## HTML tables
* Table rows and data
* Table header and body
* Exercise 03: pokemon table
* Tags: `<table>`, `<thead>`, `<tr>`, `<td>`, `<th>`

## HTML forms
* Use the `<form>` tag
* Use the `<input>` tag
* Use the `<label>` tag
* Write simple validations

### The `<form>` tag
* It is a container to put the inputs
```HTML
<form action="/my-form-submitting-page" method="post">
  <!-- All our inputs will go in here -->
</form>
```
* `action` - the URL to sendo form data to
* `method` - the type of HTTP request

### The `<input>` tag
* The input tag creates interactive controls
* The `type`attribute determines the type of the input
```HTML
<input type="text">
<input type="date">
<input type="color">
<input type="file">
<input type="checkbox">
```
* The `placeholder` attribute is a temporary text

### The `<label>` tag
* Add captions to individual elements on the form
* Two syntax forms
  1. Put the input inside label
  1. Using for and id attributes

### Simple validations
* The `required` attribute validates that an input is not empty
* There are also type validations
* Validations are also made using JavaScript and from the back end

### Other inputs
* `<radio>` tag (radio button)
* `<select>` tag (drop-down menu)
* `<textarea>` tag (inputs for more than one line)

