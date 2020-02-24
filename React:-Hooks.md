Hooks interact with function-based components, giving them access to lifecycle hooks, local state and others features that were only available on class-based components up to this point. 

In React, it has previously been hard to reuse state-based logic between components. There isn't a way to “attach” reusable behavior to a component. Previous methods to address this problem include patterns like render props and higher-order components, but these patterns require you to restructure your components and make the code hard to follow. 

With Hooks, you can reuse stateful logic without changing your component hierarchy!

**Important aspects of a hook lifecycle**
1. As long as the component is not unmounted, re-renders do not create new hook-related functions and objects, such as the setState callback from useState. 
2. When the component is unmounted, all hook-related functions and objects are discarded.
3. If the component is mounted again, the hook will start from scratch, functions and objects will not be the same from before. [(source)](https://reactjs.org/docs/hooks-intro.html#motivation)