## Python packages
Before starting the development you'll need following packages installed to Python 3.4:

```
cx-Freeze==4.3.4
lxml==3.4.2
nose==1.3.4
pymongo==3.0.1
python-dateutil==2.4.0
pytz==2014.10
regex==2014.12.24
six==1.9.0
```

You also have to install [PyQt5](http://www.riverbankcomputing.co.uk/software/pyqt/download5). On Windows using installer is recommended while on OSX I'd recommend using homebrew (for both Python and PyQt5).

## MongoDB
Kaira requires MongoDB for geocoding features. Installable versions of Kaira ship with MongoDB with a database which includes names and coordinates of places in Finland and Russia. You can either install Kaira release and copy paste the mongodb to the same directory as `start.py` or you can download the MongoDB dump file of the database from [Release 1.0](https://github.com/Tumetsu/Kaira/releases/tag/v1.0)



See MongoDB documentation on usage of [mongodump](http://docs.mongodb.org/manual/reference/program/mongodump/) and http://docs.mongodb.org/manual/reference/program/mongorestore/.

## Creating distributable exe
For freezing the application to runnable exe, you should use `cx_freeze` package. Main folder contains `cx_setup.py` file which contains required settings for making the executable. Simply run command
`python cx_setup.py build` and cx_freeze will create a runnable exe for you.

## Creating installer
You can use your favorite installer packaging software or Innosetup script provided in repository. At the moment before running the Innosetup script, you probably should edit the paths in the file for your own purposes or move the script into /build/exe.win32-3.4 directory created by cx_freeze.