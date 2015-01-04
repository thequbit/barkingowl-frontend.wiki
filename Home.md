Welcome to the BarkingOwl FrontEnd Wiki!

Looking for the old server version docs?  Check them out [here](https://github.com/thequbit/barkingowl-frontend/wiki/Old-Server-How-To).

Looking for more info on the architecture of the BarkingOwl-FrontEnd?  Check that out [here](https://github.com/thequbit/barkingowl-frontend/wiki/Architecture).

Here is a brief overview of what BarkingOwl is, what the BarkingOwl FrontEnd is, and how you can use both of those tools to find documents of different types on websites.

First, BarkingOwl is a powerful web scraper that discovers different document types on any website you point it at.  Document types include PDF documents, HTML document, Images, Excel documents, Word documents, etc.  The BarkingOwl scraper uses a library called Magic that identifies the file types.  As long as the magic library has the file type in it, BarkingOwl can find it.

The BarkingOwl front-end allows for a far more user-friendly method to load target URL's (websites) into barkingowl, and then setup scraping jobs (periodic scraping events).  It also allows for quickly viewing what documents have been found by the scrapers.

###Prerequisites 

Let's get started by creating a virtualenv for the code base.  If you don't have virtualenv installed, here is the link on how to do so: http://docs.python-guide.org/en/latest/dev/virtualenvs/ (I recommend installing virtualenv and virtualenvwrapper as well).

    > mkvirtualenv barkingowl-frontend

We will need to install a few prerequisites before getting started:

    > pip install pyramid
    > pip install requests
    > pip install barkingowl

###Code Download

Now that we have our environment setup, we can clone the repo:

    > clone http://github.com/thequbit/barkingowl-frontend

###Configuration

Next, we'll configure our environment:

    > cd barkingowl-frontend
    > cd barkingowl-frontend-server
    > python setup.py develop
    > python initialize_barkingowl-frontend-server_db development.ini
         -- lots of text will scroll here --

### Server

    > pserve development.ini

      Starting server in PID 21689.
      serving on http://0.0.0.0:6548

To stop the server, simply hit ctrl+c.  If you would like to run the server as a daemon, then use this command:

    > pserve development.ini --daemon

to stop the daemon, use this command:

    > pserver development.ini --stop-daemon

Note that this will use a local sqlite database.  Setting up this server to work with another SQL server is outside the scope of this documentation.

###Scraper

Next, we'll launch the scraper:

    > cd barkingowl-frontend
    > cd scraper
    > python barkingowl-frontend-scraper.py start

You will notice that some text may be printed to the screen that says ...

    Registration failure, waiting 1 second to try again ...

... repeated many times.  The scraper will try and register with the server every second until it has a successful registration.  Once registered, you should see the text below:

    Checking for job ...
    Job response received.
    None
    Waiting 5 seconds ...

Once you see the above text, the scraper and server have successfully been launched.

If you would like to stop the scraper, then you can type:

    > python barkingowl-frontend-scraper.py start

###Tests

We'll now run a few tests to make sure that everything is running correctly.

    > cd barkingowl-frontend
    > chmod +x run_tests.sh
    > ./run_tests.sh

You will see lots of text scroll across the screen, and the final line should be:

    All tests passed!

or, if the tests did not pass:

    Not all tests passed, please check your configuration and try again.

In the event that the tests do not pass, go back through the list of items above to make sure you did not skip any steps.

###Cleanup

Finnaly, we'll blow away the development database that has the test data in it, and recreate it:

    > cd barkingowl-frontend
    > chmod +x cleanup.sh
    > ./cleanup.sh

###Using the Web Interface

You can not get to the server by going to [http://localhost:6548/](http://localhost:6548/).  Note that if you are running the code on a server, and not the machine you will be viewing the website on, then you will want to replace 'localhost' with the IP address of the machine that is running the code.

Once you go to the URL, you will see there are a number of things to configure.  First, we will create a TargetURL.  A target URL is a website we would like to scrape.  Note that we do not specify frequency information, nor document types here.  TargetURLs are just the website we are interested in, and we will setup a Scraping Job to actually perform the scraping.

![Target URLs](https://raw.githubusercontent.com/thequbit/barkingowl-frontend/master/media/howto-target-urls.png)

Next, we'll setup a Scraping Job with a frequency and a document type we are looking for.  Once this is added, the scrapers will immediately start looking for documents.  If you are looking at the scraper window, you will be able to see the scraper hard at work looking for documents!

![Scraper Jobs](https://raw.githubusercontent.com/thequbit/barkingowl-frontend/master/media/howto-scraper-jobs.png)

Finally, after the scraper has started looking, you will be able to go to the Documents page, and see the documents that the scraper has found.

![Documents Page](https://raw.githubusercontent.com/thequbit/barkingowl-frontend/master/media/howto-documents.png)