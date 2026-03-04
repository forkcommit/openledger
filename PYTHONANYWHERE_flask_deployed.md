 PythonAnywhere Setup (OpenLedger Backend)

1. Logged into pythonanywhere.com  
2. Web tab → Add new web app  
3. Manual configuration → Python 3.11  

Opened Bash console:

4. Cloned the private backend repository  
   (files used: `chain.py`, `ledger.json`, `requirements.txt`)  

5. Installed dependencies:(flask)

   pip3.11 install --user -r requirements.txt

Edited WSGI file:

6. Set application path to the project directory and imported:

   from chain import app as application

Reloaded the web app.

Backend live at:
https://forkcommit.pythonanywhere.com
The json data at:
https://forkcommit.pythonanywhere.com/ledger
