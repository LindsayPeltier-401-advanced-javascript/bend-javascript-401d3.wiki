## React Testing

Testing React applications often comes down to testing the individual components, much the same way as we have learned to unit test functions. There is an element of difficulty because React is state-based. 

The React documentation describes the two primary approaches: rendering component trees and running a complete app. Whether or when to use one method over another often comes down to iterative speed over a realistic browser environment. 

It is understood that we sacrifice iteration speed during testing if we opt for more realistic browser, full app browser testing. 

## The Importance of "Teardown"

When testing functional and class-based components, we need to render components to the DOM and it is a frequent mistake to NOT clean-up, essentially un-render the tested component after the test has run. This applies whether or not the test has passed. 

The best way to achieve this is with beforeEach and afterEach. Use of these functions allows us to mount and unmount components respectively. 

