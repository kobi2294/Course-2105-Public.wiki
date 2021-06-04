## Day 19 - Modules Pipes and Directives
### Projects:
|     |     |
| --- | --- |
| [Fun with Pipes](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2019/fun-with-pipes) | Introduction to angular pipes |
| [Fun with Directives](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2019/fun-with-directives) | Introduction to Element Directives |
| [Fun with Templates](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2019/fun-with-templates) | Introduction to templates and structural directives |

### About angular Modules
* We talked about the 2 main fatures of angular core engine: 
    - The Dependency Injection platfrom
    - The HTML Templating platform
* We explained that a module object serves as a basic container unit that:
    - Declares "html" extension objects such as Pipes, Directives and Components
    - Provides dependencies in the root injector
* We talked about the relationship between html extension objects and the modules
    - Each such object (Pipe, Directive and Component) must be decalred by exactly one module. The module that decalres it, owns it.
    - Each component owned by a module may use everything else owned by that module
    - In order component template owned by module A, to use object O1 decalred in module B:
        * Module A must import module B
        * Module B must export O1
* We explained that servies (and in fact any other typescript class) are not owned by any module so they may be used anywhere. But a module may provide a service in the root injector thus making it available for all other classes to consume in the constructor.
* We defined various types of "Best Practice" modules
    - App Module: the main module of the application
    - Featuer Module: Containing several related views, and perhaps services that relate to these views
    - Router Modules: accompany the app module and each feature modules to define the routing rules
    - Shared Module: Contains Pipes, Components and Directives that can be shared by many feature modules, and is therefore imported directly into each one of them
    - Core Module: Defines services, and is therefore usually only imported by the app module

### Introduction to Pipes
* We talked about what is a pipe and how it is used to affect binding results
* We saw the `date` pipe and how to use it and pass parameters to it
* We saw how to create custom pipes
* We talked about **pure** pipes and what is special about them when it comes to performance

### Introcution to Element Directives
* We talked about what is a directive and how it works internaly
* We talked about `ElementRef` and how to pass it to the directive and use it to change the properties of the host
* We talked about the Renderer and why it is needed
* We talked about how to use `HostBinding` to affect the host properties
* We talked about `HostListerner` and how to use it to register to host events
* We talked about how to pass event data to `HostListener` functions
* We talked about how to pass inputs to the directives
* We saw how to define events as output of directives
* We talked about how to use the shortcut syntax for inputs that have the same name as the directive
* We talked about the `selector` property and the fact that we can use any CSS selector to select the directive

### Templates in angular
* We talked about the `ng-container` element and that it does not appear in the end result HTML while it's content does
* We talked about the `ng-template` element and that it is a way to define a template
* We talked about how to define local variables in the template and bind to them
* We talked about how to create an instance of the template using the `ngTemplateOutlet` directive
* We saw how to pass context to the template outlet, where the local variables derive their value
* We saw that we can use the `$implicit` key to define a default value for the local values

### Structural Directive
* We saw that the star directive syntax is just a syntactic suger that angular replaces with `ng-template`
* We saw the more detailed syntax that we can use as an alternative to the star directive syntax, and used it with `ngIf` and `ngFor`
* We said that directives that are placed on templates, can get the template instance using dependency injection by asking for a `TemplateRef<any>` object
* We saw that we can also ask for the `ViewContainerRef` object in order to get access to the point in the DOM where the directive is placed
* We saw that we can create instances of the template and use the `ViewContainerRef` in order to inject these instances into the DOM
* We wrote our own version of `*ngIf`
* We explained the rules of the microsyntax used for star directives

 
