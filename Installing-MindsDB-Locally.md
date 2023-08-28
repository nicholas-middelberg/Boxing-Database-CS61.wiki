[MindsDB Documentation for Installation](https://docs.mindsdb.com/quickstart)

#### My Process on M1 Macbook Air

1. (In terminal) Cloned github repo:
```
git clone https://github.com/mindsdb/mindsdb.git
```

2. Create python virtual environment to install MindsDB: 
```
python3 -m venv mindsdb-venv
```

3. Activate virtual environment: 
```
source mindsdb-venv/bin/activate
```

4. Install prerequisites: 
```
cd mindsdb/requirements && pip install -r requirements.txt
```

5. Install MindsDB: 
```
cd .. && python setup.py develop
```

6. Starting MindsDB server: 
```
python -m mindsdb
```
- this statement was unsuccessful and threw the error "ImportError: failed to find libmagic.  Check your installation"

7. Following MindsDB documentation, attempted to install libmagic manually:
```
pip install python-magic-bin
```
- this was also unsuccessful and threw error "ERROR: Could not find a version that satisfies the requirement python-magic-bin (from versions: none)
ERROR: No matching distribution found for python-magic-bin"

8. After consulting Issues on MindsDB github, Stack Overflow, Reddit, etc. I used to following statement to resolve the issue (Note: homebrew must be installed for this statement to work)
```
brew install libmagic
```

After rerunning step 6, the following page opened on my browser:

<img width="1440" alt="Screenshot 2023-08-26 at 11 19 32 PM" src="https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/e43df336-d089-4927-9e71-0404822b7f84">

