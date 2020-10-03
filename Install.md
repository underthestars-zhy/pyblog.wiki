## Start installing PyBlog

1. Download the master file
2. Open ssh connection
3. `yum install -y unzip zip`
4. `cd /www/wwwroot/_website_`
5. `python3 main.py`

## Re-install

1. Open ssh connection
2. `cd /www/wwwroot/_website_`
3. `python3 clean.py`
4. `python3 main.py`

## QA

Q: Do I need a database?
A: We use the built-in **SQLite** database, so no other operations are required.