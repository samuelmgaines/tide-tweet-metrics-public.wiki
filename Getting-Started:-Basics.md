# Getting Started with Tide Tweet Metrics

Welcome to the Tide Tweet Metrics documentation! This guide will provide a quick overview of the system's architecture, a walkthrough on setting up your development environment, and a tutorial on adding new metrics. Let's dive in!

**Notice**: In order to push updates through to the back-end will require admin access (our Tide Tweet Metric Account). Please email tefreeman@crimson.ua.edu.

## System Overview

Tide Tweet Metrics is built upon four main systems, working together to provide a comprehensive analysis of Twitter data:

- **Crawler System**: Locates and retrieves data from Twitter. Found in `backend/crawler_sys`.
- **Metric System**: Processes and analyzes the data collected by the crawler. Located in `backend/metric_system`.
- **Angular Frontend**: The graphical interface where users can interact with Tide Tweet Metrics. Available in `web/frontend/`.
- **Local MongoDB**: A Docker-contained MongoDB that stores retrieved and processed data.

### Subsystems

In addition to the main systems, Tide Tweet Metrics includes several important subsystems:

- **Firebase Cloud Functions**: Integral cloud functions for backend processes. Path: `backend/firebase-cli`.
- **AI Tweet Like Prediction**: AI algorithms predicting tweet popularity. Found in `backend/ai`.
- **Django Middleware & Request Handling**: Manages communications between the frontend and backend. Located in `backend/middleware`.
- **Testing Framework**: Ensures code reliability across updates. Found in `/tests`.

The Firebase Cloud is accessible through the [Firebase Console](https://console.firebase.google.com/u/0/) using the Tide Tweet Metrics Google account.

## Setting Up Your Environment

Before diving into your first metrics addition, setting up your environment is crucial. Here are the steps to get you started:

### Software Requirements

- **Docker** (with Docker Compose support): [Download Docker](https://www.docker.com/products/docker-desktop/)
- **Python 3.8 to 3.11.***: [Download Python](https://www.python.org/downloads/release/python-3119/)
- **Node version 18.20.2 LTS**: [Download Node.js](https://nodejs.org/en/download)

### Initial Setup

1. Clone the repository into your desired directory.
2. Download the database dump from [Google Drive](https://drive.google.com/file/d/1kMiBCRaSD-OpLBI6Avcq4O4IokIdv2hV/view?usp=sharing) and add it to the `mongodb_dump` folder in the main directory of the repository. Unzip the file to ensure the directory contains `/mongodb_dump/admin`, `/mongodb_dump/Test_DB`, etc.
3. Navigate to the repository's root in your terminal and run `docker build -f Dockerfile.mongodb -t mongodb_custom_image .`
4. After the image is build you can now run `docker-compose up --build` or `docker-compose up --build -d` for detached mode.
5. Now navigate to the repo/scripts directory and find the `load_db_command.txt` file. Copy and paste the command into your terminal and you should see a bunch of collections installing into the database.
You can verify everything is operational by visiting `http://localhost:27017/`. You should see the message: "It looks like you are trying to access MongoDB over HTTP on the native driver port."


### MongoDB Access
- We are currently using twitter_v2 as the main database.
- For database exploration, it is advised to use **Mongo Compass GUI**: [Download Mongo Compass](https://www.mongodb.com/try/download/compass)
- The default MongoDB credentials are:
  - **Username**: `Admin`
  - **Password**: `your_password_here`

> **Note**: These credentials are not secure and are meant for local development only. Remember to use stronger credentials in a production environment.

## Setting Up Your Python Environment

### Using Our VSCode Repository

1. **Install the Virtual Environment:**
   We highly recommend using our repository with Visual Studio Code (VSCode) as it includes custom `.vscode` settings for an optimized setup. To create the environment:
   - Press `Ctrl + Shift + P` in VSCode to open the command palette.
   - Type and select `Python: Create Environment`.
   - Choose a Python version between `3.9` and `3.11.*`.
   - Select `Install with requirements.txt` to install all necessary packages.

### Manually Creating a Virtual Environment

If you prefer to set up the environment manually:
   - Look up venv initialization instructions specific to your operating system.
   - Once your terminal is activated with venv, install the required packages using:
     ```bash
     python -m pip install -r requirements.txt
     ```

## Configuration and Verification

1. **Configure the Application:**
   - In the main repository directory, find the file `main_config.json`.
   - Set the `host` to `localhost` and `port` to `27017`.
   - Ensure that the `DB.Name` is set to `twitter_v2`.
   - Verify that `DB.user` and `DB.password` match your Docker database credentials.

2. **Run a Test Script:**
   - Navigate to `/scripts/generate_metrics.py`.
   - Locate the function `build_metrics`.
     - Set `debug_mode` to `True`. This changes the script to generate a `test.json` in the `/backend/out` folder for testing purposes.
   - **Important:** Always call `Config.init()` at the beginning of your script to allow the configuration system to read from `main_config.json`.
   - Import necessary configurations using:
     ```python
     from backend.config import Config
     ```

3. **Execute the Script:**
   - You can run the script directly in VSCode by clicking the debug play button on the left sidebar.
   - Alternatively, execute the script from a terminal within the main directory of the repository to ensure all paths are correctly set.

4. **Verify Output:**
   - Navigate to `/backend/out/test.json`.
   - Open the file to confirm it starts with `{"tweet_likes-mean"...`.

Here's an improved version of your instructions guide in markdown format:

## Creating a Metric
Our system tries to simplify much of the complexity associated with metrics. But, data science can be messy! This guide provides a straightforward introduction to creating a basic metric generator. For a deeper dive into the system's capabilities, we encourage you to explore the directories `backend/metric_system/compiler` and `backend/metric_system/helpers/`.

### Understanding Metrics

A metric is essentially a data point that can take various forms: a single number, an array of numbers, a pair of time and number, or a pair of string and number. However, each metric must pertain to *only one owner*. It is also essential for each metric to have a defined name. While metric names do not need to be unique, our system automatically groups metrics by name into one dictionary set.

#### Key Rules:
- **Single Ownership**: Each metric is associated with a single owner.
- **Naming Conventions**: It's crucial to adhere to our naming scheme for clarity and consistency:
  - **Basic Names**: Use keys with underscores and no spaces (e.g., `tweet_likes`, `user_followers`).
  - **Composite Names**: For metrics involving multiple properties, combine them using a dash `-` (e.g., `tweet_likes-mean`, `user_followers-sum`).

Adhering to these naming conventions ensures that our frontend key translator can correctly parse and convert the metric names into readable strings. This consistency in naming aids in the seamless operation of our metrics system, facilitating easier data management and retrieval.

### Getting Started
First, open the file located at `/metric_system/metric.py`. This file contains the classes you can derive from to create your custom metrics. We've made this as straightforward as possible, though be prepared, statistics can get complex!

### The `Metric` Class
- **Purpose**: Think of this as an abstract class that you typically wouldn't derive from directly. However, it's available if you need to hard-code information into the metric system.
- **Usage**: This class is generally not extended unless you're integrating fixed data directly into the metrics.

### The `ComputableMetric` Class
- **Functionality**: Provides access to an abstract method `final_update` that you can override.
- **Special Feature**: It offers connectivity to `TweetAnalyticsHelper` (referred to here as `stat_helper`), which acts as a container of `ProfileWithTweetProperties`. It holds every Twitter profile we crawl, along with numpy arrays over every statistic.
- **Location to Explore**: You can find related classes at `/helpers/profile` within the metric system.

### The `OverTweetMetric` Class
- **Inheritance**: Extends from `ComputableMetric` and adds a method `tweet_update` that is called for every tweet processed.
- **Advantage**: Provides additional power for metrics that require per-tweet computation.

### The `DependentMetric` Class
- **Purpose**: Useful for accessing metrics that are generated elsewhere within the system.
- **Implementation Detail**: When using this class, inherit and call `get_metric(metric_name)`. Be sure to add `add_dependency(metric_name)` in the constructor, otherwise, an exception will be raised to handle dependency management.

### The `MetricGenerator` Class
- **Functionality**: Allows the creation of multiple metrics simultaneously. This is often the preferred class for metric creation.
- **Common Use**: Many of our metrics are generated through `MetricGenerator` classes due to their ability to loop over properties and generate large sets of metrics efficiently.

# Metric Generator Tutorial

This guide will help you create a normalized metric generator for your project, which is particularly useful for metrics that are hard to compare directly due to their scale, such as "likes per follower".

## Step 1: Create Your File

In the `generator` folder, create a new file named `gen_likes_per_follower_normalized.py`. This will be where you define your metric generator class.

## Step 2: Define Your Class

Start by importing the necessary base classes and defining your new class:

```python
from metric_generator import MetricGenerator, DependentMetric

class LikesPerFollowerNormalized(MetricGenerator, DependentMetric):
    def __init__(self):
        self.my_metric_name = "likes_per_follower_normalized"
        MetricGenerator.__init__(self, expected_metric_names=[self.my_metric_name])
        DependentMetric.__init__(self)
        self.add_dependency('likes_per_follower')
```

**Key Points:**
- Initialize the `MetricGenerator` with the expected metric names. This is crucial and forgetting this can cause an exception.
- Add a dependency for the metric this generator depends on, `likes_per_follower`.

## Step 3: Implement the `generate_metrics` Method

This method will process data and return a list of normalized metrics.

```python
def generate_metrics(self, stat_helper: TweetAnalyticsHelper) -> list[Metric]:
    likes_per_follower_metrics = self.get_metric('likes_per_follower')
    normalized_values = self.normalize(likes_per_follower_metrics)
    return self.create_normalized_metric("likes_per_follower_normalized", normalized_values)
```

## Step 4: Define Helper Functions

Add helper functions to normalize the data and create metric objects.

### Normalize Function

```python
def normalize(self, metrics: dict[str, Metric]):
    values = [metric.get_data() for metric in metrics.values()]
    min_val = min(values)
    max_val = max(values)
    normalized_values = {profile: (metric.get_data() - min_val) / (max_val - min_val) for profile, metric in metrics.items()}
    return normalized_values
```

### Create Normalized Metric Function

```python
def create_normalized_metric(self, name, normalized_data):
    metrics = []
    for profile_name, data in normalized_data.items():
        metric = Metric(owner=profile_name, metric_name=self.my_metric_name)
        metric.set_data(data)
        metrics.append(metric)
    return metrics
```

## Step 5: Using the `stat_helper`

Though our initial implementation doesn't require using `stat_helper`, defining it with the type hint `TweetAnalyticsHelper` is beneficial:

```python
def generate_metrics(self, stat_helper: TweetAnalyticsHelper) -> list[Metric]:
    # Implementation goes here
```

This type helps clarify the expected functionality and facilitates debugging by providing more context about available methods.

## Step 6: Integrating Your Metric Generator

Once your class is ready, integrate it into the metric system:

### Update the Build System

Add your new metric generator class to `../metric_system/build.py`:

```python
from gen_likes_per_follower_normalized import LikesPerFollowerNormalized

# Assuming an existing function or method where metrics are registered
register_metric(LikesPerFollowerNormalized())
```

The dependency solver in the system will automatically determine the correct computation order based on dependencies you've defined.

### Test Your Implementation

Run the existing script to generate metrics and verify the output:

1. Execute `repo/scripts/generate_metrics.py` without making changes to ensure everything is set up correctly.
2. Open `backend/out/test.json` and search for your `metric_name` to verify the output.

### Debugging and Output Verification

If the metric isn't correct, adjust your code as needed. Once confirmed, set the debug mode to false and rename the output file:

```bash
# Rename the test output to the final output file name
mv backend/out/test.json backend/out/full_metric_output.json
```

Run the generation script again and, depending on your machine, this might take some time. Use this period to take a break.

### Verify the Final Output

Check the `out` folder to ensure the generated file meets your expectations. Move this file to the main directory, replacing the old one.

## Step 7: Uploading Metrics to Firebase

To upload the metrics to Firebase, use the `json_to_firebase.py` script located in the `scripts` folder:

1. Download and set up 7-Zip if not already installed from [here](https://www.7-zip.org/).
2. Navigate to the Tide Tweet Metrics Google Drive to download the encrypted `ttm_key.7z` file.
3. Decrypt this file to obtain the JSON authentication key needed for Firebase.
4. Place the file someplace outside the repo (so we don't accidentally push), and where it's easy to write a string path too.
4. Set up the `service_account_key` in `json_to_firebase.py` (located in scripts folder) to match the path of your decrypted key and `full_metric_output.json`.

Run the script, and you should see a success message:

```bash
200
{"message":"File uploaded and Firestore updated"}
```

If there are any issues, double-check your paths and configurations. For manual troubleshooting, access the Google Cloud console and navigate to the Firestore database to manually update file versions if necessary.

Here's the continuation of your guide in Markdown format, detailing the process for integrating your new metric into the frontend of your application:

```markdown
## Step 8: Setting Up the Frontend

Now that our metric has been integrated into the backend, let's set up the frontend to display this new data.

### Install Necessary Packages

Navigate to your frontend directory and install necessary packages:

```bash
cd /web/frontend/
npm install
```

### Install Angular CLI

Install Angular globally using npm. This step is necessary for running the Angular project:

```bash
npm install -g @angular/cli
```

If you encounter any issues during installation, refer to the [Angular CLI documentation](https://angular.io/cli) for troubleshooting tips.

### Serve the Frontend

With Angular CLI installed, you can now serve your frontend:

```bash
ng serve --open
```

This command compiles the application and opens it in your default web browser.

### Accessing the Application

Log in using the provided Gmail credentials, or create your own account. If necessary, log in to the Gmail admin account and enable your new user account for access.

### Verify Your New Metric

Attempt to find your new metric in the frontend:

1. Navigate to the card editor and click on the "plus metric card" to add a new card.
2. Try to find your new metric in the list. If it's not appearing, let's try adding it through a different component, like a graph.

#### Troubleshooting

If the metric appears in the graph but not elsewhere, it might be due to the key translation layer:

- Our frontend uses a key translation service to convert metric keys into more readable formats.
- Metric keys are typically structured with underscores separating words (e.g., `tweet_likes`).
- If a metric has additional properties, they are appended with a dash (e.g., `tweet_likes-mean`).

### Update Key Translation Service

To ensure your metric is correctly displayed and understood in the frontend, update the key translation service:

```bash
# Navigate to the key translation service file
cd web/frontend/src/core/services
nano key-translator.service.ts
```

In this TypeScript file, you'll see a mapping from metric keys to English words. Add your new metric key at the end of this mapping:

```typescript
// Example addition to the key translator
keyTranslations['likes_per_follower_normalized'] = 'Likes per Follower (Normalized)';
```

Now, your metric key should be correctly translated and visible in all relevant parts of the frontend.

## Conclusion

You have now successfully added your metric to both the backend and frontend of our system. To understand more about how metrics and the entire system function, consider reviewing our detailed documentation.

This tutorial covers the essential steps needed to fully integrate and verify a new metric in your project.