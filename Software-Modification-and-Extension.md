# How to Make Changes
If you plan on running and testing things inside Docker, then follow the steps listed in this section of our wiki: https://github.com/samuelmgaines/tide-tweet-metrics-public/wiki/Software-Installation. This will spin everything up in a Docker. When you make changes to the code, you can rebuild the Docker image and create new containers.

If, instead, you would like to develop and test new code without spinning up Docker, follow the steps below:

1. Clone the repository to some location on your machine.
2. Alter `main_config.json` to point to the server where your Mongo Database is located. For instance, ours is currently located here, and so `main_config.json` is changed accordingly.
<img width="397" alt="Screenshot 2024-04-24 at 6 17 52 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/494d04f9-219d-488b-9365-7f7c6abc76e8">

<img width="1112" alt="Screenshot 2024-04-24 at 6 17 21 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/3dc9163c-8c43-453a-b2ca-d7783eb9a4f4">

  - If you do not have information in your Mongo Database, we have created a Mongo dump of about 100,000 that you can import to your database. It is located in the Google Drive of tidetweetmetrics@gmail.com:
<img width="1006" alt="Screenshot 2024-04-24 at 6 18 29 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/25ef0673-141d-4b15-9466-fd2f0240b967">

3. Make sure that you have a modern version of Python and Pip installed on your machine.
https://realpython.com/python-virtual-environments-a-primer/
https://pip.pypa.io/en/stable/installation/
Install `requirements.txt`. We recommend that you do this within a virtual environment. For example:
  - `python -m venv venv`
  - `venv\Scripts\activate` (Windows) OR `source venv/bin/activate` (Mac).
  - `pip install -r requirements.txt`. Dependencies are listed in this file.

4. Make changes to the code as desired.

5. Spin up the project by navigating to the web/frontend directory and running ng serve:
  - NOTE: To run this command, you will need to have Angular CLI installed, which itself requires Node.js, a JavaScript runtime, and npm (Node Package Manager) to manage packages.
    - `npm install`.
    - `npm install -g @angular/cli`.
  - `cd web/frontend`.
  - `ng serve`.
<img width="440" alt="Screenshot 2024-04-24 at 9 02 33 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/621b0151-1bb7-4055-a427-e6001da25851">

  - Control (or Command) click the localhost so that it opens in your browser.
<img width="1506" alt="Screenshot 2024-04-24 at 9 05 55 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/968114ae-9a57-48e5-a45b-3a2eab0cbc54">


# Project Backlog
The backlog for the project can be found here: https://docs.google.com/spreadsheets/d/1Cs9Si88uFdZ6gbu5W4lcph0LEbrZ19l4/edit#gid=2030720303

# Issues and Understanding the System
An overview of the different parts of our code can be found in the following video: https://www.youtube.com/watch?v=aD5V8q7EFWI. We *highly* recommend watching the Detailed Code Review, which starts at the 18:09 mark.

Here are some highlights:
- A issue we encountered was the shutdown of the mirror sites that we originally crawled. A need crawler was created to address this issue.
- `backend/crawler_sys` is where the crawler code can be found.
  - `schedule.py` is where the CrawlerScheduler is located. It is essentially the starting point. This is what manages the threads that get spun up to crawl Twitter.
  - `driver.py` contains the custom Chrome driver.
- `backend/encoders` is where the various encoders for data are located.
- `backend/firebase_cli` contains our cloud functions. This how our Firebase and Django communicate.
- `backend/metric_system` contains our metric system, which generates useful metrics from the raw data. This is where you likely want to start when seeking to understand the system.
  - The different metric types inherit from the Metric classes in metric.py.
  - Metric generators are found the generators subdirectory.
- The `web/frontend` directory contains our frontend code.
  - This includes directives, guards, interfaces, modules, displayables, graphing, metric manipulation, and more.

# How to Run Automated Testing
User Acceptance Testing information/documentation can be found in the `test.md` file.
<img width="1534" alt="Screenshot 2024-04-25 at 2 11 49 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/5812ef8b-48d3-4bf7-b8c2-f90969cdc865">

Automated test cases can be found in the `tests` directory, which can be found in the root directory of the project. Within this, the nested subdirectories match the structure of the repository as a whole. For instance, the test over `backend/crawler_sys/database.py` can be found at `test/backend/crawler_sys/test_database.py`.

In depth info about these tests can be found in `test.md`.

To execute a test, simply execute the script.
- NOTE: `test_database.py` and `test_metric_system.py` both reach out to the database. Proper configuration of `main_config.json` is essential before running these.
- NOTE: The tests in the `tests/backend/metric_system/generators` subdirectory (and also the `tests/backend/metric_system/metrics/test_metric_word_frequency.py` file) are tested against the output contained in the `ex_testing_metric_out.json` file (in the root). This file is outputted by running the `tests/backend/metric_system/test_metric_system.py` file. It is essential that this json file is generated before testing the metric system.
- NOTE: There is no point in running `tests/backend/metric_system/test_metric_system_helper.py`. This is a helper class that is used by 'test_metric_system.py`. However, if you want to view the two Profiles and six Tweets that are mocked to produce `ex_testing_metric_out.json`, that information can be found in this helper file.

# How to View (and Generate) Documentation Over The Code

## Frontend Documentation
- This documentation is over the Typescript files is written in the form of Typedoc comments and generated via npx. If you have Node.js and npm installed, this should be taken care of.
- From root directory of the project, `cd web/frontend`.
- If you have made changes to the Typedoc comments, run `npx typedoc`. This will generate documentation in the `docs` subdirectory.
- Run `open docs/index.html` to view the documentation in a web browser. Navigate via the sidebar on the left; the important parts are located in "components", "core", and "views".
<img width="1536" alt="Screenshot 2024-04-25 at 12 18 40 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/fe56e170-dc0b-48d8-8a0a-721a42c61d86">

## Backend Documentation
- This documentation is over the python files written in the form of ReadTheDocs comments and generated via Sphinx. If you don't have Sphinx installed, `pip install sphinx`. You do not have to go through the Sphinx quickstart process; this has already been done for you. Also, make sure to `pip install sphinx_rtd_theme`.
- From the root directory of the project, `cd docs`.
- If you have added new files, run `sphinx-apidoc --ext-autodoc -o . ..`.
- If you have made changes to the ReadTheDocs comments, run `make clean` and `make html`. This generates the documentation HTML. You should get a "build succeeded" message, with a few warnings.
- Run `open _build/html/index.html` to view the documentation in a web browser. Click the "backend package" link to view the page below, which contains the subdirectories and modules. View classes and functions as desired.
<img width="1535" alt="Screenshot 2024-04-25 at 12 29 40 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/aee67712-779c-4ea1-b2a2-df0e95565407">
<img width="1536" alt="Screenshot 2024-04-25 at 12 31 11 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/7df79a37-67bf-483e-a5eb-3b8396f81083">