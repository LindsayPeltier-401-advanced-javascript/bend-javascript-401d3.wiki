## Props

React divides the user-interface into little reusable pieces. The more complex the application, the greater the need for those components to share data with each other. This "communication" is achieved through the use of props.

“Props” is a special keyword in React, which stands for properties and is being used for passing data from one component to another.
* Data is passed in a uni-directional flow, one way from parent to child
* Props data is read-only, which means that data coming from the parent should not be changed by child components
* Props are immutable

## Using Props in React
* Define an attribute and its value(data)
* Pass it to child component(s) by using Props
* Render the Props Data