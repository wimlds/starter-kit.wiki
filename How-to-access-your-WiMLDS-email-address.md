**August 2020 WiMLDS Email Update:**  Dreamhost (our hosting provider) no longer allows email addresses to be full email accounts and forwarding email accounts at the same time. To accommodate this change and to simplify our digital infrastructure, we are only setting up forwarding emails for chapters moving forward.  This way, chapters have a public facing email address (e.g. yourcity@wimlds.org) that can be used to contact organizers, and organizers can still use this email to set up chapter social media accounts.

For organizers with a personal wimlds.org address and/or a full chapter email address (not just forwarding address), this page gives instructions on how you can access your WiMLDS email via webmail or by using an email client on your phone or computer. Here is the [full documentation](https://help.dreamhost.com/hc/en-us/sections/203272208-Email-Clients) for how to use your wimlds.org email on various email clients, and below are some more detailed examples contributed by WiMLDS organizers.  (The screenshots below were borrowed from rladies.org so any example should replace "rladies.org" with wimlds.org" though everything else is the same).

If you want to change your email password, you can do that [here](http://mailboxes.wimlds.org/).

### Smartphone

Here are instructions for adding an email account to an [iPhone](https://help.dreamhost.com/hc/en-us/articles/216385537-How-to-set-up-email-on-an-iPhone) and [Android](https://help.dreamhost.com/hc/en-us/articles/216662028-How-to-configure-email-on-an-Android-phone).

### Webmail

Full instructions [here](https://help.dreamhost.com/hc/en-us/articles/216540008).

1. Go to [https://webmail.dreamhost.com](https://webmail.dreamhost.com/)

2. Enter your email address and password, as in the screenshot below ![](https://github.com/rladies/starter-kit/blob/master/figures/webmail.png)

3. Your mail box looks will look like this ![](https://github.com/rladies/starter-kit/blob/master/figures/webmail_in.png)

  
### Thunderbird

1. Open Thunderbird Mail, then go to File -> New -> Existing Mail Account

2. Enter your full name, email address and password as shown in the screenshot below (replace rladies.org with wimlds.org) ![](https://github.com/rladies/starter-kit/blob/master/figures/thunderbird1.png)

3. Click on Continue

4. The configuration parameters should be picked up automatically. If not, click on manual configuration and enter the following:

  - INCOMING (IMAP)
    - server host name: mail.wimlds.org
    - port: 143
    - SSL: STARTTLS
    - Authentication: Normal password

  - OUTGOING (SMTP)
    - server host name: smtp.wimlds.org
    - port: 587

  - USERNAME
    - incoming: your username (e.g. if your address is maggie@wimlds.org, your username is maggie)
    - outgoing: your username (see above)

5. Finally click on Done ![](https://github.com/rladies/starter-kit/blob/master/figures/thunderbird2.png)


### Gmail

**July 2020 Update for Gmail users:** Use the instructions on Dreamhost [here](https://help.dreamhost.com/hc/en-us/articles/115000326592-Use-Gmail-to-send-from-your-DreamHost-email-address) instead because they have recently changed (screenshots below need to be updated).

1. Go to your gmail account, then click on the Settings (cog) icon on the top-right corner ![](https://github.com/rladies/starter-kit/blob/master/figures/gmail1.png)

2. Select the Account & Import, then click on 'Add another email address that you own' (Send mail as section)![](https://github.com/rladies/starter-kit/blob/master/figures/gmail2.png)

3. Insert you name and email address, then click on 'Next step' ![](https://github.com/rladies/starter-kit/blob/master/figures/gmail3.png)

4. Insert SMTP (mail.wimlds.org), port (587), username (here you should enter the entire email address!!!), password and select 'secure connection using TLS'. ![](https://github.com/rladies/starter-kit/blob/master/figures/gmail4.png)

5. Finally click on 'Add account'.


### Outlook

1. Go to your Microsoft account (e.g.: hotmail, msn, outlook,etc), then click on the **Settings** (the gear)/**Configuración** (el engranaje) icon on the top-right corner and select **Connected accounts/Cuentas conectadas**

![Setting -> Connected accounts](https://github.com/rladies/starter-kit/blob/master/figures/outlook1.png)

2. Choose **Other email accounts/Otras cuentas de correo electrónico**.

![Another mail account](https://github.com/rladies/starter-kit/blob/master/figures/outllok2.png)

3. On the _Connect your email account_ page, enter your full name, email address and password as shown in the screenshot below. Also select the option **Manual configuration/Configurar manualmente las opciones de la cuenta (cuenta POP, IMAP o Solo envío)** and then click **OK/Aceptar**

![Full name, emal address ans password](https://github.com/rladies/starter-kit/blob/master/figures/outlook3.png)

4. Choose **Setting IMAP or SMTP connection/Configuración de conexión de IMAP o SMTP** and click **OK/Aceptar**

![Select IMAP or SMTP](https://github.com/rladies/starter-kit/blob/master/figures/outlook4.png)

5. At the **New IMAP account connection/Nueva conexión de cuenta IMAP** page, enter the email address of the account you're connecting in the email address box. In the user name box, enter the email address again, and then enter your email password in the Password box as shown in the screenshot below.

![Account information](https://github.com/rladies/starter-kit/blob/master/figures/outlook5.png)

6. In the **Server Information/Información del Servidor** section use these data

    - Incoming IMAP server/Servidor entrante (IMAP):  mail.wimlds.org
    
    - Incoming server port/Puerto de servidor entrante: 143

    - Authentication/Autenticación: Basic/Básica

    - Encryption/Cifrado: TLS

and click **OK/Aceptar**

![](https://github.com/rladies/starter-kit/blob/master/figures/outlook6.png)

7. Outlook shows a message telling you that the account was successfully connected. Click **OK/Aceptar**. You see the account as in the screenshot below.

![Account conected](https://github.com/rladies/starter-kit/blob/master/figures/outlook7.png)