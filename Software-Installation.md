Getting Started:

Quick overview of different systems

Tide Tweet Metrics is build on Four main independent systems: 
Crawler system: located in backend/crawler_sys
Metric system: located in backend/metric_system
Angular frontend: located in web/frontend/
A local MongoDB: which is contained in the docker.

Tide Tweet Metrics also has several sub systems:
Firebase Cloud functions located in backend/firebase-cli
Ai Tweet like prediction located in backend/ai
Django middleware & request located in backend/middleware
A testing framework located in /tests

The Firebase Cloud is hosted in the Firebase console which can be accessed via: https://console.firebase.google.com/u/0/ with our Tide Tweet Metrics google account.


A Tutorial: 

To help developers get on their feet and comfortable in our environment we present to you a tutorial on how to set up the software while showing you how to add your very own metric!

Getting your environment ready:

Unfortunately much of the software has trouble being run in docker. Docker doesn’t support driving external undetected chrome drivers, however it is a great tool to get a database loaded up and and ready to go. 

The first step is software requirements. Ensure that you have 
Docker installed with Docker Compose support https://www.docker.com/products/docker-desktop/ 
Python 3.8 to 3.11.* https://www.python.org/downloads/release/python-3119/ 
Node version 18.20.2 LTS  https://nodejs.org/en/download 

Next checkout the repo in your directory of choice. After checking out the the repo install the database dump from https://drive.google.com/file/d/1kMiBCRaSD-OpLBI6Avcq4O4IokIdv2hV/view?usp=sharing and 
Add it to the mongodb_dump folder in the main directory of the repo. Unzip the file so that the directory contains /mongodb_dump/admin, mongodb_dump/Test_DB, …
Now simply cd to the repo and run “docker-compose up --build”. You can verify that everything is working by accessing the url: http://localhost:27017/. It should inform you that everything is working. If you wish to explore the database we recommend you install Mongo Compass GUI: https://www.mongodb.com/try/download/compass. The default username for the mongodb is “Admin” and password is “your_password_here”. Not really secure, but when you are securing public knowledge, in a locally hosted database who really cares! When you want to launch it into a production environment definitely change it though. As of now we are used the twitter_v2 database. 

Our next step is to get the virtual environment installed for python. I highly recommend you use our repository with vscode as we have custom “.vscode settings” so you can run any file from the debug button to the left. If you’re using vscode  ctrl+shift+p and go to Python create environment choose a python version from 3.9 to 3.11.*  and click install with requirements.txt. 

If you’re creating a virtual environment manually we recommend you look up venv initialization instructions for your environment. Once your terminal is hooked into venv you can run “python -m pip install -r requirements.txt” which should install all required packages.

We are almost there. Lets verify that we have things up and running. In the main repo directory look for a file named main_config.json. This is the file that handles most of our configurations across backend systems.
Set the host to localhost, port to 27017
Verify that the “DB.Name” is set to “twitter_v2”
And that the “DB.user” and “DB.password” align with the docker db credentials 

Now lets run some code! Open the file  /scripts/generate_metrics.py. You’ll see a function called build_metrics. This is our full build metric function. We just want to test that our environment is working so we set the debug_mode to true. This will generate a test.json file in the /backend/out folder. One super important point. Before any script you generally MUST call Config.init() so that the config system can read the main_config.json and you MUST important from backend.config. 

The debug mode limits the amount of tweets to go over so you may see some warnings, but the full metric system generation can take a while to run and we just wanna test it. You can either run the script by opening the file and clicking the debug play button on the left in vscode or you can run the script from a terminal that is currently running the the main directory of the repo. When running any system in our setup you must run from the main repo folder. We have this automatically setup in VScode. Let’s run it!

Now navigate to the /backend/out/test.json. Open it and you should see it start with {"tweet_likes-mean"... 

Now that we have the metrics system started let make our own metric! The metric system has much of the complexity abstracted away with several systems. We won’t overwhelm you today, but we encourage you to take a look at the “backend/metric_system/compiler” and “backend/metric_system/helpers/” when you’re ready! For now, lets open up the “/metric_system/metric.py” This file holds all the types that you can derive from to create metrics. An enormous amount of effort was put in to make this as simple as possible, but stats are hard so I’ll try to hold your hand as best I can.

The first class is the Metric class. Think of this as an abstract class that you normally don’t derive from. However, if you ever wanted to hard-code information into the metric system this is where you could do it. When making metrics its important to remember that we define a metric to have one owner (profile). Therefore if you want to generate a single metric over multiple owners its usually wise to use the generator class. However if you want to generate metrics like word frequency, or globally creating a single metric is ideal because it has one owner. 

The next class is the ComputableMetric class. This class gives you access to an abstract method final_update that you can override. What makes this amazing is that it gives you access to TweetAnalyticsHelper or as I call it the stat_helper.  Think of the stat_helper as a container of ProfileWithTweetProperties that holds every twitter profile that we crawl along with np arrays over every stat. You can check out these classes at /helpers/profile in the metric system. 

Sometimes you need a little more power to create metrics and that’s where the OverTweetMetric class comes from. It inherients the Computablemetric which provides the final_update call, but also gives you access to a function tweet_update which is fired over every single tweet!

Next we have DependentMetric class. If you need to access a metric that’s generated else where that’s what this is for. Simply inherent from this class in addition to you’re other inheritance and call get_metric( metric_name ). Notice you must call add_dependency( metric_name ) in the init function of this class or else we will raise an exception. This allows us to solve the dependency graph.

Lastly, we have MetricGenerator class. The MetricGenerator allows you to create multiple metrics at the same time. Most of the time this is the class you want. Many of our metrics that we generate are MetricGenerators. Instead of having 100’s of Metric files we like to loop over properties and generate huge sets of metrics.

For your first metric we recommend to start with something useful so lets start with a MetricGenerator and DepedentMetric too. In the generator folder create a new file like metric_your_name.py. We start by defining our class name. You can name it whatever you want but try to align it with your file name and start with the word gen.

I’m going to create a new metric that normalizes a previously generated metric likes per follower. The likes per follower is such a small number ‘ 0.001’ so it’s hard to compare schools against each other.

So we start by creating a file named gen_likes_per_follower_normalized.py, We look at the metricGenerator class and see the abstract method generate_metrics(stat_help). We start by using python inheritance to gain the functionality we want. 

class LikesPerFollowerNormalized(MetricGenerator, DependentMetric):
	def __init__(self):
    	self.my_metric_name = "likes_per_follower_normalized"
    	MetricGenerator.__init__(self, expected_metric_names=[ self.my_metric_name])
    	DependentMetric.__init__(self)
    	self.add_dependency('likes_per_follower')

Notice that we Init the Metric Generator with a list of the expected metric names. This is important! Don’t worry we forget all the time and if you forget it will spit out an exception signaling for you to add it in. Secondly notice we added the dependency we plan to use. Again its okay if you forget it an exception will spit out signaling you to add it in!

Next we define the abstract method generate_metrics and some helper functions. In the case of the MetricGenerator the generate_metrics is what returns the individual Metric for each profile that we generate over.

    def generate_metrics(self, stat_helper: TweetAnalyticsHelper) -> list[Metric]:


        # Assuming stat_helper has a method to get a metric by name, which is not evident from the provided code
        likes_per_follower_metrics = self.get_metric('likes_per_follower')


        # Perform normalization on the likes_per_follower metric
        normalized_values = self.normalize(likes_per_follower_metrics)


        # Constructing a Metric object with normalized data
        normalized_metrics = self.create_normalized_metric("likes_per_follower_normalized", normalized_values)


        return normalized_metrics


    def normalize(self, metrics: dict[str, Metric]):
        # Assuming metrics is a dict with profile_name as key and Metric object as value
        # Extract all numerical values from the metrics for normalization
        values = [metric.get_data() for metric in metrics.values()]
        min_val = min(values)
        max_val = max(values)
       
        # Applying min-max normalization
        normalized_values = {profile: (metric.get_data() - min_val) / (max_val - min_val)
                            for profile, metric in metrics.items()}
        return normalized_values
   


    def create_normalized_metric(self, name, normalized_data):
        # Assuming normalized_data is a dict mapping profile names to their normalized values
        metrics = []
        for profile_name, data in normalized_data.items():
            # Creating a new Metric object for each profile with its normalized data
            metric = Metric(owner = profile_name, metric_name= self.my_metric_name )  # Adjust this depending on actual Metric constructor.
            metric.set_data(data)
            metrics.append(metric)
        return metrics




Notice we don’t even need to use the stat_helper! It’s important to define the stat_helper with the type help ‘TweetAnalyticsHelper’. It really allows you to see what’s going on. When generating metrics it helps to look around at our previous work and start from there. You can always debug as you go along with break points to see what is happening. The ultimate goal is to return a list of Metrics with the correct owner which should be profile_name (we use username as the owner for most of our metrics), the correct metric_name, and then setting the metric.set_data() with the correct data.

Now that we have built our class lets add it to the …/metric_system/build.py. Here we can import our metric and add it to the smc anywhere you like. Our dependency solver will automatically order the metrics to be computed in the correct order. That’s why you have to add a metric_name to everything!

Similarly to before let's go to the repo/scripts/generate_metrics.py. Lets run it like it is just to make sure it works. Open up backend/out/test.json and ctrl+f and type your metric_name in. Once you find it verify its what you expected. You make have to go back and fix some things. Once it’s generating correctly, its time to turn of debug mode by setting it to false and rename the file string to “full_metric_output.json”. Now lets generate. Depending on your PC it make take a while so so go grab a cup of coffee and relax. 
Once it’s done let's examine the out folder again. Verify that the file seems right and that your new metric aligns with your expectations. You can move that file into the main directory of the repo and overwrite the old one. 

To upload the metric we are going to use a file called json_to_firebase.py which is located in the scripts folder. In order to run this function we need a json authentication file for the cloud function invoker account. Navigate to the Tide Tweet Metrics Google drive  https://drive.google.com/drive/u/0/home and you should see a file named ttm_key.7z. We used 7 zip 256 sha to encrypt it. If you’re file system can’t decrypt it download 7 zip. https://www.7-zip.org/. After downloading it unzip/unencrypt and put it somewhere on your system, I generally keep it out of the repo incase it somehow got pushed (although I have it in .gitiignore too). The service_account_key in the upload_metrics function must match that key while the file path must match the full_metric_json_output.json that we generated earlier. After getting everything set up run the function!

You should receive something like: 
 200
{"message":"File uploaded and Firestore updated"}

If not verify that your paths are correct. If you’re running into trouble you can try to go to the google cloud cli console using our gmail. Login and go to https://console.firebase.google.com/u/0/ -> tide tweet metrics project -> storage and replace the file. Make sure the file is named exactly as the file you’re replacing. Then go to Firestore database and in the file version collection manually edit the version: “string…”. Changing one letter will cause the local storage version control system to fire an update!

Now that we have added our metrics lets get to work on the frontend. CD into the /web/frontend/ and run the command npm install. After npm packages are done installing you need to globally install angular with the command “npm install -g @angular/cli”. If you have any trouble installing angular globally look for more information here https://angular.io/cli. After angular is done installing you are now ready to serve the front end. You can run the command ng serve –open. Now you can login with our gmail credentials or you can create your own account and login into our gmail admin account and enable yourself. Lets see if we can find our metric! Lets try to make a new card and see if we can find it. Hit card edit and click the plus metric card. See if you can find it. Wait you can’t find can you? Instead lets see if we can find it by adding a graph. Hmm now we see it. Why’s that? Well we have a key translation layer on the frontend that is able to parse are metric keys. Typically our metrics have this type of key structure. Each independent part should be chained with underscores like tweet_likes. If there’s another property like mean. We append it likes this ‘tweet_likes-mean”. Lets go back into the code and add our new metric to the key translation service. 

Navigate to web/frontend/src/core/services and open the key-translator.service.ts. As you can see this service contains a mapping from our metric keys into English words. At the very bottom after likes_per_follower I’ll add mine. You should now see your key correctly translated. 

That completes the add my metric tutorial!

To learn more about our system you can read the documentation
