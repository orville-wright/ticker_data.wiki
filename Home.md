Welcome to the ticker_data wiki!

This app is developed almost exclusively in Python3, but leverages some additional code services that require familiarity with other development languages. Details are as follows...

* **Core** code - Python3
   * I've structured the code in a pure OOP architecture. (I'm a Product Leader & not a Dev/Engineer, so its not Google Eng/Dev production quality Python3 OOP code, but it stays true to the OOP paradigm (i.e. Classes, Instances, Class Methods/Attributes, Inheritance etc).
* **Data Science** code - Pandas and NumPy (API for Python3)
   * The basic Pandas DataFrame API code is pretty simple Python code, but selecting & manipulating data within DataFrames is all Pandas and NumPy native code and will/does-not look like Python3 code to anyone who doesn't know Pandas & NumPy.
* **Database injection** code - MongoDB (API for Python3)
   * Although the Python3 MongoDB API is 100% Python, once the connection to the MongoDB database is live the real code being executed is almost exclusively Mongo JSON Document Query Language. (which is not Python3 at all).
* **Fast HTML data scraping** - BeautifulSoup (bs4) for Python3
   * Although HTML isn't a coding language (as per Python3), working with **bs4** requires significant familiarly with HTML, HTML Doc Structure/tree/tag/objects/attributes etc. - There's just no getting around this (which is why I hate HTML doc scraping...but sometimes you cant avoid it and it's just the only way to get to the raw data that you desire).


Dependencies
