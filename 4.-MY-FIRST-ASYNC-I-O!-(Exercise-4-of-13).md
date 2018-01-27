 ## MY FIRST ASYNC I/O! (Exercise 4 of 13)  
   
  Write a program that uses a single asynchronous filesystem operation to  
  read a file and print the number of newlines it contains to the console  
  (stdout), similar to running cat file | wc -l.  
   
  The full path to the file to read will be provided as the first  
  command-line argument.  
   
 ─────────────────────────────────────────────────────────────────────────────  
   
 # HINTS  
   
  The solution to this problem is almost the same as the previous problem  
  except you must now do it the Node.js way: asynchronous.  
   
  Instead of fs.readFileSync() you will want to use fs.readFile() and  
  instead of using the return value of this method you need to collect the  
  value from a callback function that you pass in as the second argument. To  
  learn more about callbacks, check out:  
  (https://github.com/maxogden/art-of-node#callbacks).  
   
  Remember that idiomatic Node.js callbacks normally have the signature:  
   
     function callback (err, data) { /* ... */ }  
   
  so you can check if an error occurred by checking whether the first  
  argument is truthy. If there is no error, you should have your Buffer  
  object as the second argument. As with readFileSync(), you can supply  
  'utf8' as the second argument and put the callback as the third argument  
  and you will get a String instead of a Buffer.  
   
  Documentation on the fs module can be found by pointing your browser here:  
  file:///home/ubuntu/.nvm/versions/node/v6.11.2/lib/node_modules/learnyouno  
  de/node_apidoc/fs.html  
   
 ─────────────────────────────────────────────────────────────────────────────  


## MY FIRST ASYNC I/O! (Exercise 4 of 13)

    ////////////////////////////////////////////////
    /*  function exercise 4  MY FIRST ASYNC I/O!  */
    ////////////////////////////////////////////////

    function asyncIO(){
   
      var fs = require('fs'); // load file system module
      var fFile = process.argv[2]; // read file path from args

      fs.readFile(fFile, function doneReading(err, fileContents) { // readFile is asycronous so a call back function is passed.
    
       if(!err){
     
         var strString = fileContents.toString(); // convert file contents or the buffer object to string
         var arrArray = strString.split('\n'); // divide new lines to array elements
         var count = arrArray.length - 1; // count number of lines, note the last line doesnt end with new line i.e '\n' 
         console.log(count);     
     
       }

      });

    }

    asyncIO();

Your submission results compared to the expected:

                 ACTUAL                                 EXPECTED                
────────────────────────────────────────────────────────────────────────────────

   "16"                                ==    "16"                               
   ""                                  ==    ""                                 

────────────────────────────────────────────────────────────────────────────────

 ✓ 

 Submission results match expected

 ✓ 

 Used asynchronous method: fs.readFile()

 # PASS Your solution to MY FIRST ASYNC I/O! passed!

 Here's the official solution in case you want to compare notes:

─────────────────────────────────────────────────────────────────────────────

    var fs = require('fs')
    var file = process.argv[2]
    
    fs.readFile(file, function (err, contents) {
      if (err) {
        return console.log(err)
      }
      // fs.readFile(file, 'utf8', callback) can also be used
      var lines = contents.toString().split('\n').length - 1
      console.log(lines)
    })

─────────────────────────────────────────────────────────────────────────────         