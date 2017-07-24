BadIntent is the missing link between the Burp Suite and the core Android's IPC/Messaging-system. BadIntent consists of two parts, an Xposed-based module running on Android and a Burp-plugin. Based on this interplay, it is possible to use the Burp's common workflow and all involved tools and extensions, since the intercept and repeater functionality is provided. BadIntent hooks deeply into the Android system, performs various method redirections in Parcels and adds additional services to provide the described features. Most notably, BadIntent works system-wide (*experimental feature*) and is not restricted to individual user apps.


In the subsections you can learn how BadIntent
1. can be [[configured|https://github.com/mateuszk87/BadIntent/wiki/Configuration]],
2. is used to perform various pentesting activities such as in the following [[examples|https://github.com/mateuszk87/BadIntent/wiki/Showcases]]:
  * identifying [[insecure logging|https://github.com/mateuszk87/BadIntent/wiki/Showcases#insecure-logging]], [[access control issues|https://github.com/mateuszk87/BadIntent/wiki/Showcases#access-control-issues]], [[pasteboard vulnerabilities|https://github.com/mateuszk87/BadIntent/wiki/Showcases#pasteboard-vulnerability]], 
  * conduct and configure [[intent sniffing|https://github.com/mateuszk87/BadIntent/wiki/Showcases#intent-sniffing]], [[brute force attacks|https://github.com/mateuszk87/BadIntent/wiki/Showcases#brute-force]],  
  * [[AIDL testing|https://github.com/mateuszk87/BadIntent/wiki/Showcases#aidl-testing]], [[GCM attacks|https://github.com/mateuszk87/BadIntent/wiki/Showcases#cloud-messaging]], and searching for [[WebView vulnerabilities|https://github.com/mateuszk87/BadIntent/wiki/Showcases#mobile-xss-web-view]] 
  * and finally how BadIntent can be (mis-)used as a [[keylogger|https://github.com/mateuszk87/BadIntent/wiki/Showcases#keylogger]]
3. and how BadIntent [[works|https://github.com/mateuszk87/BadIntent/wiki/Under-the-Hood]]