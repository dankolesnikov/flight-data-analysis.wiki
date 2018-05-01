Total time ~ 12 hours

**Installation phase**
Spent a considerable amount of time configuring the test suite leinengin in order to test our clojure project.

**Cascalog Training**
Completed the training on the Cascalog site. Took detailed notes and shared new knowledge with group.
[http://cascalog.org/articles/guides.html](http://cascalog.org/articles/guides.html)

**Project Architecture**
Worked with Danil (whiteboard session) in order to architect how our program would be using clojure to gather data from our CSV data files. After much effort we came to the realization that our existing program was parsing the CSV using Clojure functions and not Cascalog querying. After this realization I spent much more time understanding the predicate and mapreduce functions of Cascalog.

**the Future**
New goal is to port the data from our CSV into Hadoop where we can then run our Cascalog queries. We have begun to write the functions that will be used as aggregators.