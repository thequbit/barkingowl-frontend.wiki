Welcome to the barkingowl-frontend wiki!

Getting started is easy!

    $ virtualenv barkingowl-frontend-venv
    $ source barkingowl-frontend-venv/bin/activate
    $ git clone https://github.com/thequbit/barkingowl-frontend
    $ pip install barkingowl
    $ cd barkingowl-frontend
    $ python server.py

This will launch a flask-based web server on port 8067.  You can access the site by going to this url:

    http://127.0.0.1:8067/

You will see a single, simple page.  On this page there are two main functions: 1) upload a csv file to the site so it can be configured into the barkingowl dispatcher, and 2) shutdown the entire barkingowl system.

First, click the "Browse" button and select the csv file you would like to upload.

**notes:**

The CSV file must not have any leading spaces before the headers.  They should look like this:

    target_url,title,description,max_link_level,doc_type,meta_data_0,meta_data_1, ...

There are only three required fields within the CSV file: target_url, max_link_level, and doc_type.  

    target_url:
        This should be the URL that you want the barkingowl scraper to find documents on.

    max_link_level:
        This is the maximum link level that the scraper will follow.  The larger this number, the
        longer the scraper will take and the more bandwidth it will use.

    doc_type:
        This is the mime type of the file.  for pdf documents it is 'application/pdf'.

Any additional fields will be dispatched to the scraper with the target_url and will be included within 
the document_found broadcast from the scraper each time a document is found.

Here is an example of a valid CSV file:

    target_url,title,description,max_link_level,doc_type
    "http://timduffy.me/","TimDuffy.me","Tim Duffy's personal website",3,"application/pdf"
    "http://mysecondwebsite.com/","A Website","A site that probably has documents on it",2,"application/pdf"

The second feature of the simple site is the "Shutdown System" button.  This sends a command out onto the
AMQP bus that informs all of the parts of the barkingowl ecosystem (scraper, dispatcher, archiver).  This
sends the command 'global_shutdown' with destination_id of 'broadcast' out onto the exchange 'barkingowl'.