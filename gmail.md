***
[|<toc](manual)  
[<AOL/CompuServe/aim](aim)  
[^common settings](presets)  
[>web.de](webde)  
***

>To configure the 'Email' app on an Android device for access to Gmail, just follow the steps below:

    Enable IMAP in your Gmail settings.
    Open the Email application.
    Tap and the Settings
    In the top corner, tap  select Next to get started with setup.
    Enter your full Gmail address and password, then select Next.
    On the next screen, you can give the account a nickname and choose the name to display on your outgoing messages. Tap Done.

>And you're done. You can verify your settings from the Inbox view by tapping , select Account and then scroll to Server settings.

        Incoming settings
        IMAP server: imap.gmail.com
        Port: 993
        Security type: SSL (always)

        Outgoing settings
        SMTP server: smtp.gmail.com
        Port: 465
        Security type: SSL (always)

>If you have any trouble, you may have to turn on 'Less Secure Apps' support for your Gmail account.

    Explanation: [https://support.google.com/accounts/answer/6010255?hl=en](https://support.google.com/accounts/answer/6010255?hl=en)
    Setting: [https://www.google.com/settings/security/lesssecureapps](https://www.google.com/settings/security/lesssecureapps)


>Now that your account is set up, learn how actions in your client sync with Gmail.
You can read your Gmail messages from a client or device that supports POP, like Microsoft Outlook.
Here's how to enable POP in Gmail:

    Sign in to Gmail.
    Click the gear in the top right.
    Select Settings.
    Click Forwarding and POP/IMAP.
    Select Enable POP for all mail or Enable POP for mail that arrives from now on.
    Choose what to do with your messages after your POP client or device receives them.
    Click Save Changes.

>Although the radio button next to your selected option may not stay selected, Gmail displays the status next to 'POP Status:.' When you enable POP, your settings display 'POP Status: POP is enabled.'
If your POP settings are turned off, the status will indicate that POP is disabled.

**Standard configuration instructions:**

        Incoming Mail (POP3) Server - requires SSL: 	pop.gmail.com
        Use SSL: Yes
        Port: 995

        Outgoing Mail (SMTP) Server - requires TLS or SSL: 	smtp.gmail.com
        Use Authentication: Yes
        Port for TLS/STARTTLS: 587
        Port for SSL: 465

    Server timeouts Greater than 1 minute, we recommend 5

    Full Name or Display Name: 	[your name]
    Account Name or User Name: 	your full email address (including @gmail.com or @your_domain.com)

    Email Address: 	your email address (username@gmail.com or username@your_domain.com)
    Password: 	your Gmail password

>Unless you're using recent mode to download mail to multiple clients, make sure you've opted not to leave messages on the server. Your POP settings in Gmail settings are what determines whether or not messages stay on the server, so this setting in your client won't affect how Gmail handles your mail.
If your client does not support SMTP authentication, you won't be able to send mail through your client using your Gmail address.
If you're having trouble sending mail but you've confirmed that encryption is active for SMTP in your mail client, try to configure your SMTP server on a different port (465 or 587).

***
[|<toc](manual)  
[<AOL/CompuServe/aim](aim)  
[^common settings](presets)  
[>web.de](webde)  
***