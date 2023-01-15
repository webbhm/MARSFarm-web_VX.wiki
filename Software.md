# Software
## Flask
Flask is the main library/application controlling the website.  This is represented by the app.py file in the root directory.
It consists of a few high level functions (like creating the session), and imports of the various Blueprints.
## Blueprint
Blueprint files define the pages, their URL (relative to the app root /) and the response to GET/POST HTTP events.
For charts this consists of receiving parameters (Experiment, Trial, etc.), calling the database query, formatting the chart and finally rendering the HTML template.  There should be minimum functionality in this file, with most of the code in the function directory.
There are blueprints for:
* admin functions (login)
* data entry (creating experiment, trial, plants; entry of phenotype data)
* experiment level chars: these are have charts with aggregates of data and often have min/max ranges.
* trial level charts: each data point on the chart corresponds to an individual data record of a trial.
* advance functions: a place to test different chart styles and build your own query.
* search: select an experiment or trial using different data paths.
During development, there are blueprints for legacy charts that will be removed as they are replaced.
* gbet: "trial" level charts using data from my test GBE box.
* gbe: "experiment" level (aggregate) charts using data from the 2019 and 2020 GBE experiments.  Spreadsheets were parsed and turned into Mongo database records.
* test: a safe place to try out code. 
## Templates
Flask uses Jinja as an HTML templating language.  Jinja allows pieces of the page to be conditionally inserted into the main page, and for data to be passed in at build time, creating dynamic content.  The templates are *.html files in the template directory under each blueprint.
## Testing
I have yet to work out a good testing architecture for Flask.  The development mode has some options, but I may resort to a set of python files at the root level that will allow me to run individual python files/functions, and run queries.  I am building tests into each function file, but the imports are different when calling the file directly and when it is run under Flask - imports are the complication.