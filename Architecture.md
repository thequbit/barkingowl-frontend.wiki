##Architecture

I am still working on the architecture wiki page, but the flow of things is pretty simple:

1. Launch Server

2. Launch Scraper

3. Scraper registers with Server

4. Scraper pings server every 5 seconds to see if there is a new Scraper Job to run

4. User creates a Target URL from web

5. User creates a Scraper Job against a Target URL

6. Scraper sees new job, and starts scraping.

    6a.  As new documents are seen, it reports them back to the server

7. User goes to documents page and sees documents that were found

8. Scraper updates the Scraper Run with info on the scraping job that was executed.

Check back for more details soon!