Goals for initial stage:

Create a simple book of record system with the following features
1.	Manual Trade entry screen for commodity futures trades DONE
2.	Store trade details in a database 
3.	Produce a CSV show each trade entered
4.	Produce a CSV showing aggregate positions (irrespective of purchase price)

Expectations:
* 1.	There should be some form of GUI for entering trades
* 2.	When entering a trade, the following permeates are required at a minimum
* a.	Symbol (eg HH, HP. See http://www.cmegroup.com/trading/products/#pageNumber=1&sortField=subGroup&sortAsc=true&page=1&subGroup=16)
* b.	Contract expiry (eg JUL 16 or V16)
* c.	Lots
* d.	Price
* e.	Buy or Sell
* f.	Trader
* 3.	In addition to the above the following must also be saved into the database
* a.	Trade Date
* b.	Transaction Time
* 4.	The report document should include descriptions of how your system is architected including diagrams.
* 5.	Code documentation is required. At a minimum you should have Javadoc like comments for each class, method or other important unit. See https://students.cs.byu.edu/~cs240ta/fall2012/tutorials/javadoctutorial.html. You may use any specific format available for the language you choose, for example, Sandcastle for c#. Include the generated documentation files in your submission.
* 6.	A UML Class Inheritance Diagram
* 7.	The report should clearly explain why you made the key design choices eg:
* a.	Which programming language
* b.	Which database
* c.	GUI choice
* d.	3rd party library choices
* e.	Etc
* 8.	An explanation of the procedure used to calculate the aggregate position
* 9.	Include a tutorial, including screen shots showing how one would operate your system from trade entry through report production. 
