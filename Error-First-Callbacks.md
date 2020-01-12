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

 