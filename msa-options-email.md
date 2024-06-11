# Email

![Email settings](<lib/MAP\_DLG\_Email.png>)

![Note Icon](<lib/IMG\_Note.png>)Learn more about **Email Settings** by looking through the rest of this help topic. Or, as an alternative, click on the option you are interested in on the screenshot above.

**Email** features have been a part of *Meeting Schedule Assistant* since version 17.2.4. At the moment they are used by the monthly MWB [volunteers](<mwb-editor-data-volunteering>). It allows them to automatically send me their updated data files each month by email.

![Note Icon](<lib/IMG\_Note.png>)GMail users\! Do you have a Gmail email address? Then it is important that you follow the steps outlined [here](<msa-options-email-google>) first. Then you can proceed as described in this help topic.

I have replicated most of the setting on the [Microsoft Outlook Email Account](<https://support.office.com/en-us/article/add-an-email-account-to-outlook-6e27792a-9267-4aa4-8bb6-c84ef146101b> "target=\"\_blank\"") page. So hopefully most of this will look familiar to you. Please note that it is beyond my help to support you with your email connection settings. Your **email service provider** should be able to supply you with whatever you require.

## Step 1

Type in your **name** and **email address**. This information will be used when sending the emails on your behalf.

![User Information](<lib/DLG\_Email\_UserInfo.png>)

## Step 2

Do you have a Google Email address? Then you will need to set the **Connect to Google** option and press the **Authorise** button. This [help topic](<msa-options-email-google>) provides more information about the authorization process. Proceed to [Step 5](<msa-options-email#TEST\_ACCOUNT\_SETTINGS>) when you are ready.

For all **other email accounts** you will need to supply the **Server Information** and **Logon Information**.

## Step 3

Specify your **outgoing mail server** and **encrypted connection type**.

![Server Information](<lib/DLG\_Email\_ServerInfo.png>)

Here are some popular ones (subject to change):

| **Email Service Provider** | **SMTP Mail Server** | **Port** | **Encryption Type** |
| --- | --- | --- | --- |
| Hotmail/Outlook | smtp.live.com | &#53;87 | SSL/TSL |
| Yahoo | smtp.mail.yahoo.com | &#52;65 | SSL/TSL |


These are the default settings:

* Encryption: **None**
* Port: **25**
* Server time out: **30 seconds** (You can change this in *10 second intervals* up to a maximum of **10 minutes**.)

Please check with your email service provider if you are unsure about what settings to use.

![Note Icon](<lib/IMG\_Note.png>)Yahoo users need to log into their Yahoo account and go to the Account Security page. Then enable the option [Allow apps that use less secure sign in](<https://help.yahoo.com/kb/SLN27791.html?guccounter=1> "target=\"\_blank\"").

## Step 4

Provide your **username** and **password**.

![Logon Information](<lib/DLG\_Email\_LogonInfo.png>)

Please be aware that the password is **NOT** used for *GMail* users. You should still specify it, but for GMail users the application will connect using a **OAuth2** token. See [here](<msa-options-email-google>) for more details.

## Step 5

Finally, press ![Test Account Settings Button](<lib/DLG\_Email\_BTN\_TEST\_ACCOUNT.png>) to **verify** your settings. An error log is displayed if any problems occur. Otherwise, if all is well, you will see this message:

![All tests completed successfully](<lib/DLG\_Email\_Message.png>)

If you look in your email in-box you should hopefully received a test email.

![Note Icon](<lib/IMG\_Note.png>)If you are a [volunteer](<mwb-editor-data-volunteering>) then you should also have a look at the [Monthly Workbook Data](<msa-options-monthly-data>) settings.
