# Web01
## Networking
* The ENS192 (ens192) is 10.0.5.100, with a gateway/DNS of 10.0.5.1

## Firewall rules (firewall-cmd)
NOTE: run with privileges or sudo, otherwise you won't be able to configure it. 
```
firewall-cmd --add-port=22/tcp --permanent
firewall-cmd --add-port=80/tcp --permanent 
firewall-cmd --reload
firewall-cmd --list-all (to make sure the changes have been applied)
```
### Installing the Google PAM (Authenticator for MFA) 
```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install google-authenticator
```
### Running google-authenticator 
```
google-authenticator
```
### Answer prompts
```
Do you want authentication tokens to be time-based (y/n) y

Do you want me to update your "/home/<user, such as champuser, damion, hermione, et cetera>/.google_authenticator" file (y/n) y

Do you want to disallow multiple uses of the same authentication token? This restricts you to one login about every 30s, but it increases your chances to notice or even prevent man-in-the-middle attacks (y/n) y

By default, tokens are good for 30 seconds. In order to compensate for possible time-skew between the client and the server, we allow an extra token before and after the current time. If you experience problems with poor time synchronization, you can increase the window from its default size of +-1min (window size of 3) to about +-4min (window size of 17 acceptable tokens). Do you want to do so? (y/n) n

If the computer that you are logging into isn't hardened against brute-force login attempts, you can enable rate-limiting for the authentication module. By default, this limits attackers to no more than 3 login attempts every 30s. Do you want to enable rate-limiting (y/n) y
```
### Configuring the SSH (pam.d+sshd_config)
* Firstly, you will want to (if installed) use the following text editor or text editor of your choice:
``` 
sudo vim /etc/pam.d/sshd
```
* Add the following code/text to the bottom of this file:
- ![image](https://user-images.githubusercontent.com/54783242/133023020-ab42d663-b953-4f4d-b17e-1f6c118680bf.png)

* For the MFA to be supported by SSH, you will want to make sure the top line (that is commented) is uncommented, and that the uncommented is commented (the bottom one):
- ![image](https://user-images.githubusercontent.com/54783242/133023299-83291925-df9d-4fec-b9b2-2b4a3b10b043.png)
```
sudo vim /etc/ssh/sshd_config
```
### Restarting SSH
```
sudo systemctl restart sshd.service
```