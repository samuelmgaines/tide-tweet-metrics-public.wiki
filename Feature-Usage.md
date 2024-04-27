# Authentication and Permissions

### Permissions
There are two types of users: admins and regular users ("users"). Users can login, create/edit dashboards, use the tweet optimizer, and opt in for email reports. Admins can do everything users can do along with changing the primary Twitter account, performing a metric update, and approving/removing user accounts.

### Log In and Log Out
An approved user can log in from the home page by clicking "Create Account / Log in" and then entering credentials. The user can log out by clicking the log out icon at the top right of the page.

<img width="342" alt="Screenshot 2024-04-25 at 3 34 07 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/521a1b5c-f047-42d3-a9d5-2a373944a5fe">


### Creating an Account
To create an account from the home page, a user should click on "Create Account / Log in" then "Create an account!". The user should then enter his or her email and password and submit. After this, this user must wait for an admin to approve the account creation.

<img width="355" alt="Screenshot 2024-04-25 at 3 29 19 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/65263009-4941-4afb-be1c-d784ef5ee9f6">
<img width="524" alt="Screenshot 2024-04-25 at 3 30 06 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/40a27982-3506-4bff-b7dd-a69d5d9fb48c">


### Account Controls
To approve or reject an account, an admin should log in and click "My Profile" on the sidebar. The admin should scroll down to find the "Admin Control" section, where he or she can approve or reject each requested account by clicking the green checkmark or the red x. Here, the admin can also remove current accounts by clicking the drop down arrow beside "Approved Accounts" and clicking the trash can icon by the account to be removed.

<img width="824" alt="Screenshot 2024-04-25 at 3 31 02 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/b0a75564-2fce-4f3a-87ce-2438ac677395">
<img width="818" alt="Screenshot 2024-04-25 at 3 28 18 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/0e3381ee-53c4-48e8-9ad1-b494aae33705">


# Dashboard Manipulation

### Grids, Cards and Graphs
A dashboard consists of a collection of grids. There are two types of grids: card grids (containing cards) and graph grids (containing, you guessed it, graphs). Cards display numerical metrics from one or two accounts. Graphs can visually show metrics for any number of accounts.

<img width="1536" alt="Screenshot 2024-04-25 at 3 51 44 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/9ddb22b0-307e-474a-9441-680fd56800d4">

### Manipulating Grids, Cards, and Graphs
To create your first grid on a dashboard, click "Add my first grid". From here, choose a name for your grid and a grid type (card grid or graph grid). Then, specify which cards/graphs to include in your new grid.

<img width="393" alt="Screenshot 2024-04-25 at 3 42 54 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/239ad78b-83be-447e-90b2-ba4c293aa5df">
<img width="298" alt="Screenshot 2024-04-25 at 3 43 30 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/b2d469e7-69e9-4916-94b9-7d93e5a3413e">


Clicking "Grid Edit" allows a user to create, move, and delete grids. The user can add a new grid by clicking "Add Grid" and creating a new grid as specified above. The user can change the order of grids by dragging them up or down accordingly. The user can also delete a grid by clicking the trash can icon by a specific grid. When the user is done editing grids, he or she should click "Confirm".

<img width="1536" alt="Screenshot 2024-04-25 at 3 53 32 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/14520300-deb8-40e7-90d8-c29cc93ca92a">

Clicking "Card Edit" allows a user to create, move, and delete cards/graphs within a grid. The user can add a new card/graph to a grid by clicking the plus sign in a grid and specifying which card/graph to add. The user can move cards/graphs within a grid by dragging the card/graph to its new desired location. The user can also delete a card/graph by clicking the red x at the top right corner of a specific card/graph. When the user is done editing cards/graphs, he or she should click "Confirm".

<img width="1536" alt="Screenshot 2024-04-25 at 3 54 15 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/9641dd51-e1ab-430d-b32c-d4fe41e41a48">

### State Persistence
If you want your dashboard to return to a certain state (regarding Grids, Graphs, and Cards) when you reload it, hit the *Save* button in the top right corner.

<img width="342" alt="Screenshot 2024-04-25 at 3 34 07 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/521a1b5c-f047-42d3-a9d5-2a373944a5fe">

### Custom Dashboards
Users can create more than one dashboard. A user can create a dashboard by clicking "Add" under "Custom Boards" on the sidebar. The user should then name the dashboard. The new dashboard can be accessed through the sidebar and edited like normal.

# Metric System

The metric system is a backend system responsible for calculating key metrics from given tweet data. An admin can run the metric system and generate updated metric by logging in, and then clicking My Profile on the sidebar. The admin should then click Update under Metric Update in the Admin Control section of the page.

<img width="741" alt="Screenshot 2024-04-25 at 5 48 36 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/2afd00b0-bc72-4ead-89cd-a9f6a0e321fd">


For more details on the inner-workings of the metric system, view the [Software Modification and Extension](https://github.com/samuelmgaines/tide-tweet-metrics-public/wiki/Software-Modification-and-Extension) page of this Wiki.

<# Crawler>

# Email Reporting

Any user can opt in for email reports. The user should log in and click My Profile on the sidebar. The user should then check or uncheck the box beside "Opt in for E-Mail Reports" in the E-Mail Report section. Right now, the email system is set up so that each opted-in user will receive an email whenever the main dashboard is updated. However, further development could be done here to make it a weekly report giving any updates or trends.

<img width="743" alt="Screenshot 2024-04-25 at 5 49 11 PM" src="https://github.com/samuelmgaines/tide-tweet-metrics-public/assets/99680407/e834377c-7a6f-420f-89e4-8ca65d8fd8a0">

# Tweet Optimizer

Any user can access the tweet optimizer by clicking on Optimizer on the sidebar. The user should then enter a Tweet where it says "Input Tweet here" and click Submit. The optimizer will take some time to run, but an optimized tweet will eventually appear in the Improved Tweet box under the input box. Additionally, under this there will be displayed the estimated likes for both the original tweet and the new tweet.