# Showcase 
In this section we will have a look how BadIntent can be used for Pentesting purposes. Some examples will use the [[https://github.com/dineshshetty/Android-InsecureBankv2]] app, which is an on purpose insecure app in order to be able to train or demonstrate typical vulnerabilities. 

## InsecureBankv2 

### Preparations
Setup BadIntent filter properties as follows in order to monitor the app and all transactions:

```
Package filter regex: com.android.insecurebankv2
Interface filter regex:  .*
Capture Log: true
```

### Insecure Logging
BadIntent can be configured to monitor logs using the *Capture Logs* switch in BadIntent Android preferences. After logging in to InsecureBankv2 you can observe that the username and password is logged: 

<img src="https://github.com/mateuszk87/BadIntent/blob/master/doc/img/insecure_logging.png" width="500" />


### Access Control Issues
Accidently exported activities can be attacked using the Repeater functionality. In the following example a previously used PostLogin is repeated in order to bypass the login screen.

<img src="https://github.com/mateuszk87/BadIntent/blob/master/doc/img/access_control_repeat.png" width="500" />


As a result, the PostLogin view is opened without having entered the user credentials:


<img src="https://github.com/mateuszk87/BadIntent/blob/master/doc/img/access_control_result.png" width="300" />

### Pasteboard vulnerability
Pasteboard vulnerabilities can be easily detected. Therefore, BadIntent Android’s preferences need to be configured as follows:
```
Interface filter regex:  .*Clipboard
```
As you can observe in the following HTTP history, account information (Text: *88888888*) are sent to the clipboard. 

<img src="https://github.com/mateuszk87/BadIntent/blob/master/doc/img/pasteboard.png" width="500" />


### Brute Force


# Other Showcases

## Keylogger
Although this is not the purpose of BadIntent, it is possible to create a keylogger. The only thing you have to do is setting up BadIntent Android’s preference:
```
Interface filter regex:  .*InputContextCallback
```
Soft keyboard entries can be easily tracked, since the InputManager creates IInputContextCallbacks containing the entered text using in the keyboard. For more information please refer to the official IME documentation: https://developer.android.com/guide/topics/text/creating-input-method.html

<img src="https://github.com/mateuszk87/BadIntent/blob/master/doc/img/keylogger.png" width="500" />


## Mobile XSS Web View
## AIDL Testing
## Intent Sniffing
## Cloud Messaging

