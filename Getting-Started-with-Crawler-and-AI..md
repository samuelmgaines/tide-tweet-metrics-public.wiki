The crawler system:

The crawler system was quickly adapted from our original Twitter Proxy site crawler System. Therefore, many parts are not working and many features that were in use with the Twitter Proxy site crawler system are not integrated. However, the Crawler system is able to log into twitter twitter accounts and gather data. We have a hard rate limit of around 500-600ish tweets seen per account per day to overcome rate limiting and bot detection. 

Important notes: 

Much of the control system of the crawler is hard coded into the scheduler.py. We have not integrated all of the control params in the main_config.json. As of now, I think the only parameter that works correctly is “NUM_THREADS” which controls how many drivers are spawned.

Secondly, we use a package called undetected_chrome driver which has many enhancements to prevent automatic bot detection. Unfortunately, you have to make a modification to the package in order for it to work until the package gets updated.  See this stackoverflow post for instructions on how to fix it: 	https://stackoverflow.com/questions/78009548/selenium-urllib-error-httperror-http-error-404-not-found


To run the crawler system see the /scripts/run_crawler.py. Simply run the script and you should see browsers spin up. See main_config.json in the main repo folder to control the number of crawlers by changing the threads. See scheduler.py in the /backend/crawler_sys/ for limiting the amount of tweets per account.

The AI tweet like estimator. 



We use our custom modified BERT model for predicting tweets like counts. Our custom model is based on top of the BERT architecture, but it accepts additional features in addition to the traditional BERT inputs. We then modify the classifier layer to accommodate the added features, and install our own output layer, which is set 1, for our regression task. These modifications enable the model to learn from both the text data and the additional features simultaneously which in our tests showed improvement prediction performance. We train on roughly 70,000 tweets.


Our train.py script located in the backend/ai/ follows the following steps:

Data loading and preprocessing:

Loads tweet and profile data from JSON files.
Calculates additional features such as the average likes of the last 10 tweets for each author, and day of the week.
Performs data cleaning, including text preprocessing and sentiment analysis
Splits the dataset into training, validation, and test sets.

Data scaling and tokenization:

Scales the target variable (like count) using MinMaxScaler as well as additional features.
Tokenizes and encodes the text data using the BERT tokenizer.
Creates TensorDatasets for training, validation, and test sets.

Model definition and training:

Defines a custom BERT model (BertForSequenceClassificationWithFeatures) that incorporates additional features.
Trains the model using fixed hyperparameters.
Utilizes techniques like gradient scaling and learning rate scheduling.
Saves the trained model and performance metrics at regular intervals.


Notes:

We train on an RTX 4090. With around 70,000 tweets and a batch size of 56 we are able to process each epoch in 10-15 minutes. You will likely need to lower the batch size and possibly the number of tweets if your machine is not as performant. I’m not sure if it's even possible to run the training on a CPU. We use https://pytorch.org/get-started/locally/ 2.3.0 with cuda version 12.1. We have many optimizations enabled such as autocast to mixed precision. You may have to tinker with the script to get it working. Our trained model is stored in our official TideTweetMetrics account’s google drive. Email me if you need access.

The test.py allows the evaluation of the model separately from the training process. This effectively undoes the normalization and allows validation. We typically use a test set that is untouched to validate the model.




