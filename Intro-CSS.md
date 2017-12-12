# Introduction to CSS

## Objectives
1. Define the "General Rule" of CSS
1. Correctly include CSS in your HTML files
1. Select elements by tag name, class and ID
1. Style elements with basic properties like color and background
1. Use Chrome CSS Inspector to debug HTML and CSS
1. Exercise: CSS Selector Scavenger Hunt

## The General Rule
```CSS
selector {
  property: value;
  anotherProperty: value;
}
```

## Where to place CSS
* Inline (`style` attribute)
* Internal (`style` tag)
* External (`link` tag)

## Colors in CSS
* Name
* Hexadecimal
* RGB
* RGBA (RGB + Alpha channel)

## Background
* Color
* Image (repeat, cover)

## Border
* style
* color
* width
* shortcut

## CSS selectors
* Element selector
```CSS
li {
}
```
* ID selector
```CSS
#name {
}
```
* Class selector
```CSS
.hello {
}
```
* Star selector
```CSS
* {
}
```
* Descendant selector (nested)
```CSS
li a {
}
```
* Adjacent selector (sibling)
```CSS
h4 + ul {
}
```
* Attribute selector
```CSS
a[href="http://www.google.com"] {
}
```
* nth of type
```CSS
ul:nth-of-type(3) {
}
```

## Inheritance
* If we set a property in a parent it can also affect to a child element

## Specificity
* If multiple styles target an element then the more closer or specific is choosen
* From least to more specific
1. Type selectors
1. Class, attribute and pseudo-class selector
1. ID selector
1. Inline style

## Resources
* [CSS Zen Garden](http://www.csszengarden.com/)
* [CSS colour names](http://colours.neilorangepeel.com/)
* [The 30 CSS Selectors You Must Memorize](https://code.tutsplus.com/tutorials/the-30-css-selectors-you-must-memorize--net-16048)
* [Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)
* [Specificity Calculator](https://specificity.keegan.st/)
