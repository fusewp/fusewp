=== FuseWP ===
Tags: user sync, user roles, automation, mailchimp, constant contact, campaign monitor, memberpress, woocommerce memberships, activecampaign, WooCommerce Subscriptions
Requires at least: 6.9
Requires PHP: 8.1
Tested up to: 7.2
Stable tag: 2.1.28.0
License: GPL-2.0+

Sync WordPress users with your email marketing software

== Description ==

[FuseWP](https://fusewp.com/) lets you sync WordPress users and profile updates with your email marketing software.

== Frequently Asked Questions ==

Please visit the [plugin page](https://fusewp.com/) with any questions.

== Changelog ==

= 2.1.28.0 =
* Fixed: activating FuseWP from WP-CLI, as some hosts' installers do, now creates its database tables straight away instead of waiting for an admin to open wp-admin.
* Fixed: HubSpot no longer creates a second contact when a user changes their email address.
* Security: when a user changes their email to an address that's already another contact in the connected CRM or email platform, a later email change no longer moves that contact to the user's new address. This now covers every integration that updates contacts on an email change. Sites can turn email-change updates off with the fusewp_sync_update_contact_on_email_change filter.
* Fixed: a GetResponse email change updated the contact under the old address and moved it to the rule's list, instead of syncing the new address. GetResponse can't change a contact's email, so the new address is now synced as its own contact.
* Fixed: a user who changed their email twice before the sync queue ran could end up as two contacts, when the first change's sync was waiting for a retry.
* Fixed: the "bulk sync completed" notice never showed when the last record of a bulk sync failed.
* Fixed: ActiveCampaign sync no longer fails on an email change when the old address isn't in ActiveCampaign yet.
* Fixed: FluentCRM, MailPoet, Omnisend and Engage now move the existing contact to a user's new email address instead of creating a second contact. The move is skipped while a confirmation email is due for the new address (FuseWP's FluentCRM double opt-in, or MailPoet's sign-up confirmation), and MailPoet keeps its own WordPress users' subscribers up to date itself.
* Fixed: unsubscribing someone who isn't in MailPoet no longer stops the sync with an error.
* Fixed: Zoho CRM's own workflow rules now run for synced records in the free version, and FuseWP keeps using the right Zoho API address after Zoho renews its access token.
* Fixed: users synced to an "Any Roles" destination are no longer removed straight after their role changes.
* Fixed: unsubscribing someone who isn't in FluentCRM no longer stops the sync with an error.
* Fixed: when a CRM or email platform can't be reached during an email change or sync, FuseWP no longer creates a second contact (HighLevel, Keap, Zoho CRM, MailerLite, Encharge, Copper, EmailOctopus, Klaviyo, GetResponse, BirdSend, AWeber and Bento). The sync is retried instead.
* Fixed: Brevo and Campaign Monitor no longer fail on an email change for someone who was never synced, and Klaviyo checks the new address before creating a profile.
* Fixed: after an email change, a later AWeber sync for the old address can no longer update the moved subscriber.
* Fixed: removing someone from a list or tag no longer reports a failure when there's nothing to remove, such as no tags set or the person isn't in the CRM.
* Fixed: removing a contact from a Constant Contact list sent the contact in the wrong format, and ConvertKit tag removals that failed were reported as done.
* Fixed: Omnisend, Beehiiv and Sender no longer create a second contact when the platform can't be reached during a sync.
* Fixed: removing someone who isn't in ActiveCampaign, HubSpot, Campaign Monitor, Brevo, EmailOctopus, Encharge or Sender no longer reports a failure.
* Fixed: someone who joined and then left a list before FuseWP's background sync ran could stay subscribed. The newest change now wins.
* Fixed: losing a user role, or switching between two roles, no longer removes someone from a list another of their roles also syncs to.
* Fixed: a membership plugin that saves the profile and then swaps the user's role (eg. MemberPress) could leave them on the old role's list.
* Fixed: Gravity Forms bulk sync now adds paid entries to "After Form Submission" lists and refunded entries to "After Payment Refund" lists.
* Fixed: Forminator no longer syncs spam entries, saved drafts or abandoned partial entries.
* Fixed: the Forminator "Entry ID" field was always empty.
* Fixed: Forminator forms using Stripe Checkout now sync once the payment goes through, not when the form is submitted, so abandoned and failed payments are no longer synced.
* Improved: a Gravity Forms refund takes the person off the rule's "After Successful Payment" lists.
* Fixed: removing a MailerLite subscriber who isn't in the group counted as a failure.
* Fixed: removing a contact who isn't in the Google Sheet counted as a failure.
* Fixed: removing a Sendy subscriber who isn't on the list counted as a failure.
* Fixed: when ActiveCampaign, Constant Contact, Copper, HighLevel, HubSpot, Keap, Mailchimp, Zoho Campaigns or Zoho CRM returned an unexpected response, the sync could stop with a PHP error instead of logging what went wrong.
* Fixed: Drip sync errors were logged without the platform's message.
* Fixed: after a person's data is erased (Tools » Erase Personal Data), "Existing Contacts" no longer syncs them again without a new tick.
* Fixed: a sync rule pointing at an integration that is no longer set up could stop the sync with a PHP error; it's now skipped.
* Fixed: form submissions could be processed more than once in the same request.
* Fixed: clicking Bulk Sync again while a large rule was still queueing started a second run, and Cancel didn't stop a run that was still queueing.
* Fixed: a Google Sheets rule with no sheet chosen now writes to the spreadsheet's first sheet.
* Fixed: an integration's lists and fields now refresh when it's connected, disconnected or its settings are saved, so sync rules don't offer an old account's lists.
* Fixed: Zoho Campaigns connection errors now show Zoho's error code.
* Improved: faster sync queue processing on sites with many scheduled jobs.
* Fixed: Beehiiv and Encharge settings text can now be translated.
* Improved: the sync log notes when a sync rule removes contacts from a list that no longer exists.
* Fixed: on sites with a persistent object cache, "Remove Data on Uninstall" could leave each sync rule's bulk sync record cached.
* Improved: "Remove Data on Uninstall" now also removes FuseWP's scheduled tasks, cached data and the opt-in tick saved on orders, donations and bookings.
* Fixed: PHP warnings logged on every sync to Zoho CRM, HubSpot, Keap, HighLevel, Groundhogg and Ortto in the free version, to Salesforce when a rule has no topics, and to Kit, Flodesk and Copper when a rule maps no first or last name.
* Fixed: Ortto logged PHP warnings and sent a request it didn't need after every sync when a rule had no organization.
* Fixed: when AWeber, BirdSend, Constant Contact, HighLevel, HubSpot, Keap, Zoho CRM or Zoho Campaigns renewed its access token and the answer had no new token, FuseWP saved an empty token. It now counts as a failed renewal.
* Fixed: removing a contact from a Google Sheet with more than 26 columns cleared the wrong range.
* Fixed: PHP 8.5 and 8.6 deprecation notices.
* Tweak: updated Select2 to 4.2.0 and fixed jQuery Migrate warnings on FuseWP's admin screens.

= 2.1.27.2 =
* Added more datacenters support to Zoho.
* Improvements: Integration connection checks and safer bulk sync 
* Fixed: Stop Kit sync from re-sending confirmation emails to unsubscribed contacts
* Security: Connecting or disconnecting an integration, and clearing its cache, now requires the Manage Options capability.
* Security: Licence activation, deactivation and key changes, and the Constant Contact Custom App disconnect, now require the Manage Options capability.
* Security: Mailchimp data center, Zoho Campaigns location and Zoho CRM API domain are now validated so requests and tokens can't be sent to another host.
* Security: On multisite, Sendy and ActiveCampaign API URLs can no longer point at internal addresses.
* Security: Email addresses are now URL-encoded when sent to a provider, and contact lookups only use a contact whose email matches exactly.
* Security: Opt-in consent is now tied to the email address it was given for.
* Security: A logged-in user's opt-in consent no longer covers a different address typed into a form.
* Security: A checkout opt-in tick only counts once the order, donation or booking is paid.
* Security: The newsletter opt-in privacy export only lists the requester's own address.
* Security: Groundhogg no longer moves unsubscribed, spam, bounced or blocked contacts back to subscribed.
* Security: Mailchimp with "Sync Double Optin" on no longer skips the confirmation of a pending subscriber.
* Security: Google Sheets values that start like a formula (=, +, -, @) are stored as text, and spreadsheet IDs are URL-encoded.
* Security: Salesforce pagination only follows relative URLs, so the access token is never sent to another host.
* Security: Escaped the API key and secret fields, list names, destination labels, client names and account names shown in the admin.
* Security: Update replies from the licence server can no longer create PHP objects, and the licence renew link is escaped.
* Fixed: A customer's other, still unpaid order no longer removes them from their Completed list.
* Fixed: GiveWP donor fields (company, donation count, total donated) are now read from the donation's own donor.
* Fixed: A fatal error when opening a Salesforce, Google Sheets or Constant Contact connect link before saving the app credentials.
* Fixed: Integration settings forms printed their security nonce twice.
* Fixed: A fatal error on the Campaign Monitor settings page when the API returned an unexpected reply.
* Thanks to Nathan Cross (CyberBadger) for responsibly disclosing these issues.

= 2.1.27.1 =
* Updated Salesforce API to version 68.0
* Security: Added a nonce and capability check to the review-notice dismissal handler.
* Security: Only administrators can now dismiss FuseWP admin notices.
* Security: A failed license-upgrade request no longer cancels an admin's pending upgrade token.
* Security: Hardened WS Form bulk sync so stored submission data can no longer create PHP objects.
* Fixed a fatal error when the license upgrader received array input.
* Thanks to Nathan Cross (CyberBadger) for responsibly disclosing these issues.

= 2.1.27.0 =
* Added Opt-in checkbox: only sync contacts who consented.
* Added User Registration plugin integration
* Added UsersWP plugin integration.
* Updated HubSpot API version to 2026-09.
* SliceWP sync: skip affiliate saves that don't change the status.
* WP Travel Engine sync: fix the booking events' fatal error and syncs with no email.

= 2.1.26.1 =
* Fixed bulk-sync not working for woosub if HPOS is enabled.
* Fixed:  Uncaught TypeError: array_map(): Argument #2 ($array) must be of type array.
* Added fusewp_sync_email_address filter in Formidable Forms sync.
* Added filter: fusewp_sync_email_address.
* Clear bulk-sync cache when the sync queue is deleted.

= 2.1.26.0 =
* Added [Copper CRM integration](https://fusewp.com/article/connect-wordpress-to-copper-crm/?ref=changelog).
* Fixed bulk-sync bug in MemberPress not correctly syncing trial/active subs.
* Fixed bulk-sync bug in MemberPress not correctly syncing expiration date.
* Removed "Enable Other Sync on Profile Update" setting.
* Added fusewp_remove_unsubscribe_sync_jobs_with_resubscribe_action filter.
* Fixed EmailOctopus sync bug due to empty tag/fields data.
* Improved beehiiv api class to respect rate limit headers.

= 2.1.25.3 =
* Updated klaviyo API version to 2026-04-15
* Fixed MemberPress bug that syncs active members as having inactive membership.

= 2.1.25.2 =
* Fixed CSRF vulnerability in toggle_sync_status AJAX handler.
* Fixed: Warning: Attempt to read property "roles" on bool.
* Fixed: Fatal error: Uncaught TypeError: Illegal offset type.
* Fixed bug where custom field mapping data can be missing.
* Improvement: sync retry now after one hour, not after a minute.

= 2.1.25.1 =
* Improved admin UI for WP 7
* Fixed bug with Salesforce connection.

= 2.1.25.0 =
* Added [SendPulse integration](https://fusewp.com/article/connect-wordpress-to-sendpulse/?ref=changelog).
* Added [Mailercloud integration](https://fusewp.com/article/connect-wordpress-to-mailercloud/?ref=changelog).
* Added [Bento integration](https://fusewp.com/article/connect-wordpress-to-bento/?ref=changelog).
* Added [Engage.so integration](https://fusewp.com/article/connect-wordpress-to-engage/?ref=changelog).
* Added [Birdsend integration](https://fusewp.com/article/connect-wordpress-to-birdsend/?ref=changelog).
* Improved reliability of sync by adding better support for delayed sync.
* Fixed PHP fatal errors when integrated plugin becomes inactive.

= 2.1.24.2 =
* Added a 1-second throttle to sender.net api during bulk-sync.
* Added list as a segmentation option to GetResponse integration.
* Added fusewp_beehiiv_is_unsubscribe_user filter.
* Fixed bug where dayOfCycle is missing in GetResponse subscribe params.
* Fixed bug where Flodesk integration didn’t return all segments.
* Fixed bug where sender.net only returned 10 groups.

= 2.1.24.1 =
* Added a mechanism for retrying jobs on failure.
* Increased beehiiv api timeout to 60secs.
* Added a second throttle to beehiiv api during bulksync.
* Fixed bug with html entities present in MemberPress plan names.

= 2.1.24.0 =
* Upgraded HubSpot integration fully to v3 API.
* Fixed bug where Kit attempted to add tag to subscriber without an email.
* Fixed HubSpot cache clearing bug.
* Performance improvements to reduce memory usage.

= 2.1.23.1 =
* Fixed CSRF issue when saving sync rule.
* Improved user sync caching.
* Added fusewp_woocommerce_should_process_sync filter.

= 2.1.23.0 =
* Added [SureForms integration](https://fusewp.com/article/sync-sureforms-email-marketing/?ref=changelog).
* Added [WS Form integration](https://fusewp.com/article/sync-wsform-email-marketing/?ref=changelog).
* Added [FluentCommunity integration](https://fusewp.com/article/sync-fluentcommunity-email-marketing/?ref=changelog).
* Added [AffiliateWP integration](https://fusewp.com/article/sync-affiliatewp-email-marketing/?ref=changelog).
* Added [SliceWP integration](https://fusewp.com/article/sync-slicewp-email-marketing/?ref=changelog).
* Added fusewp_sync_mailchimp_api_key filter.
* Fixed token refresh not working for Zoho for non-US accounts.

= 2.1.22.0 =
* Added [Ninja Forms integration](https://fusewp.com/article/sync-ninja-forms-email-marketing/?ref=prochangelog).
* Added [Formidable Forms integration](https://fusewp.com/article/sync-formidable-forms-email-marketing/?ref=prochangelog).
* Added [Everest Forms integration](https://fusewp.com/article/sync-everest-forms-email-marketing/?ref=prochangelog).
* Added [Sensei LMS integration](https://fusewp.com/article/sync-sensei-lms-email-marketing/?ref=prochangelog).
* Added [Masterstudy LMS integration](https://fusewp.com/article/sync-masterstudy-lms-email-marketing/?ref=prochangelog).

= 2.1.21.0 =
* Added [WP Travel Engine integration](https://fusewp.com/article/sync-wp-travel-engine-email-marketing/?ref=prochangelog).
* Added [Fluent Forms integration](https://fusewp.com/article/sync-fluent-forms-email-marketing/?ref=prochangelog).
* Added [Forminator integration](https://fusewp.com/article/sync-forminator-email-marketing/?ref=prochangelog).
* Added [Sender.net integration](https://fusewp.com/article/connect-wordpress-to-sender/?ref=prochangelog).
* Added [Groundhogg integration](https://fusewp.com/article/connect-wordpress-to-groundhogg/?ref=prochangelog).
* Fixed bug with EDD user registration due to sync.

= 2.1.20.0 =
* Added [Contact forms 7 integration](https://fusewp.com/article/sync-contact-form-7-email-marketing/?ref=prochangelog).
* Added [Academy LMS integration](https://fusewp.com/article/sync-academy-lms-email-marketing/?ref=prochangelog).
* Added [Paid Member Subscriptions integration](https://fusewp.com/article/sync-paid-member-subscriptions-email-marketing/?ref=prochangelog).
* Added [Profile Builder Integration](https://fusewp.com/article/connect-profile-builder-email-marketing-software/?ref=prochangelog).
* Added [Ortto integration](https://fusewp.com/article/connect-wordpress-to-ortto/?ref=prochangelog).
* Added [Mailpoet integration](https://fusewp.com/article/connect-wordpress-to-mailpoet/?ref=prochangelog).
* Fixed bug where sync for plugin integrations didn't work.
* Optimized queue popping query so over-attempted jobs don't stop the queue.
* Skip Klaviyo phone number if of invalid format.
* Fixed sync failure due to empty Klaviyo address field data.
* Fixed search not working correctly on the Sync Log page.
* Added fusewp_bulk_sync_cache_enabled filter to disable bulk-sync cache.

= 2.1.19.0 =
* Added [GiveWP integration](https://fusewp.com/article/sync-givewp-email-marketing/?ref=prochangelog).
* Added [Salesforce integration](https://fusewp.com/article/connect-wordpress-with-salesforce/?ref=prochangelog).
* Added [beehiiv integration](https://fusewp.com/article/connect-wordpress-to-beehiiv/?ref=prochangelog).
* Added product_attributes to WooCommerce mappable data.
* Added logging of failed queue jobs.
* Added filter flag to enable adding Klaviyo profile to Lists without explicit consent.
* Fixed: Function _load_textdomain_just_in_time was called incorrectly.
* Fixed bug in IP address detection.

= 2.1.18.0 =
* Added [Google Sheets integration](https://fusewp.com/article/connect-wordpress-with-google-sheets/?ref=prochangelog).
* Added [Encharge integration](https://fusewp.com/article/connect-wordpress-to-encharge/?ref=prochangelog).
* Added WPForo integration.
* Added payment subscription syncing support for WPForms.
* Added search to sync log page.
* Increased lifespan of AWeber caches.
* Increase ActiveCampaign tag fetching limit to 1k.

= 2.1.17.1 =
* Added support for Klaviyo custom property field mapping via code.
* Fixed bug with Flodesk during bulk-sync due to invalid IP.
* Fixed bug where Brevo might not correctly add users to list.
* Fixed DB error.
* Improved MemberPress bulk-syncing.

= 2.1.17.0 =
* Added [Keap integration](https://fusewp.com/article/connect-wordpress-to-keap/?ref=prochangelog).
* Added [Zoho Campaigns integration](https://fusewp.com/article/connect-wordpress-to-zoho-campaigns/?ref=prochangelog).

= 2.1.16.1 =
* Added tool for cleaning up bulk sync queued jobs.
* Improved caching of HubSpot API data to avoid rate limiting.
* Fixed bug with incorrect insertion of ob_start().

= 2.1.16.0 =
* Added [Tutor LMS integration](https://fusewp.com/article/sync-tutor-lms-email-marketing/?ref=prochangelog).
* Added [FluentCRM integration](https://fusewp.com/article/connect-wordpress-to-fluentcrm/?ref=prochangelog).
* Improve queue system to prevent unsubscription and resubscription loop.

= 2.1.15.0 =
* Added [WPForms integration](https://fusewp.com/article/sync-wpforms-email-marketing/?ref=prochangelog).
* Added Queue system for processing sync actions.
* Improve bulk-syncing by showing processing status and skipping processed records.
* Added coupon ID and code to MemberPress field mapping data.
* Added fusewp_should_process_sync_immediately filter.
* Enhancement: Add data as custom properties in Klaviyo without a mapped corresponding field.
* Fixed a bug where the Gravity Form Leead Email Address field was showing for other integrations.
* Fixed bug where empty field value didn't update in HubSpot.
* Fixed bug with fusewpEmail included in sync payload.
* Remove deprecated jQuery codes.

= 2.1.14.0 =
* Added [Gravity Forms integration](https://fusewp.com/article/sync-gravity-forms-email-marketing/?ref=prochangelog).
* Added [GetResponse integration](https://fusewp.com/article/connect-wordpress-to-getresponse/?ref=prochangelog).
* Added [Mailjet integration](https://fusewp.com/article/connect-wordpress-to-mailjet/?ref=prochangelog).
* Added tag as segmentation support to Mailchimp integration.
* Fixed bug where some CRM integrations didn't fetch all lists, tags, and custom fields.
* Fixed N+1 DB query issue by introducing Source Item row to Sync rule page.
* Fixed bug where Mailchimp integration can empty out subscriber tags.
* Added caching to the AWeber email list and custom field methods.
* Reduced Bulksync cron schedule from 5 to 1mins.

= 2.1.13.0 =
* Added [EmailOctopus integration](https://fusewp.com/article/connect-wordpress-to-emailoctopus/?ref=prochangelog).
* Added [Drip integration](https://fusewp.com/article/connect-wordpress-to-drip/?ref=prochangelog).
* Added [Omnisend integration](https://fusewp.com/article/connect-wordpress-to-omnisend/?ref=prochangelog).

= 2.1.12.0 =
* Added [Zoho CRM integration](https://fusewp.com/article/connect-wordpress-to-zoho-crm/?ref=prochangelog).
* Added [Easy Digital Downloads integration](https://fusewp.com/article/sync-easy-digital-downloads-email-marketing/?ref=prochangelog).
* Added WooCommerce product IDs and names to field mapping data.
* Added context to error logs.
* Fixed bug where bulk-sync processed items from newest to oldest instead of the opposite.

= 2.1.11.0 =
* Added [MailerLite integration](https://fusewp.com/article/connect-wordpress-to-mailerlite/?ref=prochangelog).
* Added [HighLevel integration](https://fusewp.com/article/connect-wordpress-to-highlevel/?ref=prochangelog).
* Enhancement: Sync actions are now executed on PHP shutdown.
* Added filter to sync roles of users.
* Fixed bulk sync bug with ANY rule in MemberPress.

= 2.1.10.1 =
* Fixed bug where Hubspot fails to add contacts to lists.

= 2.1.10.0 =
* Added more WooComerce Order data for field mapping.
* Added subscription data from WooCommerce Subscriptions for field mapping.
* Added membership data from WooCommerce Memberships for field mapping.
* Added extra subscription and transaction data from MemberPress for field mapping.
* Added subscription data from ProfilePress for field mapping.
* Added membership data from Paid Memberships Pro for field mapping.
* Added course/group data from LearnDash for field mapping.
* Added course/membership data from LifterLMS for field mapping.
* Added Corporate Account Type from MemberPress for field mapping
* Added WooCommerce guest checkout sync support.
* Fixed bug where ANY level rule didn’t work for Paid Memberships Pro sync.
* Fixed bug where Klaviyo only returned 10 lists.
* Fixed bug where multi select field was not clearing in Campaign Monitor Sync.
* Added setting to enable/disable external sync on profile update.
* Added filter to bulk sync record limit.
* Ensure Klaviyo adds users to the correct list even if they already exist as profiles.
* Fixed bug with sync causing issues when users are added from wp-admin.
* Fixed PHP Warning: Attempt to read property "ID" on bool.

= 2.1.9.0 =
* Added [WooCommerce Sync](https://fusewp.com/article/sync-woocommerce-email-marketing/?ref=prochangelog).
* Added [Klaviyo integration](https://fusewp.com/article/connect-wordpress-to-klaviyo/?ref=prochangelog).
* Added [Flodesk integration](https://fusewp.com/article/connect-wordpress-to-flodesk/?ref=prochangelog).
* Use tagging for segmentation in ConvertKit.
* Declared HPOS support for WooCommerce.
* Added ANY source rule support for bulk sync.
* Fixed a couple of PHP Warnings.

= 2.1.8.1 =
* Fixed PHP fatal error on user role sync.

= 2.1.8.0 =
* Added [ConvertKit integration](https://fusewp.com/article/connect-wordpress-to-convertkit/?ref=prochangelog).
* Added [ACF integration](https://fusewp.com/article/advanced-custom-fields/?ref=prochangelog).
* Added "ANY" criteria to supported sources.
* Added sync support when user role changes.
* Added bulk action to delete all logs.
* Added user and integration sync on profile update.
* Added Memberpress ReadyLaunch support.
* Added rate limiting to CC custom app to avoid constant token refresh requests.
* Fixed bug with MemberPress checkboxes field not syncing.
* Fixed bug with CC custom app not correctly refreshing token.


= 2.1.7.0 =
* Added [HubSpot integration](https://fusewp.com/article/connect-wordpress-to-hubspot/?ref=prochangelog).
* Added [ProfilePress integration](https://fusewp.com/article/sync-profilepress-email-marketing/?ref=prochangelog).
* Added [Restrict Content Pro integration](https://fusewp.com/article/sync-restrict-content-pro-email-marketing/?ref=prochangelog).

= 2.1.6.0 =
* Added Bulk-sync feature for syncing historical/existing records.

= 2.1.5.0 =
* Added [LifterLMS integration](https://fusewp.com/article/sync-lifterlms-email-marketing/?ref=prochangelog).
* Added [Sendy integration](https://fusewp.com/article/connect-wordpress-to-sendy/?ref=prochangelog).
* Added [Constant Contact - Custom App](https://fusewp.com/article/connect-wordpress-to-constant-contact/?ref=prochangelog#Connecting_Constant_Contact_via_Custom_App) integration.
* Sync support for Ultimate Member.
* Fixed bug with AWeber not updating a subscriber that exists.
* Fixed memory issue on user sync table display.

= 2.1.4.0 =
* Added [Paid Memberships Pro integration](https://fusewp.com/article/sync-paid-memberships-pro-email-marketing/?ref=prochangelog).
* Added [AWeber integration](https://fusewp.com/article/connect-wordpress-to-aweber/?ref=prochangelog).
* Fixed bug where contacts might be unsubscribed when they should be subscribed.
* Fixed bug where ActiveCampaign jobTitle value could be Array.

= 2.1.3.0 =
* Added [LearnDash integration](https://fusewp.com/article/sync-learndash-email-marketing/?ref=prochangelog)
* Added [Brevo (Sendinblue integration)](https://fusewp.com/article/connect-wordpress-to-brevo/?ref=prochangelog)
* Add support for syncing MemberPress profile updates.
* Added support for syncing WooCommerce My Account user updates.
* Added support for mapping WooCommerce checkout fields during sync setup.
* Fixed fatal error in MemberPress sync integration.

= 2.1.2.0 =
* Added [WooCommerce Subscriptions integration](https://fusewp.com/article/sync-woocommerce-subscriptions-email-marketing/?ref=prochangelog)
* Added [ActiveCampaign integration](https://fusewp.com/article/connect-wordpress-to-activecampaign/?ref=prochangelog)
* Fixed bug where an empty error could be logged.

= 2.1.1.0 =
* Added [MemberPress integration](https://fusewp.com/article/sync-memberpress-email-marketing/?ref=prochangelog)
* Added [Campaign Monitor integration](https://fusewp.com/article/connect-wordpress-to-campaign-monitor/?ref=prochangelog)
* Added "any roles" support to user role sync.
* Fixed bug where mailchimp subscription fails on empty merge fields.
* PHP 8 improvements.
* Fixed bug where disabled sync rules might still be triggered.
* Fixed bug where integration select-dropdown included unconnected integrations.
* Fixed bug where Add new sync rule page left the menu inactive.

= 2.1.0.0 =
* The genesis
