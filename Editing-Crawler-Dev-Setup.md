## Setup Steps
1. Download REPO or clone inside VSCode
2. Navigate in the VSCode terminal or some other terminal to the `TideTweetMetrics` folder.
3. In VSCode go to command palette Create: Python Environment and select Venv.
4. When done create venv verify (.venv) is before the terminal else you may need to open up another terminal in vscode.
5. Copy and paste into the terminal and run `pip install -r requirements.txt`
6. Download the [chromedriver](https://googlechromelabs.github.io/chrome-for-testing/#stable) to your place of choice and then [add it into your environmental variables system path](https://www.java.com/en/download/help/path.html). Don't download Chrome you must download **ChromeDriver**. Don't add your entire downloads to System path, put the chrome driver in its own folder somwhere.
7. Run the `dev_setup_test.py` file to verify everything is working. It should pull up a chrome browser. If nothing is happening and no errors reported then you did something wrong in step 6.