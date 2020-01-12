This [video](https://www.youtube.com/watch?v=Pov477mI57A) by David Connelly provides an excellent walkthrough of javascript's error-first callback pattern. Aside from the quick and thorough information, this video is a standout because of David's Scottish accent, which is so pleasant!

Using the power of a callback (which is a function passed as an argument to another function), we can gain a lot of control over how and when we get information related to an error. 

**The code from the video:**

`const fs = require('fs');`
`const fileLocation = __dirname + '/info.txt';`

`let info = fs.readFile(fileLocation, 'utf8', function(err, data) {`
`     if(err) {`
`         console.log(err);`
`    } else {`
`         console.log(data);`
`    }`
`});`
`console.log(info);`

In this example, we are defining the file to be associated by using fileLocation and assigning it a file path (/info.txt). 

The code goes on to say, "Hey, Javascript, for info, look in the file I specified and if you come across a problem, give me the details. Otherwise, give me the response data. 

The beauty of this pattern is that we have control over what is returned. If there's an error, I could tell the program: "console.log('awww shucks') if I wanted. There are certainly best practices, and the goal is to create meaningful error and data returns so that we have maximum insight into the performance and function of our code.    

