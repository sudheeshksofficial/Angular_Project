package.json

run project 

-- scripts

-- angular dependencies

-- dev dependencies



--- if adding bootstrap needs to added angular dependencies

--- if jasmin/karma for testing or other development dependencies are added dev dependencies

---------------------------------------------------------------------------------------------------------

Configuration file for angular - angular.json
project settings and linkages

----------------------------------------------------

main.ts first file get executed

-------------------------------------------

components - break angular app to managable parts
used to structure app to modelar components like header footer

all components needs to be imported in appcomponent

standalone component vs non standalone component

non standalone coponents need to be declare on app.module.ts file before 16th verstion of angular
standalone no declaration needed here after agular 16

----------------------------------------------------------

Decorator

@component - each component is defined using this decorator
it can have multiple properties selector,imports,templateUrl : ,styleUrl

as "prefix": "app", set to app on angular.config the first component execute is app

----------------------------------------------------------------
Data binding
connecting data between two entities
allowing component logic communication with template 

One way data binding
two way data binding

1 way - 
interpolation
property binding
event binding

2 way
[(ngModel)]

-------------------------------------------------

Signals - without zone.js to change data
runs event =>  changeDetection:ChangeDetectionStrategy.OnPush

effect runs when signal value changes

computed functions 
firstName = signal('John');
lastName = signal('Doe');

fullName = computed(() => this.firstName() + ' ' + this.lastName());


effect function runs only when signal value get changes

angular 16 - signal developer
17 - signal stable
18 - zonelesss change detection with signals 
19 - linked signal with developer preview

signal -  i control with set or update
computed signal - angular controls 

linked signal - angular controls but i can updated it with set

Life cycle hooks - series of methods angular calls at each stage of component lifecycle.
hooks allowed developers to execute specific codes at specific points such as component initialization updated and destroyed.

when component created angular create instance in dom and then it will render and see on web.


Pipes - transforming the formatted data in angular components

step : 
1. create new pipe class
2. implement the PipeTransform interface
3. add tranform logic
4.Declare pipe in class and use it 

usage : 
formatting data like date time currency
convert data type - string to upper lower case
calculation/aggregation - sum and aggregation of data
filter /sort data

pure pipe : executes when input value changes 
impure : executes every change detection cycles regardless input value changes
example : async pipe is impure

Forms
Template driven
Reactive forms

Template driven
steps : 
1.import forms module
2.build template
3.add ngform directive to convert html form to template driven added in form element.
this creates form group instance from the form
4. Form control to define each value and its validation
5.ngsubmit for submission

Reactive form
steps:
1. import ReactiveForms module
2. create a form instance using FormGroup
3. create a Form template and map forminstance to formgroup
4. add form controls to your template form yield
5. handles form submission



