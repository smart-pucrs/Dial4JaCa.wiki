# Testing project locally with the pagekite

**The [pagekite](http://pagekite.net/) is an open-source solution that generates a secure and instant URL for the localhost server running on your machine.**  
**To use it you need to have [Python 2.7](https://www.python.org/download/releases/2.7/) installed.**

Access http://pagekite.net/ Click `Download` and follow the installation steps for your operating system.

![](resources/img/homePagekite.png)

Click `Sign up` and enter the data requested to register.

![](resources/img/signUpPagekite.png)

You will receive an activation email. Click on the activation link received in your email to be able to use your account.
With the JaCaMo application running (`gradle run`), open a new terminal and navigate to the folder where the pagekite was installed and run the command.

```
python2.7 pagekite.py --signup
```
Follow the instructions at the terminal and enter the data requested by the `pagekite`.

![](resources/img/runPagekite.png)

If it is pointing to port 80, you can stop the service and change the configuration file `.pagekite.rc` that it creates in the folder `home` changing the port number to `8080`. And then, run the command above again.

![](resources/img/pagekiteRc.png)

Your application link will be `https://<the name of the kite entered at startup>.pagekite.me`. You can also see it by accessing your account at http://pagekite.net/ . Paste this copied https link into your Dialogflow agent's fulfillment tab under Webhook/URL and click Save.
To see how to create dialogflow intentions click [here](#criando-intenção-e-configurando-fulfillment-no-dialogflow).

![](resources/img/pagekiteFulfillment.png)

Now, you can now make calls directly from your chatbot in Dialogflow to your agent Jason running on your machine. 

#### Links Úteis
- http://pagekite.net/
- http://pagekite.net/downloads
- http://pagekite.net/support/quickstart/#firstrun
- http://pagekite.net/support/intro/

