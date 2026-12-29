# Ole Mis Bolos Privacy Policy

**Last updated: December 18, 2026**

Batidoro Apps (hereinafter, the “Controller”), with its registered address at Avda. Comuneros 21, Salamanca, Spain, and contact email address batidoro@gmail.com, is the controller of the personal data collected through the Ole Mis Bolos mobile application (hereinafter, the “Application”), available free of charge on Google Play (with an optional in-app annual subscription).

## 1. Data We Collect and Permissions

To provide its core gig-management and cloud-synchronization features, the Application processes the following categories of data and permissions:

- **Google Account and authentication (Firebase Authentication):** The Application requires you to sign in with your Google Account. We receive your user identifier (UID), display name, and email address to authenticate your access, identify the owner or collaborators of a calendar, and record authorship in the change history.
- **Cloud database for calendars, gigs, band line-ups, and Cache (Cloud Firestore):** We store shared calendars, gig records (town, province, optional venue or location, date status, times, notes, band line-up, and personnel assigned to each gig — name, role, and optional UID —, optional identifier of the linked Google Calendar event, and booking manager details such as name, telephone number, and optional email address), band line-up templates (“Main Template” and optional variants under Band Line-ups), and the change audit log in the cloud. The Cache section (fees in euros per gig) is stored in Cloud Firestore under access controls restricted exclusively to the Calendar Owner: neither read-only collaborators nor Google Calendar or Microsoft Outlook ever receive these amounts.
- **Subscription and purchases (Google Play Billing):** Through Google Play, the Application checks the status of your annual Pro subscription or free trial (purchase history and renewal status), as well as any trial or courtesy licences in Cloud Firestore linked to your UID. Batidoro Apps does not receive or store your card details or payment-method information.
- **Optional integration with Google Calendar and Microsoft Outlook:** If you choose to link, import, or synchronize an external calendar, the Application accesses events in the selected calendar through the official Google Calendar API or Microsoft Graph API (delegated OAuth 2.0 PKCE permissions `User.Read`, `Calendars.ReadWrite`, and `offline_access`). This is solely to display your connected account and to read, import, or synchronize the gigs you request, including their band line-up and the personnel assigned to each gig (excluding salary data and any financial amounts in Cache). For Microsoft Outlook, session tokens and the email address of the linked account are stored in encrypted form locally on your device (Android Keystore) and are never shared with third parties.
- **Device contacts (optional `READ_CONTACTS` permission):** Only if you enable address-book suggestions does the Application access your phone contacts locally to autocomplete the manager’s name, telephone number, and email address. We do not upload or synchronize your full address book to external servers; only the details you choose to add manually are saved in a record.
- **Location search and external actions (Phone, Email, WhatsApp, and Google Maps):** The Application does not request the device’s location permission or access your calls or messages in the background. If you request a search for a hamlet or small town, the text you enter is queried through the mapping/geocoding service to suggest the province. When you tap the call, email, WhatsApp, or Google Maps route buttons, the corresponding external application on your device opens with the details from the selected record.
- **Local preferences and customization:** Your customized band name, predefined WhatsApp template, colour palette, dark mode setting, and selected header image are stored locally on your device.

## 2. Purposes and Legal Bases for Processing

In accordance with the General Data Protection Regulation (GDPR), we process data for the following purposes:

- **Providing the requested service:** Managing your gig calendar, Band Line-up templates, personnel assigned to each gig, and the Owner’s private Cache in Cloud Firestore in real time across devices or with authorized collaborators (who are restricted to read-only access and cannot access private amounts); verifying your Pro subscription; and, if you enable the feature, synchronizing gigs and their assigned personnel with Google Calendar or Microsoft Outlook. The legal basis is the performance of a contract / provision of the service and your explicit authorization through Google or Microsoft OAuth consent.
- **Address-book autocomplete:** Enabling autocomplete from your contacts only when you have expressly consented by granting the optional Contacts permission through the Android system. You may revoke this permission at any time in your device settings.
- **Security and data integrity:** Ensuring security, user-based access control, and the integrity of cloud data. The legal basis is our legitimate interest and compliance with security measures.

## 3. Third-Party Services and Data Processors

The Application is distributed through and integrates with third-party services required for its operation. Each service is subject to its own terms and privacy policies:

- **Google LLC (Google Play Store, Google Play Billing, Google Play Services, Google Sign-In, Firebase Authentication, Cloud Firestore, Google Calendar API, and Android mapping/geocoding services):** Used for distribution, subscription and free-trial management, user authentication, the synchronized cloud database (gigs, Band Line-ups, and private Cache), and optional event synchronization with Google Calendar or route planning.
- **Microsoft Corporation (Microsoft Entra ID and Microsoft Graph API):** Used only if you choose to link a Microsoft Outlook / Microsoft 365 calendar through OAuth 2.0 PKCE authentication, to identify the connected account (`User.Read`), maintain the session (`offline_access`), and read, create, or synchronize your calendars and gigs (`Calendars.ReadWrite`).
- **WhatsApp and the device’s phone and email applications:** Used only when you choose to start a conversation, phone call, or email from a gig record.

The Application’s use and transfer of information received from Google APIs comply with the Google API Services User Data Policy, including its Limited Use requirements.

## 4. Data Retention and Deletion

Your calendar data, gig records, Band Line-up templates, private Cache records, and change history remain stored in Cloud Firestore for as long as your account remains active and you do not delete them.

- **Direct control from the Application:** You may delete gig records, Band Line-up templates, or Cache records; clear the change history; revoke collaborators’ access; unlink Google Calendar; disconnect your Microsoft Outlook account (which deletes the tokens stored locally); or sign out at any time from within the Application.
- **Revoking permissions and deleting access through Google or Microsoft:** You may revoke the Application’s access to Google and Google Calendar at any time in your Google Account security settings; revoke Microsoft Outlook access through the apps and privacy dashboard of your Microsoft account (`account.microsoft.com/privacy`); and revoke the Contacts permission in Android settings.
- **Requesting complete deletion:** If you wish to request the permanent deletion of your account and all associated data in Firebase Authentication and Cloud Firestore, email batidoro@gmail.com and provide the email address associated with your Google Account and the UID displayed in the Application.

## 5. Your Rights (GDPR)

As a user, you may exercise your rights of access, rectification, erasure, objection, restriction of processing, and data portability by emailing batidoro@gmail.com. You also have the right to lodge a complaint with the Spanish Data Protection Agency (Agencia Española de Protección de Datos, AEPD) if you believe that the processing of your data does not comply with applicable regulations.

## 6. Changes to This Policy

Batidoro Apps may update this Privacy Policy to reflect legislative developments or functional changes to the Application. The current version will always be available through the public link provided on the Google Play listing and within the Application.
