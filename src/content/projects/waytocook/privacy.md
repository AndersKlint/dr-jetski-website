# WayToCook Privacy Policy

## Who is responsible

WayToCook is provided by **Anders Klint Consulting AB** under the studio name **Dr. Jetski Studios**. Anders Klint Consulting AB is the controller responsible for the personal data processing described in this policy.

For privacy questions or requests, contact [contact@drjetski.com](mailto:contact@drjetski.com). For app support, contact [support@drjetski.com](mailto:support@drjetski.com).

This policy covers the WayToCook Android app, hosted recipe generation and translation, voluntary AI-output reports, Google Play subscriptions, rewarded ads, and optional crash reporting.

## Data deletion requests

To request deletion of data associated with WayToCook, email [contact@drjetski.com](mailto:contact@drjetski.com) with the subject **WayToCook data deletion request**. State whether your request concerns anonymous online usage, AI-output reports, a Google Play subscription, crash reports, support correspondence, or all applicable data.

WayToCook does not use app accounts or know the email address associated with your Google Play account. We may need proportionate information to locate relevant anonymous or purchase-related records and verify the request. Do not send passwords, authentication credentials, purchase tokens, or private keys by email. If we cannot reliably connect records to you, we may be unable to delete them.

Deletion requests are reviewed manually:

- **Local recipes, collections, cooking progress, and preferences** are not stored on our backend. Delete them in the app or clear WayToCook's data through Android settings. We cannot delete device backups or exports stored by you or your storage provider.
- **Temporary generation and translation content** is automatically removed from the active backend content table as described under **How long information is kept**.
- **AI-output reports** that we can identify are included when covered by a valid deletion request.
- **Anonymous identity, usage, reward, allowance, and promotional access records** that we can identify are deleted where they are covered by a valid request and are not required for an ongoing subscription, abuse prevention, a legal obligation, or the establishment or defence of legal claims. These records do not otherwise expire automatically.
- **Google Play subscription and billing records** may be retained while needed to verify or restore an active subscription, prevent duplicate entitlements, reconcile billing events, meet legal obligations, or establish or defend legal claims. These records do not currently expire automatically.
- **Crash reports** are not tied to a WayToCook identity. We may be unable to delete an individual report on request if we cannot reliably identify it.
- **Support correspondence** is deleted where the request applies and no obligation or ongoing support need requires retention, subject to email-provider limitations.
- **Server-backup copies** remain until the existing backups containing them rotate out.

Deleting WayToCook data does not cancel a Google Play subscription. Manage or cancel subscriptions separately through Google Play.

## Your recipe book and scanned images

Saved recipes, collections, edits, cooking progress, and preferences are stored on your device. We do not sync your recipe book. When you request translation, we send only the content needed to translate the selected recipe, as described below. Launching the app and using only local recipe features does not contact the WayToCook backend or create a backend identity. If you opt into crash reporting, the app can send diagnostics to Sentry even while you use local features.

Camera images, imported images, and PDF pages used for recipe recognition are processed on your device. The app does not upload those images or pages for OCR. When you request AI generation, the reviewed recipe text is sent online as described below.

When you import a public HTTPS recipe link, your device contacts that website directly. The site can receive normal network request data, such as your IP address. The app extracts recipe text on your device for you to review and edit. Only the reviewed recipe text from the page is sent to hosted generation, and only when you request generation. The source URL is stored with the saved recipe on your device, not sent to the WayToCook backend.

Backups and exports you create are saved to the destination you choose. Android or your device provider may also back up local app data according to your device settings. These copies are separate from any WayToCook server storage. WayToCook recipe backups exclude online credentials and generation balances.

## Information used for online generation and translation

When you request generation or regeneration, we send your reviewed recipe text and instruction detail through our backend to OpenAI to generate a cooking flow, along with any custom instructions you provide with Pro.

When you request translation, we send the chosen target language and the structured content needed to translate the selected recipe through our backend to OpenAI. This includes text such as the title, ingredient names, steps, and warnings, plus internal references that keep ingredients and steps linked. The request excludes the original source text, cooking progress, collection membership, and other local metadata. Your target-language preference is stored on your device. Do not submit personal or medical details for generation or translation.

When you use hosted generation or translation, open **Plan & usage**, or use purchase or restore features, the backend may create an anonymous identity and store a hash of its authentication credential. It records generation and translation usage, generation allowance periods, request identifiers, status, timestamps, and estimated provider spending to provide the service, prevent duplicate charging, and limit abuse. An anonymous identifier is not the same as having no personal data: these records may relate to an identifiable user.

When you redeem a promo code, our backend uses it to validate the promotion and links the campaign identifier, redemption, and resulting access to your anonymous identity to manage your promotional access and allowance.

Our backend sees your IP address and uses connection information for delivery, security, and rate limiting. It does not forward your IP address, device metadata, or WayToCook credentials to OpenAI as part of the API request. Our application logs record operational status and timing, not recipe content (including generation and translation inputs and results), authentication credentials, or purchase tokens.

## Voluntary AI-output reports

If you choose to report generated or translated output, the app sends your written reason and the attached AI output to the WayToCook backend. Reports are linked to your anonymous WayToCook identity. The app excludes the original source text and source URL from the report attachment. We use reports to investigate unsafe or offensive AI output. Report content is excluded from application logs.

## Google Play subscriptions

Google Play handles subscription checkout and payment details. We do not receive your full payment-card information or payer email through the subscription-verification API.

The app sends Play-signed purchase information to our backend. We retain purchase tokens and linked-token relationships, product and plan information, subscription status, billing dates, order identifiers, and acknowledgement state to verify purchases, restore paid access, and maintain the shared subscription allowance. We use Google Cloud Pub/Sub to receive subscription lifecycle notifications.

Restoring a purchase reconnects paid access and its remaining allowance. It does not restore your previous anonymous identity, generation history, or local recipe book.

## Rewarded ads

We use Google's AdMob SDK to show rewarded ads only when you choose ad-funded generation, either for a regular Free generation or for the monthly rewarded bonus generation after your normal Free allowance runs out. There are no ads on startup or resume, in your recipe book, or while cooking. WayToCook does not use ad mediation or a separate analytics SDK and does not independently collect advertising identifiers or app analytics.

Google's [Android SDK data disclosure](https://developers.google.com/admob/android/privacy/play-data-disclosure) describes data the SDK may collect and share for advertising, analytics, and fraud prevention: IP address (which may indicate approximate location), app interactions such as launches, taps, and video views, performance and diagnostic information, and device or account identifiers such as the Android advertising ID, app set ID, and applicable signed-in account identifiers. Processing may vary with your settings and choices. See [how Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites).

WayToCook sends AdMob an opaque code for the individual generation attempt so we can match a reward to that attempt. We do not send recipe text, custom instructions, images, saved recipes, or generated results to AdMob. Our backend processes reward event metadata, such as the event identifier and time, and records reward outcomes or ad-unavailability reasons to verify rewards, prevent duplicate use, and manage generation and retries. These records do not include recipe content.

## Optional crash reporting

Crash reporting is off by default. In release builds configured for reporting, the app asks on first open and sends reports only if you agree. If reporting is not configured, the app does not ask or send reports.

We use Sentry to diagnose and fix app errors. Reports contain only a technical event name, exception type, sanitized stack frames, app release, operating system and runtime information, and limited device model information. Sentry still receives your IP address and other network metadata when the app sends a report.

Reports exclude raw error messages, recipes and recipe text, images, source URLs, user identity, screenshots, view hierarchy, and breadcrumbs. This integration does not capture app requests, performance traces, session replays, logs, metrics, or session tracking data, and does not report app hangs (including Android ANRs) or native crashes.

## Service providers and international processing

We use:

- **Hetzner** to host the backend and database in **Nuremberg, Germany**.
- **OpenAI** to process recipe text and instructions for generation and selected structured recipe content for translation through its Global API.
- **Google Play and Google Cloud** for purchases, verification, and subscription notifications.
- **Google AdMob and User Messaging Platform** for rewarded ads and regional privacy choices.
- **Sentry** for optional crash reporting.

Opening our website or legal pages may also involve its hosting provider, Cloudflare. Website hosting is separate from the app's backend API.

OpenAI, Google, and Sentry may process information outside your country, including outside the EEA and UK. The WayToCook backend and database are in Germany, but we do not restrict OpenAI processing to Europe.

OpenAI [does not use API content for training by default](https://developers.openai.com/api/docs/guides/your-data). Its default abuse-monitoring logs may retain submitted text and responses for up to 30 days, or longer in limited cases. For more on provider processing, see [Hetzner's Privacy Policy](https://www.hetzner.com/legal/privacy-policy/), [OpenAI's Data Processing Addendum](https://openai.com/policies/data-processing-addendum/), and the [Google Cloud Data Processing Addendum](https://cloud.google.com/terms/data-processing-addendum).

Outside the AdMob processing described above, we do not sell personal information.

## Why we process information

Where EEA or UK data-protection law applies, we rely on:

- Performance of our contract with you for requested generation and translation, promo code redemption, subscription verification, allowance management, and restoration.
- Our legitimate interests in operating and securing the service, preventing abuse, investigating unsafe or offensive AI output, and resolving support requests.
- Compliance with applicable legal obligations for records we are required to retain.
- Your consent for advertising processing where required. Advertising privacy choices are separate from accepting the app's terms.
- Your consent for optional crash reporting to diagnose and fix app errors, separate from advertising choices and acceptance of the app's terms.

Merely publishing this policy does not constitute consent to unrelated processing.

## How long information is kept

- **Local recipe-book data:** until you remove it or clear the app's data. Copies in your exports or device backups follow the retention of their storage provider.
- **Temporary generation and translation content on our backend:** queued input is removed from the database when work starts or ends without starting. It remains in working memory while needed for processing. A completed result is available for ten minutes after completion. For generation, the result includes its associated source text. Scheduled cleanup removes expired content from the active content table.
- **AI-output reports:** active rows expire 30 days after submission and are removed by scheduled cleanup. Copies in existing server backups age out under the backup policy below.
- **Content-free identity, usage, and billing records:** these records do not currently expire automatically. We retain them to maintain anonymous access and allowance history, prevent duplicate allowance grants, reconcile subscriptions and restorations, investigate abuse, and meet applicable legal obligations. Reward outcomes and ad-unavailability reasons are usage records. Deletion requests are reviewed manually; records may need to remain where necessary for an ongoing subscription, a legal obligation, or the establishment or defence of legal claims.
- **Operational logs:** logs are kept in size-limited rotating files and replaced as new records are written. Their duration varies with service activity rather than a fixed number of days.
- **Crash reports:** reports already received by Sentry remain subject to the project's retention settings and applicable provider terms.
- **Support correspondence:** kept as needed to respond and handle follow-up. Contact us to request deletion, subject to applicable obligations and email-provider limitations.
- **Server backups:** Hetzner takes daily whole-server backups for recovery. A backup can capture database records, including AI-output reports and temporary generation or translation content that was on disk at the time. Deleting data from the active server does not remove it from existing backups; those copies age out as backups rotate.

Provider-held data follows the applicable provider arrangements described above, not the ten-minute result window.

## Your choices and rights

You can use saved recipes without online generation, translation, or a subscription. You can remove local recipes in the app and manage device backups through your platform settings. Uninstalling the app does not cancel a Google Play subscription or automatically delete backend billing and usage records.

Google's User Messaging Platform may offer consent choices based on your region. Where available, go to **Settings → Plan & usage → Ad privacy options** to revisit those choices or withdraw consent. Declining personalized ads may still allow non-personalized ads. You can also manage your advertising ID in Android settings.

You can turn off crash reporting in **Settings** at any time. This withdraws consent and stops future reports; it does not delete reports Sentry already received.

Depending on applicable law, you may have rights to access, correct, delete, restrict, object to, or obtain a portable copy of personal information, and to complain to your local data-protection authority. Contact [contact@drjetski.com](mailto:contact@drjetski.com) to make a request.

We may need proportionate information to locate your anonymous or purchase-related records and verify your request. Without that connection, we may not be able to identify which records concern you. Do not send passwords, authentication credentials, purchase tokens, or private keys by email. Records subject to a valid legal retention requirement may be retained with their use restricted as appropriate.

## Email and external links

If you contact us, your email provider and ours process your address, message, and anything you choose to attach. Avoid including sensitive information unless you intend to share it. External links open services such as Google Play or third-party websites, whose policies govern information they receive.

## Changes

We will update this policy when our practices change and provide additional notice where required by law.
