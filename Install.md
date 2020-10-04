## Start installing PyBlog

1. Download the master file
2. Open ssh connection
3. `cd /www/wwwroot/_website_`
4. `python3 main.py`

**Recommended implementation**:
<br>
`yum update`

## Re-install

1. Open ssh connection
2. `cd /www/wwwroot/_website_`
3. `python3 clean.py`
4. `python3 main.py`

## Install themes

1. Download the theme_main.py file and place it in the website and directory.
2. Modify the theme in main.py, pay attention to the case of the name.

## QA

Q: Do I need a database?
A: We use the built-in **SQLite** database, so no other operations are required.