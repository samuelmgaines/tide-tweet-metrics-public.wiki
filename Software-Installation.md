# Private Systems Deployment
To deploy the private systems of this project (metric system, crawling system, testing system, and Django middleware) to a server of your choice, follow these steps. 
1. If not already done, install Docker on your server.
2. If not already done, clone the project repository.
3. Ensure that `mongodb_dump.tar.gz` is located in the root directory of the project. This file holds an extracted version of an already loaded MongoDB instance. Your deployed MongoDB instance will start preloaded with the data in this compressed file. If you want to start with a blank database, skip this step.
  - If you do not have information in your Mongo Database, we have created a Mongo dump of about 100,000 that you can import to your database. It is located in the Google Drive of tidetweetmetrics@gmail.com:
<img width="1006" alt="Screenshot 2024-04-24 at 6 18 29 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/25ef0673-141d-4b15-9466-fd2f0240b967">
4. Open `main_config.json`. Set `DB.HOST` to `"ttm-mongo"` (to reference the deployed database) and `DB.PASSWORD` to a password of your choice.
5. Open `Dockerfile`. Adjust lines 17 and 21 to the ports on the server in which you would like the system to be hosted on. For example, if you would like to host the system on port 80, line 17 should read `EXPOSE 80` and line 21 should read `CMD ["python", "manage.py", "runserver", "0.0.0.0:80"]`.
6. Open `docker-compose.yml`. Similarly, set line 7 to this port. For the example from step 5, line 7 should read `- "80:80"`.
7. Open `docker_runner.sh`. This is the script that deploys your project to Docker. Set line 9 to the database password you chose in step 4. Line 9 should read `password="your_password_here"`, where `your_password_here` is replaced with your chosen password.
8. You are ready to deploy! Run the deployment script with `./docker_runner.sh`. You might need to adjust permissions or use `sudo` depending on the server.

# Public System Deployment
To deploy the public systems of this project (dashboard and Firebase middleware) to a server of your choice, follow these steps.