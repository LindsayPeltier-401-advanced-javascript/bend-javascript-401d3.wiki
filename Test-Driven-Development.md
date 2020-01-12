## Test Driven Development (TDD)

We all start out writing code without ever considering why, if, or how to test the code in a meaningful way. In those early days, the code _is_ the test. If the test works, it's a pass. If it doesn't work, it's a fail. Often we spend a considerable time debugging. 

As our skill and understanding grows, so too does the complexity of the code we create. Test driven development becomes a necessity! TDD is a reshaping of how we approach code creation. Instead of write code THEN test, we are going to conceptualize our code and write the tests first! The code is written to satisfy the tests. 

Seem backwards? It might at first, but the beauty of this system is that our code is broken down into small, individually testable units. Imagine how easy it will be to debug your code if the system tells you exactly what and where it's broken?

**Test-Driven Development has three phases:**
1. Red is when we write tests that are definitely going to fail. Why? Because we do this first, before we've written any code. 
2. Green is where we write our code to match the tests, and hopefully they pass. If they don't, then there's a flaw or bug that needs some attention. 
3. Refactor to make our code cleaner, more readable, and more efficient. Whenever we refactor, we can test to ensure that the project stays functional. 