# Authorisation

To use the **Google Calendar** feature, you’ll need a valid **Google Account**. Meeting Schedule Assistant must be authorised to access your calendars, and this process normally only needs to be completed once.

⚠️ **Internet access required:**\
If you use a software firewall, you may see prompts asking whether to allow the application to connect to the internet. Choose **Allow** when prompted.

Google Calendar synchronisation uses a one‑time **OAuth2** sign‑in process. Once authorised, Meeting Schedule Assistant can create and update events in your Google Calendars.

## **Step 1 — Begin Authorisation**

Press the **Authorise** button to start the process.

![Meeting Schedule Assistant Calendar Options window displaying the Google tab. The Authorise button is highlighted, ready to begin the Google Calendar authorisation process.](<lib/Google\_OAuth\_01.png>)

*Figure 183. Google tab showing the Authorise button.*

## **Step 2 — Choose an Account**

Your browser opens the Google sign‑in page.

Select the account you want to use for calendar synchronisation.

![Google sign‑in page displaying a list of available accounts. One account, “Paul Atreides (paul.atreides@gmail.com)](<lib/Google\_OAuth\_02.png>)

**Figure 184. Google sign‑in page.**

## **Step 3 — Grant Permission**

Google displays a consent screen requesting access for *Public Talks and Meeting Schedule Assistant Calendar Interface*.

Review the information carefully, then click **Allow** to continue.

![Google Calendar — Step 2](<lib/Google\_OAuth\_03.png>)

**Figure 185. Google consent screen.**

## **Step 4 — Security Notification Email**

After authorising access, Google sends a confirmation email to your account.

This message simply informs you that *Public Talks and Meeting Schedule Assistant Calendar Interface* has been granted access.

If you did not initiate the process, click **Check activity** to review and secure your account.

![Google Calendar — Step 4](<lib/Google\_OAuth\_04.png>)

*Figure 186. Google security notification email.*

## **Step 5 — Confirmation**

Once authorisation is complete, *Meeting Schedule Assistant* displays a confirmation message.

This indicates that you are now connected and have access to your Google Calendar list.

You can safely close the Google redirection page in your browser.

![Meeting Schedule Assistant dialog box displaying the message “You are now authorised and have access to the calendar list. You can now close down the Google redirection page in the browser.”](<lib/Google\_OAuth\_05.png>)

*Figure 187. Authorisation confirmation message.*

## **Calendar List**

After authorisation, *Meeting Schedule Assistant* displays your available calendars.

Only calendars that you own (and can write to) appear in this list.

Select the calendar you want to use for synchronisation.

![Screenshot of the Calendar Options window with the Google tab selected. The “Calendar to use” list shows several calendar options, including Anno Domini, Imperial Calendar, Stardate, and Galactic Standard, with Galactic Standard highlighted. The Sign Out button indicates that authorisation is complete.](<lib/Google\_OAuth\_CalendarList.png>)

*Figure 188. Google calendar list.*

## **Revoking Access**

To revoke authorisation at any time, press **CTRL + R** or click **Revoke** in the Calendar Options window.

You’ll need internet access; the process removes access from your Google Account and resets the calendar list.

![Google Calendar — Revoke Access](<lib/Google\_OAuth\_Revoke.png>)

*Figure 189. Google access revoked message.*

For additional guidance, you can visit Google’s support page:

[Share some access to your Google Account data with apps from other developers](<https://support.google.com/accounts/answer/14012355> "target=\"\_blank\"")

(opens Google Support)

## Related Topics

* [Outlook Authorisation](<msa-calendars-outlook-auth>)

## Navigation

* Parent topic: [Google Calendar](<msa-options-calendars-google>)