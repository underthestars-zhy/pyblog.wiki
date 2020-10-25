## Start installing PyBlog

1. Download the master file
2. Open ssh connection
3. `cd /www/wwwroot/_website_`
4. Install Python>=3.9
5. `pip install markdown`
6. `python(3) main.py`

**Recommended implementation**:
1. `yum update`
2. If your server is in China, you need to execute the code: `sudo vi /etc/hosts` than:
`13.229.188.59 github.com`
`59.24.3.173 gist.github.com`
`13.250.94.254 api.github.com`
`185.199.108.153 assets-cdn.github.com`
`151.101.108.133 raw.githubusercontent.com`
`151.101.108.133 user-images.githubusercontent.com`
`151.101.228.133 gist.githubusercontent.com`
`151.101.108.133 camo.githubusercontent.com`
`151.101.76.133 avatars0.githubusercontent.com`
`151.101.76.133 avatars1.githubusercontent.com`
`151.101.76.133 avatars2.githubusercontent.com`
`151.101.76.133 avatars3.githubusercontent.com`
`151.101.76.133 avatars4.githubusercontent.com`
`151.101.76.133 avatars5.githubusercontent.com`
`151.101.76.133 avatars6.githubusercontent.com`
`151.101.76.133 avatars7.githubusercontent.com`
`151.101.76.133 avatars8.githubusercontent.com`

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