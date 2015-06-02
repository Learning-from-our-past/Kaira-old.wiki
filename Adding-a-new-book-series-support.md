## Adding support for new book series

### Overview
Here we are going to describe briefly how to begin to develop a need module for a new book series. The software was designed to be modular so mostly you just need to create a new Python module with certain classes and then wire them to the GUI. However, while process should be easy enough, unfortunately it was not designed to be "plug and play" easy so you'll need to edit few existing source files as we go. It might be nice idea to streamline this process in future but at the moment of writing this there is no time for that.

### 1. Creating a new module
Each book series has their relevant code in a Python module located in _books/_ directory. In this folder there is usually folders _/extraction_ for all extractor classes and _material_ for storing the book materials. There is also few important Python scripts:

* `chunktextfile.py`: A script responsible of reading a OCR-file (txt,html...) and generating an XML-format for analysis purposes.
* `extractionkeys.py`: A big dictionary containing keys for each datafield to be used in GUI and csv and json exports.
* `processData.py`: Class which acts as an interface for GUI to use the extractors. Also manages the whole process.
* `resultcsvbuilder.py`: Class which is used by GUI to export data to csv-files
* `resultjsonbuilder.py`: Class which is used by GUI to export data to json-files

As of now it is most likely easiest to just copy the "farmers" (Suomen Pienviljelijät) module and its contents to create a new module in _books/_ folder.

***

### 2. Wiring the new module to GUI
After you have created/copied the new module we should connect it to the GUI tool first.
Open _route_gui.py_ file in main directory.

The Router class lets GUI to connect to different extractors and provides a way to decouple the extractor and GUI code. Now, add a new entry to the `BOOKSERIES` dictionary:
```python
BOOKSERIES = {
        "SOLDIERS" : "Suomen rintamamiehet",
        "KARELIANS" : "Siirtokarjalaisten tie",
        "FARMERS" : "Suomen pienviljelijat",
        "GREATFARMS" : "Suuret maatilat"    #new entry
}
```
Now import `PersonPreprocessor`, `ProcessData`, `ResultCsvBuilder` and `ResultJsonBuilder` from your new module:
```python
from books.greatfarmers.chunktextfile import PersonPreprocessor as GreatFarmersChunk
from books.greatfarmers.processData import ProcessData as GreatFarmersProcessdata
from books.greatfarmers.resultcsvbuilder import ResultCsvBuilder as GreatFarmersCsvBuilder
from books.greatfarmers.resultjsonbuilder import ResultJsonBuilder as GreatFarmersJsonBuilder
```
After that go through `get_chunktext_class`, `get_processdata_class`, `get_csvbuilder_class` and `get_jsonbuilder_class` static methods and add new if-statement to return the classes of your new module:
```python
if extractor == Router.BOOKSERIES["KARELIANS"]:
            return KarelianChunk
        elif extractor == Router.BOOKSERIES["SOLDIERS"]:
            return SoldierChunk
        elif extractor == Router.BOOKSERIES["FARMERS"]:
            return FarmersChunk
        elif extractor == Router.BOOKSERIES["GREATFARMS"]:  #new
            return GreatFarmersChunk
        else:
            raise NoExtractorAvailable()
```

While that took some code, your new bookserie module should be now wired to GUI. If you go to GUI and open the import dialog, it should list a new radiobutton for your module. Also, now if you open xml-file with `<DATA bookseries="Suuret maatilat">` the GUI will automatically use the new module for processing.

***

### 3. Implementing the OCR to XML conversion ("chunking")
Before the software can do actual data extraction from the OCR text, the text has to be transformed into simple xml-format. This process generates a xml-file with `<PERSON>` entries which each should ahve the text for one person. Usually this process is done on either .txt file or .html file. You can read more about the process in [Overview of the Extraction Process wikipage](https://github.com/Tumetsu/finnish-matrikel-extractor/wiki/Overview-on-the-extraction-process)

Since every book series has usually slightly different formatting you usually have to write your own "chunker". Your chunker implementation should go into `chunktextfile.py` file. The implementation is up to you and the book series, but you should provide the functions described in `interface/chunktextinterface.py`. The function should return string of the resulting xml-document. Below is a sample of a proper xml-document:

```xml
<DATA bookseries="Siirtokarjalaisten tie">
<PERSON name="ESIMERKKI, ERKKI" approximated_page="1067-1069" img_path="images/ErkkiEsimerkki.jpg"> maalari, 
synt. xx. x. -xx Impilahdella. Puol. Aili Maria o.s. Mallikappale, rouva, synt. xx. xx.-xx Sortavalassa. 
Avioit. -xx. Lapset: Aila -xx Varpaisjärvi, Pentti -xx, Erkki -xx, Hannu -xx, Ee-va-Liisa -xx, Arja -xx. 
Syntyneet Toholammilla. Asuinp. Karjalassa:    Impilahti. Tarposenniemi-xx, Harlu, kk. xx—xx. 
Muut asuinp.: Varpaisjärvi. Varpaslahti -xx, Toholampi. Oravala xx—xx, Toholampi, Maunu xx—, 
Mujuset asuvat omakotitalossa, jonka isäntä on itse rakentanut. Perheellä on kesämökki Ullavan rannalla. 
Erkki Esimerkki toimi aikaisemmin kirvesmiehenä ja Metsähallituksen palveluksessa työnjohtajana. 
Hän on tykkimies ja palvellut talvisodassa RakP 4:ssä ja jatkosodassa KoKolan Päävartiossa, 
HTK:ssa ja JärjK 1:ssä. Mujuselle on myönnetty Talvi- ja Jatkosodan muistomitalit. 
Esimerkki kuuluu Maalarien liittoon aikaisemmin hän on kuulunut myös Uitto- ja 
sekatyömiesliittoon. Hän harrastaa metsästystä ja kalastusta. 
Rouva Esimerkki on Toholammin naisosaston jäsen. Hän harrastaa käsitöitä ja kalastusta.</PERSON>

<PERSON name="MEIKÄLÄINEN, MATTI" approximated_page="1070-1072">kirjaltaja, synt. x. x. -xx Koivistolla. 
Puol. Laila Anneli o.s. Mallikainen, puhelinvälittäjä, synt. xx.x. -xx Turussa. Avioit. -xx. 
Lapset: Tapio Juhani -xx Turku, Matti Kalervo -xx Turku, Olli Pekka -xx Turku. 
Asuinp. Karjalassa: Koivisto, Maks-lahti, Johannes, Vanha-Metsäkylä, Johannes, Uusi-Metsäkylä, Jääski, 
Kivioja, Enso. Johannes, Riionsaari. Muut asuinp.: Koski, Knaapila, Paimio, Siililä, Raisio, 
Kuusisto, Piispanristi, Poik-luoma, Turku xx—. Meikäläiset ovat asuneet vuodesta -xx alkaen 
omassa osakehuoneistossaan. Herra on v. -xx valmistunut kirjaltajaksi. Harrastuksena hänellä on 
lukeminen ja erikoisesti ruoan valmistus. Iltaisin Meikäläinen opiskelee Turun Työväenopistossa 
venäjän kieltä. Rouvan vapaa-aika kuluu käsitöiden parissa. Hän on virkannut mm. muovista 
kauniita mattoja. Kukkien hoito on myös mieluista puuhaa.</PERSON>

<PERSON name="KEKKONEN, URHO KALEVA" approximated_page="1102-1104">maanviljelijä, synt. x. xx. -xx 
Kuolemanjärvellä. Asuinp. Karjalassa:    Kuolemanjärvi, Huumola-xx, xx—xx. Muut asuinp.: Koijärvi xx-xx,
Kankaanpää xx—xx, Sauvo. Piikkiö xx-xx, Maaria, Paattinen. Urho Kekkonen harjoittaa 
maanviljelystä tilallaan, jonka kokonais pinta-ala on n. xx ha. Rakennus, jossa hän asuu, valmistui v. -xx. 
Hän on ollut mukana talvisodassa sotamiehenä ja palvellut silloin ErP 7:ssä sekä jatkosodassa JR 7:ssä, 
lsK:ssa sekä Turun VartioK:ssa. Sodan aikana hän oli mukana seuraavissa taistelupaikoissa: 
Parikkalassa, Kannaksella sekä Venäjän puolella.</PERSON>
</DATA>
```

This sample was from _Siirtokarjalaisten tie_ series which was scanned and read with [ABBYY Finereader](http://www.abbyy.com/finereader/) and saved into html-page. `books/karelians/chunktextfile.py` then generated the xml from html-file. You can inspect the karelian and farmer modules to have example of the html-chunker and soldiers module to see an example of txt-chunker. 

Remember that the actual chunking code implementation is irrelevant, as long as result is proper xml! After you have finished the chunker, you can test from GUI by selecting Import menu and selecting your module from radiobutton menu.

#### Xml-attributes
#### `bookseries` - required
This attribute should go into `<DATA>` tag. Software recognizes the book series based on this string so **every xml-file requires it!** The string of the attribute should be the same as the one in section 2. in this guide in `BOOKSERIES` dict:
`<DATA bookseries="Suuret maatilat">`

#### `name` - optional
This attribute should go into `<PERSON>` tag. If specified, the content of the attribute will be used in GUI to list the people. Otherwise beginning of the actual text content is used.

#### `approximated_page` and others - optional
Rest of the attributes can be specified freely and have no special meaning by default. Usually some metadata is easier to pick from the document during this stage, such as approximated page-number. It is up to you what to extract during this stage.

***

### 4. Writing extractors and adding them to the `extractionPipeline.py`
While extractor classes are described more in detail [in their own wiki page](https://github.com/Tumetsu/finnish-matrikel-extractor/wiki/Extractors-documentation), here is a short guide how to add and use them.

1. First the tedious part. Open `extractionPipeline.py` in your module and make sure that the imports to your extractors point to your new module and not into earlier one(where you copied the files). Do the same with other files such as csv importers and extractor classes etc.

2. Now you can write a new extractor class by extending `BaseExtractor` class. You should provide implementation at least for `extract()`, and `_constructReturnDict()` functions. Extractors are simply classes which take text as a input and then run specific regular expressions to find interesting data. For this purpose they may do some other string manipulation. 

 After they are done, they return results in a dictionary with **`ValueWrapper`** wrapped values. Keys of the dict are usually retrieved from `extractionkeys.py` [More specific documentation can be found from Extractor documentation](https://github.com/Tumetsu/Kaira/wiki/Extractors-documentation). 

 However, good and simple starting point is to look into `karelians/extraction/extractors/professionextractor.py` The file defines extractor to get the profession of a person with simple regular expression.

3. After you have written your extractor, it has to be added into extraction pipeline so that it gets run during the analysis. Open `extractionPipeline.py` This class which instantiates each required extractor class, calls their `extract()` function and aggregates the results into dict which is then passed into gui or to be exported in a one form or another. 

 Import your new extractor:
 ```python
 from books.karelians.extraction.extractors.professionextractor import ProfessionExtractor
 ```

 Then instantiate the class and run it and save the results in `process()` function:
 ```python
        professionExt = ProfessionExtractor(entry, eLogger, self.xmlDocument)
        professionExt.dependsOnMatchPositionOf(origFamilyExt)
        profession = professionExt.extract(text, entry)
 ```
 In the end of the function, join all resulting dictionaries in a one final one and return it:
 ```python
        d = names.copy()
        d.update(image)
        d.update(origFamily)
        d.update(profession)
        d.update(omakotitalo)
        d.update(birthday)
        d.update(birthdayLocation)
        d.update(karelianLocations)
        d.update(finnishLocations)
        d.update(spouse)
        d.update(children)
        return d
 ```

Now if everything went correctly and your extractor works like it should you should be able to run the code and your brand new extractor's results should be visible in GUI under the label you defined in `extractionkeys.py` and set as a key in dictionary.

### 5. Exporting results into csv
Even though we now have results in GUI and xml, it would be nice to be able to export the data. Kaira supports json and csv export at the moment. Json-export should work automatically regardless of the data since it just transforms your result dictionary into json-format. However, csv-export is a bit more complex, since the layout of the fields is arbitrary and decided more on basis of human readability rather than just structure of the data. This and few other reasons is why the current `RsultCsvBuilder` classes are well, rather messy. I'd suggest you to implement your own if you don't want to figure out the code yourself. That being said, it is important to describe the interface.

#### `openCsv(self, filepath)`
This is a function which is called by GUI code through `route_gui.py`. It is called before starting the export and should initialize all required variables etc.

#### `writeRow(self, dataDict`
This function is called by GUI code while supplying a dictionary containing the data of a one person which should be written into a row.

#### `closeCsv(self)`
This function simply closes the process. Often the actual writing into a file is done here to count the required max length for the file if there is n-columns for some attributes (for example max count of children and there fore the columns of children per row might vary from person to person)


### Conclusion
While that seemed a lot it shouldn't be too difficult. I encourage you to check examples from other extractor modules as you go, especially `farmers` and `karelians` packages. You should likely check few of the other valuable classes which can be found from `interface` and `shared` folders.
