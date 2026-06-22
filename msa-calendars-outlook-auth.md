# Authorisation

To use the **Outlook Calendar** feature, you’ll need a valid Outlook or Hotmail account. Meeting Schedule Assistant must be authorised to access your calendars, and this process normally only needs to be completed once.

⚠️ **Internet access required:**\
If you use a software firewall, you may see prompts asking whether to allow the application to connect to the internet. Choose **Allow** when prompted.

Outlook Calendar synchronisation uses a one‑time **OAuth2** sign‑in process. Once authorised, Meeting Schedule Assistant can create and update events in your Outlook calendars.

## Step 1 — Begin Authorisation

Press the **Sign In** button to begin the process:

![Screenshot of the Calendar Options window. The Outlook tab is selected, and the Sign In button is highlighted in red to indicate where to begin the authorisation process.](<lib/Outlook\_OAuth\_01.png>)

Figure 1: Calendar Options window showing the Outlook tab with the Sign In button highlighted.

⚠️ **Important:** Review the message carefully before continuing.

![Outlook — Step 1 Message](<lib/Outlook\_OAuth\_01\_Message.png>)

Figure 2: Popup message displayed after selecting Sign In, explaining that a code will be copied to the clipboard.

## Step 2— Enter the Code

The form below will appear in your browser. Simply paste the **code** (which is already on the **clipboard**) into the designated field and click **Next**.

![Outlook — Step 2](<lib/Outlook\_OAuth\_02.png>)

Figure 3: Microsoft authorisation screen prompting the user to enter the code copied to the clipboard.

## Step 3— Choose an Account

Sign in using the Outlook / Hotmail account you want to synchronise. Enter your password when prompted and continue.

![Outlook — Step 3](<lib/Outlook\_OAuth\_03.png>)

Figure 4: Microsoft sign‑in and password screens used to authenticate your Outlook or Hotmail account.

## Step 4— Grant Permission

Review the consent screen and click **Next** to continue.

![Outlook — Step 4](<lib/Outlook\_OAuth\_04.png>)

Figure 5: Microsoft verification screen asking the user to confirm the sign‑in to the MSA Tools app.

Click **Accept** to grant the required permissions.

![Outlook — Step 4 Consent](<lib/Outlook\_OAuth\_04\_Consent.png>)

Figure 6: Microsoft consent screen requesting permission for MSA Tools to access profile and calendar data.

You should now see this window, indicating that the sign-in process has been completed:

![Outlook — Step 4 Completed](<lib/Outlook\_OAuth\_04\_Completed.png>)

Figure 7: Microsoft confirmation screen indicating that the sign‑in to MSA Tools has been successfully completed.

Once the authentication procedure is complete, you will be able to utilize the calendar synchronization features within *Meeting Schedule Assistant*.

## Step 5— Security Notification Email

After completing authorisation, Outlook may send you a security notification email confirming the activity. This is normal and requires no action.

![Outlook — Step 5](<lib/Outlook\_OAuth\_05.png>)

Figure 8: Example of a Microsoft security notification email confirming that MSA Tools has been granted access to your account.

## Calendar List

Only calendars that you own (can write to) will be shown in the calendar list. From now on you should not need to authenticate. The rest of the options are all explained in the [Outlook Calendar](<msa-options-calendars-outlook>) help topic.

![Outlook — Calendars List](<lib/Outlook\_OAuth\_CalendarsList.png>)

Figure 9: Calendar Options window displaying the list of available Outlook calendars after authorisation.

## Revoking Access

Click **Sign out** to revoke authorisation at any time. You will need to repeat the authorisation process if you want to reconnect later.

## Navigation

* Back to: [Outlook Calendar](<msa-options-calendars-outlook>)
