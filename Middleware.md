## Nobody like a middleman, but middleware might just be the exception when it comes to servers!

**What is Middleware?**
Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. 

**What exactly can Middleware do?**
* Execute any code.
* Make changes to the request and the response objects.
* End the request-response cycle.
* Call the next middleware function in the stack.

I think of middleware as a crossing guard, with specific parameters to aid the process and make sure everything moves on as expected and in an orderly fashion. This is especially true because in the same way that a crossing guard follows the right of way rules and traffic patterns, middleware is very specific about what order it executes and what routes are included. Where and in what order middleware is placed in code is very important to overall efficiency and function. 