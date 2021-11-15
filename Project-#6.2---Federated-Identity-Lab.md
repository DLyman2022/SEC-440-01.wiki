### Creating OAuth App on Github
* This process is relatively straightforward-- 
   1) Go to Github, and go to Settings ==> Developer Settings ==> Oauth apps
   2) Click on "New OAuth App", in which you really only need to give it a name-- the logo is optional. 
   3) To access the application initially, you will want https://127.0.0.1:5000 and https://127.0.0.1:5000/callback (homepage URL and Authorization callback URL respectively).
* Once created, you will be given a client ID (public) and client secret (Essentially a private key-- treat it like that and save it somewhere. You only  get access to this (at least to view  the whole key) _once_). 
### Creating the python application
* Use [this](https://github.com/DLyman2022/SEC-440-01/blob/main/oauth-lab/source/app.py) as an example, and create a creds.json file to hold the client ID (public), that client secret you created, and the authorization base url/token url. 
### Installing dependencies/creating python virtual environment for the app
```sudo apt update``` (Less of a chance to have broken packages)

```sudo apt install -y build-essential python3-pip libffi-dev python3-dev python3-setuptools libssl-dev```

```sudo apt install python3.8-venv```

```mkdir oauth-lab``` and then cd to that directory

```python3 -m venv venv```

```source venv/bin/activate```

```pip3 install wheel```

### Creating requirements.txt 
```
requests==2.21.0
Flask==1.0.2
oauthlib==3.0.1
requests_oauthlib
pyOpenSSL==19.0.0
Flask-Login==0.4.1
```
Install this with ```pip3 install -r requirements.txt``` and then run the app with ```python3 app.py```
### Reflection 
* There weren't too many issues on my end, only ran into a few issues booting things up (more blame towards exhaustion than anything). There were only a few lingering issues-- mainly when the _all_ dependencies didn't install (oftentimes requests_oauthlib or flask-- I had to manually install those)-- but changing my oauth url to be the AWS instance (by creating a new instance for oauth and calling it prod/production) proved to work well. Otherwise, everything worked the way it was supposed to after a bit of time putting everything together. 

