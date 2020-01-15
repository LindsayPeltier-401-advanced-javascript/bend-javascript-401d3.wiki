## Every Request Needs a Good Response 

You might recognize "res" as one of the parameters we use with route handlers. Whenever an express application receives an HTTP request, the response object sets up and describes what is supposed to happen.

## Here's a useful [chart](https://expressjs.com/en/guide/routing.html) on various response methods:

     res.download() -> prompt a file to be downloaded
     res.end() -> end the response process
     res.json() -> send a JSON response
     res.jsonp() -> send a JSON response with JSONP support
     res.redirect() -> redirect a request
     res.render() -> render a view template
     res.send () -> send a response of various types
     res.sendFile() -> send a file as an octet stream
     res.sendStatus() -> set the response status code and send its string representation as the response body
