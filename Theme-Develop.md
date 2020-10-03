## Make a simple theme

### Create theme PY file
```
def theme_main ():
    import os
    os.system("rm main_txt.py")
    os.system("wget https://github.com/") #Fill in your main_txt.py file address
    os.system("rm com_main.py")
    os.system("wget https://github.com/") #Fill in your com_main.py file address
    os.system("clear")
    return True
def theme_tf ():
    return "OMG" #Fill in your topic name in "", case sensitive.
```

### Make a main_txt.py
```
def main_txt ():
    return "1: XXXX"    #The format is label (starting from 0): set name+","
```