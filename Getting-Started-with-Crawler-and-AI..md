Below is your guide, formatted in Markdown with improved structure and clarity:

---

# Crawler System

The crawler system was adapted from our original Twitter Proxy site crawler System. Many components are not fully functional, and features from the previous system have not been integrated. Despite these limitations, the crawler can log into Twitter accounts and gather data. We maintain a rate limit of approximately 500-600 tweets per account per day to avoid rate limiting and bot detection.

## Important Notes

- **Scheduler Control**: Much of the control system for the crawler is hardcoded in `scheduler.py`. The configuration parameters have not been fully integrated into `main_config.json`. Currently, the only functional parameter is `NUM_THREADS`, which controls the number of drivers spawned.
- **Undetected Chrome Driver**: We utilize a package called `undetected_chrome_driver`, which includes enhancements to prevent automatic bot detection. However, a modification is necessary for it to function correctly until an update is released. Refer to this StackOverflow post for modification instructions: [StackOverflow Post](https://stackoverflow.com/questions/78009548/selenium-urllib-error-httperror-http-error-404-not-found)

## Running the Crawler

To run the crawler, execute the script in `/scripts/run_crawler.py`. This will launch the browsers. You can adjust the number of crawlers by modifying the `NUM_THREADS` parameter in `main_config.json`. The limit on the number of tweets per account can be configured in `scheduler.py`, located at `/backend/crawler_sys/`.

# AI Tweet Like Estimator

We have developed a custom BERT model for predicting the like counts of tweets. This model, which builds on the standard BERT architecture, incorporates additional features alongside traditional BERT inputs. We have modified the classifier layer and introduced a custom output layer designed for our regression task, allowing the model to simultaneously learn from text data and additional features.

## Data Handling

### Loading and Preprocessing

- Loads tweet and profile data from JSON files.
- Calculates additional features such as the average likes of the last 10 tweets per author and the day of the week.
- Conducts data cleaning, including text preprocessing and sentiment analysis.
- Splits the data into training, validation, and test sets.

### Scaling and Tokenization

- Scales the target variable (like count) and additional features using MinMaxScaler.
- Tokenizes and encodes text data using the BERT tokenizer.
- Creates TensorDatasets for the training, validation, and test sets.

## Model Training

- Defines a custom BERT model (`BertForSequenceClassificationWithFeatures`) that incorporates additional features.
- Trains the model with fixed hyperparameters, utilizing techniques like gradient scaling and learning rate scheduling.
- Regularly saves the trained model and performance metrics.

## Performance and Optimization

- Trained on an RTX 4090, processing each epoch in 10-15 minutes with a batch size of 56.
- Requires adjustments for less powerful systems, potentially lowering batch size or dataset size.
- Utilizes [PyTorch 2.3.0 with CUDA version 12.1](https://pytorch.org/get-started/locally/), with optimizations like autocast for mixed precision enabled.
- Access to the trained model is via the TideTweetMetrics Google Drive. Contact for access details.

## Model Evaluation

`test.py` facilitates separate evaluation of the model, undoing the normalization for validation purposes. We use an untouched test set for accurate validation of the model.

--- 

This Markdown format organizes your guide clearly, making it easier to follow and refer to specific sections quickly.