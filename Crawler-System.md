# Twitter Proxy Website Crawler System

## Summary

The Twitter Proxy Website Crawler System is a framework designed for navigating Twitter proxy sites to collect tweet and user profile information. The collected data is stored in a MongoDB database across several collections. 


## System Architecture

### Overview

The crawler system initiates with the `main.py` file, which loads and initializes the `Config.py` module (reading from a `config.json` file) containing getters for the configuration settings. It then establishes a connection to the MongoDB database via `pymongo` using the configuration getters for the database through `db.init_database()`. The accounts, a list of strings, are loaded from `db.get_crawl_list()`, which retrieves this list from the MongoDB backend. A `CrawlerScheduler` instance is created with the accounts and the number of crawler threads specified in the configuration. This scheduler, located in `scheduler.py`, orchestrates the crawling process when its `.start()` method is called in `main.py`. The `CrawlerScheduler` initializes several components including a mirror manager, a summary object, and an account queue. Accounts are wrapped in `PageLink` objects (defining the URL to crawl and a simple error count) and enqueued for processing. Crawler threads are then spawned, executing the `run_crawler` method, and their execution is managed until completion. The system then returns a summary of updates for each profile.

### Modules 
The architecture of the system is modular, comprising several components each tasked with a specific function within the crawler system. These components include:

- **Crawler:** Abstract class that orchestrates the web crawling process.
- **TwiiitCrawler:** (Inherits from Crawler) Parses HTML content from Twitter proxy websites to extract data.
- **Database Module:** Manages interactions with the MongoDB database, including data insertion and updates.
- **CrawlerScheduler and PageLink:** Schedules and manages crawler threads to support parallel data collection.
- **Twitter Mirrors Manager:** Manages a list of Twitter proxy sites, ensuring the crawler has access to working proxy sites.
- **Twitter API Encoder:** Prepares and encodes data (to Twitter V2 spec) for storage and validates the data.
- **Backup System:** Backups up the tweets page raw html 
- **Config.py and Main.py:** Central to system initialization, loading configurations and managing the starting point of the crawler system.
- **Data Parsing and Storage:** Utilizes `TwiiitCrawler` for data extraction, with support from `profile_encoder` and `tweet_encoder` for data formatting and validation.
- **Error Management and Backup:** Handles crawling errors and maintains backups of raw data for resilience.

## Operational Workflow

### Initialization and Data Collection

1. **Crawler Initialization:** Initiated by the `CrawlerScheduler`, which employs the `start` method to initiate crawler threads.
2. **Data Crawling:** Each thread executes the `run_crawler` method, performing tasks such as:
   - Retrieving an account from the queue.
   - Selecting a proxy site from the available Twitter proxy mirrors (via Twitter Mirrors Manager System).
   - Utilizing the `crawler.crawl(url)` abstract method to scrape data and return it as Obj.
3. **Data Extraction and Parsing:** The `TwiiitCrawler` is invoked to parse the HTML content, extracting tweets and profile information.

4. **Error Detection and Handling:** Errors identified in the `CrawlerResult` trigger proxy site deactivation and account requeuing. 

5. **Data Storage:** Successful data extraction results in the storage of tweets and profiles in MongoDB, employing `db.upsert_tweets` and `db.upsert_twitter_profile`. Updates to existing records are managed through `tweet_updates` and `profile_updates` collections, optimizing storage efficiency through time-series collections.

## Detailed Component Overview

### CrawlerScheduler

Manages and schedules crawler threads, ensuring balanced distribution of crawling tasks and efficient use of resources.

### TwiiitCrawler

Responsible for the direct interaction with Twitter proxy websites, parsing HTML content to extract relevant data. Uses the Selenium framework.

### Database Module

Interfaces with the MongoDB backend to insert new records or update existing ones.

### Backup Module

Stores the raw html into a backup directory. Each profile will contain a folder for its updates. After x amount of files they will be compressed into a zip file.

### Twitter Mirrors Manager

Maintains a dynamic list of Twitter proxy sites, monitoring their availability and speed for data crawling purposes. 

### Encoders

Encode and format the extracted data, preparing it for consistent storage and allows the data to be exported as dict that matches Twitter API v2. Encoded data includes tweets, profiles, and metadata.
