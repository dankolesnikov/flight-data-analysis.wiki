# Week 4
## Friday daytime 
We all gathered at 11AM in the IDEAS club and spent the **entire** day fighting with setting up Hadoop to work on our laptops.
Hadoop proved to be a very tricky software to install.

The following sketch is a high-level structure of our final delivery. Probably the only result of 12 hours work. 
![](https://preview.ibb.co/fkweDn/IMG_0815.jpg)

By the end of the day, we surrender and email professor for help.

### Friday Night to Sat Morning 12AM-4AM

Around midnight, I found this book online - [Clojure Data Analysis Cookbook](http://shop.oreilly.com/product/9781782162643.do), signed up for a free trial on Safari O'Reilly and reading begins..
Around 3AM after intensive googling and reading this books epiphany comes and I am able to test local hadoop setup and it works..
An hour later, all necessary changes in the code are made and it is kind of working. I am able to use cascalog and hadoop locally work with CSV file. The problem was in using the part of API of cascalog that was using non-existent java classes - weird. 

## Saturday 
Worked with Avi and Jason on the project from 2PM until 9PM. Progress was made but at the end of the day we faced a cascalog bug.

### Saturday 12AM - Sunday 5AM
I was able to fix the error we faced earlier using clojure map. Also, fixed writing-to-csv function that now properly produces a CSV output.

**Problem** It seems my laptop is not powerful enough to execute hadoop jobs for all airline, but only on the first 5-6. 
Writing report at 5:20AM.

## Sunday

Tasks for the team:

### Jason
* study the code that I merged into master. 
* Try to uncomment the lines in write-csv function and see what happens. Is your laptop able to produce a csv file with for all airlines? Mine crashes - I believe too many hadoop jobs.
* If not, figure out how to fix it. I have a function that simply maps average-by-airline over a list of names. It works, if you use it and look carefully at the output log after crash you can see a proper result for the first 5 airlines.

### Kushal

* Pull the changes from master
* There is a new folder csv_output where there is a csv file for visualization
* **Modify core.clj to create more csv files** - use year as a parameter for existing functions, figure out whats the best way to produce csv files for each year. 
* **Delete** slides from GitHub, lets have only source code in the repo
* Setup a web-server on Firebase or GCloud - it can be Python script or NodeJs, whatever you are more comfortable with.
* Prepare graphs, upload slides.js on that server and provide us with the link. 

### Avi

Collaborate with Jason and Kushal



### Total Hours: 20+ hours