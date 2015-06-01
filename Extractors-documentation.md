# Overview
Kaira is basically just a framework to run regular expressions on matrikel books. The magic - the finding and extracting - is wrapped into several classes called extractors. When user runs analysis, Kaira just feeds the text from xml-document to series of extractors which then try to find out the specific values from it. This happens in each module's `extractionPipeline.py` In this page we are going to go through the basic features of extractors, how they are written and what they should return.

## class `BaseExtractor` and common interface
Every standard extractor inherits the basic interface and implementation from `BaseExtractor` class. For the usage of the extractor, following public functions are required:

* Function: `extract(self, text)`:
 * Return: dict
 * Description: This function is called from `extractionPipeline.py` to run the actual extraction. Should return the resulting dict with ValueWrapped values.

* Function: `_constructReturnDict(self)`:
 * Return: dict
 * Description: This function is used internally to generate a ValueWrapped value dict of the results after extraction.

* Function: `dependsOnMatchPositionOf(self, extractor)`:
 * Description: Occasionally in pipeline one needs to start the search of key words right from where previous extractor finished. By calling this function and providing pointer to previous extractor, the extractor starts the search from where previous one finished. Internally it just sets `self.matchStartPosition` to the index of the last letter matched by previous extractor. Call before `extract()`.

* Function: `setDependencyMatchPositionToZero(self)`:
 * Description: Same as `dependsOnMatchPositionOf()` but simply sets `self.matchStartPosition` explicitly to zero. Call before `extract()`.

* Constant: `self.REQUIRES_MATCH_POSITION`
 * Description: Set this constant to `True` if you want to make sure that programmer **has to provide match position dependency** Raises an error if position is not provided before extract.

* Variable: `self.matchStartPosition`:
 * Description: integer variable of position in string where to begin match. Only used on certain classes. Set by `dependsOnMatchPositionOf()` and `setDependencyMatchPositionToZero()` functions.

* Variable: `self.matchFinalPosition`:
 * Description: integer variable of position in string where this extractor finished its match. Really important to set in the end of the extraction if you want that `dependsOnMatchPositionOf()` functions are going to work! Can be set like `self.matchFinalPosition = foundChildren.end()` where `foundChildren` is a regex match object.
             
Please note that only `extract()` absolutely requires custom implementation for program to work. That being said, its advisable that you consider the dependencyPositions and proper logging of them.

## Writing a custom extractor
Since the interface outside from extractor which you have to implement yourself is relatively simple consisting just from `__init__()` and `extract()` the actual inner workings of the extractor are rather free form. Below are rules you should or have to follow:

* After running a regex on the text, save the final position into `self.finalMatchPosition` : 
 ```
 ownerName= regexUtils.safeSearch(self.OWNER_NAME_PATTERN, text, self.OWNER_OPTIONS)
 self.matchFinalPosition = ownerName.end()
 ```
* On return of the `extract()` you should return a dictionary with extracted data wrapped into `ValueWrapper` instances:

```python
return {KEYS["owner"] : ValueWrapper({ 
                KEYS["ownerBirthData"] : ValueWrapper(self.birthday)
        })}
```
`KEYS` refers to `extractionkeys.py` which just contains key names which are actually used everywhere in program such as in GUI fields. They are separated to different file to enable easy changing of the names without modifying each class separately.

Note that you should ValueWrap each value in dict, even when there is "multilevel" structures such as dicts:
```python
ValueWrapper({"locationName": ValueWrapper(""), "latitude": ValueWrapper(""), "longitude": ValueWrapper("")})
```

