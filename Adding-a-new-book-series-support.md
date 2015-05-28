## Adding support for new book series

### Overview
Here we are going to describe briefly how to begin to develop a need module for a new book series. The software was designed to be modular so mostly you just need to create a new Python module with certain classes and then wire them to the GUI. However, while process should be easy enough, unfortunately it was not designed to be "plug and play" easy so you'll need to edit few existing source files as we go. It might be nice idea to streamline this process in future but at the moment of writing this there is no time for that.

### 1. Creating a new module
Each book series has their relevant code in a Python module located in _books/_ directory. In this folder there is usually folders _/extraction_ for all extractor classes and _material_ for storing the book materials. There is also few important Python scripts:

* chunktextfile.py: A script responsible of reading a OCR-file (txt,html...) and generating an XML-format for analysis purposes.
* extractionkeys.py: A big dictionary containing keys for each datafield to be used in GUI and csv and json exports.
* processData.py: Class which acts as an interface for GUI to use the extractors. Also manages the whole process.
* resultcsvbuilder.py: Class which is used by GUI to export data to csv-files
* resultjsonbuilder.py: Class which is used by GUI to export data to json-files

As of now it is most likely easiest to just copy the "farmers" (Suomen Pienviljelijät) module and its contents to create a new module in _books/_ folder.