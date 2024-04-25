# FAQs

### Why can I not change the Primary Twitter Account?
If the Primary Twitter Account box is grayed out on your My Profile page, it is because you are not an admin. Reach out to an admin to request the change to be made.

### Why am I getting permission errors when trying to run the Docker script?
Depending on your server, Docker commands could require elevated privileges. Add `sudo` to the beginning of your `docker_runner.sh` execution. If you are still receiving permission errors, you might need to adjust the contents of `docker_runner.sh` to include `sudo` in some scripted commands.

### Why are my metrics generated over time failing the automated tests? They were working yesterday, and I made no changes.
The automated tests compare manually calculated metrics with mass generated metrics. These generated metrics are stored in `ex_testing_metric_out.json`. If your metrics over time are failing, it is probably because this file was generated in the past (and is therefore holding out of date metrics). Make sure you update the contents of this file by executing `tests/backend/metric_system/test_metric_system.py`. Remember, `main_config.json` must be configured to access the MongoDB, as this script reaches out to the database when generating the metric output.

### Question 4
Answer 4

### How can I be as cool as you guys?
We're flattered that you asked. The answer is to become a member of the Tide Tweet Metrics community. Remember, **Keep it neat, data complete, Tide Tweet Metrics!**