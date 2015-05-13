Welcome to the crunchy-xml-decoder wiki!
This tool will help you download Crunchyroll videos to watch offline / on incompatible devices.

Before you start using this tool you will need to install Python
(Available here: https://www.python.org/downloads/ - I can confirm that version 2.7.5 works)
PyCrypto (Available here: http://www.voidspace.org.uk/python/modules.shtml#pycrypto make sure to install the correct one for your version of Python!) and LXML 3.2.5 (Available here: https://pypi.python.org/pypi/lxml/3.2.5 Again be sure to get the right version.)


How I set it up:
The first thing you'll want to do is login to your CR account using the "_make_cookies.bat" file. 
Next you will want to edit the "settings.ini" file to set the quality and subtitle language.
Next rename export to export.bak and make a folder called export.
Once you have done that you can use "_start.bat" to enter a URL and click enter to start downloading.

If you want to stop the window automatically closing on completion:
Edit _start.bat in notepad and change the line "ECHO ****** Job completed successfully *****
	ECHO.
rem	EXIT
rem	PAUSE"
to
"ECHO ****** Job completed successfully *****
	PAUSE"