## Day 15 - Angular components in depth
### Projects:
|     |     |
| --- | --- |
| [Notepad](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2015/notepad-app) | Notepad application to practice components | 
| [Fun with content](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2015/fun-with-content) | Demonstrating `ng-content` |

### Modern CSS
* We talked about old fashioned CSS which was mostly good for describing documents
* We talked about the various old fashioned display values: `block`, `inline` and `none`
* We talked about the box model of CSS elements consisting of Content box, Padding, Border and Margin
* We showed why sometime its important to be able to set the size of an element, including the border and padding, 
* We showed that the `box-sizing` property takes care of that
* We introduced modern display values `grid` and `flex` which activate modern, more "ui friendly" layouts
* We saw that there are various "games" that help us to learn these technologies:
    - [Grid Garden](https://cssgridgarden.com/)
    - [Flex Froggy](https://flexboxfroggy.com/)
* We can also deep dive into these technologies from the excellent articles:
    - [The complete guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
    - [The complete guide to Flexboxes](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

### More Angular Directives
* We used `class.x` to conditionally add the class `x` according to a boolean value
* We used `style.x` to set a specific style property by binding
* We used them both to implement selection

### Custom components
* We saw how to create a component manually, and then used the generator to create them automatically
* We learned how to define inputs using the `@Input` decorator
* We saw how to populate inputs with values
* We saw how to use data binding to populate inputs
* We saw how to define output events
* We saw how to regiter to the events and respond to them
* We saw how to carry payload in the event, and consume it in the event handler

### lifecycle hooks
* We learned what are lifecycle hooks and how to use them
* We talked about several lifecycle hooks: 
    - `OnInit`
    - `OnDestroy`
    - `AfterViewInit`
    - `OnChanges`

### Using content in components
* We saw how to use `<ng-content>` to inject content into the component template
* We saw how to selectively inject only parts of the content using the "select" attribute



