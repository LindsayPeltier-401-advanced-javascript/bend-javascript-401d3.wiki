## What is Composition?

In React, composition is a pattern of the component model, and also a familiar concept in Object Oriented Programming. Instead of inheriting properties from a base class, it describes a class that can reference one or more objects of another class as instances. It's how we build components from other components, of varying complexity and specialization through props. Depending on how generalized these components are, they can be used in building many other components.

## Inheritance

When a child class derives properties from its parent class, this is known as inheritance. 

## Which is Better?

Both Inheritance and Composition, aim towards code reuse and cleaner code structure. React does not say Composition is better than Inheritance, but React recommends use of Composition over Inheritance because, in React, everything is a component. This is one of the primary reasons that composition is a better approach than inheritance for code reuse. React's use of composition and Props allows for ample flexibility. 

Composition just fits better within the React’s component structure.