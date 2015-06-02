Here is a high level description of how the software is intended to be used and how it works. 

### 1. OCR
First we need a digitalized text from matrikel series of  your choice. There is a lot of different OCR software out there ranging from open-source [Tesseract](https://code.google.com/p/tesseract-ocr/) to commercial ones such as [ABBYY Finereader](http://www.abbyy.com/finereader/) and Adobe's products. Depending on your language the best tool for OCR will vary. In our case with Finnish matrikels ABBYY produced best quality and supported html-export which was really handy.

### 2. Transforming the OCR-text to XML
Once you have the books you want to analyze in a digital format, they should be transformed to XML-format which is used by Kaira to do the actual analysis. In Kaira, there is **Import** menu to transform txt or html files to xml-format. 

XML-format is relatively simple fileformat consisting of `PERSON` tags with each having full text of one person. These text chunks are then read my Kaira with regexes to pick the data when possible. The file also stores the user made manual edits to datasets.

### 3. Analysis and manual editing
Once you have XML-representation of your data, it can be opened in Kaira which then reads each entry in the file and runs a set of regular expressions on each entry and records its findings. After analysis is done, results are shown in GUI for user to inspect, edit etc. User can modify values and edit the raw-text and save changes to XML-file.

### 4. Exporting to CSV and JSON
Once user is satisfied in the data, they can export it to CSV or JSON data. These are data formats which should prove useful during the actual use of data in research. CSV should be useful for Excel computing while JSON is likely preferable format to work with data in R, Python or other programming languages.

