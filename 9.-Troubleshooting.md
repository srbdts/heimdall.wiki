# Heimdall doesn't load

## Repeatedly?
If Heimdall doesn't load, try it a few more times. It usually takes a while to load the graphical interface, so give him some time. If the problems persist, there's genuinely something wrong.

## He couldn't find the language models
Heimdall can only detect languages of which there are language models available. These language models are stored in a folder called "resources", which Heimdall reads them from. If you're using the graphical interface, make sure the executable is stored in the same directory as the "resources" folder. If the app (or the folder) is stored elsewhere, the Heimdall can't find the language models and the app won't load.
If you're working from the command line, set the path to the "resources" folder in "config.py". If you're using a relative path, make sure it starts from the location of the config file.
