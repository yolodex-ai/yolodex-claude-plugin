---
name: connect-integrations
description: Use when finding which systems a brand uses, connecting or reconnecting a service to Yolodex, checking what data it can supply, or choosing a purchase attribution source for an own brand.
---

# Connect the service the team needs

Identify the workspace, the service and what the person wants to do with it. For a question about existing connections, read the workspace integration status supplied to this conversation. If it is absent, use `get_brand_overview` for the connection details and Settings link. Google Drive and Airtable belong to the individual who signs in. A workspace summary leaves personal connections out.

When the team asks what systems a brand uses, run `detect_brand_systems` for that brand. Say what was observed, such as a script on a product page or a parameter in an ad link. Keep the confidence and any unread sources with the finding. For a requested connection, check the live integration status and the provider’s Settings card even when public discovery found no way in. Asset libraries and shared drives can leave no public trace. For review providers, follow the returned collection path before asking for credentials or an export. A pending or automatic collection can already supply the reviews.

## Open the right connection

Use the action offered for this provider and caller. In Yolodex chat, show the returned sign-in button or secure key form on its own line. In an external client, give the returned Settings link. If the provider only has a Settings flow, take the person to its card. A key belongs in the secure form. Keep keys and tokens out of messages, tool arguments and replies.

- For Meta, use `get_onboarding_status` to find who can act and whether a login, account selection or reconnect is due. When the caller can choose, show the accounts returned by `list_ad_accounts` and use `connect_ad_account` for their selection. Switching an existing account stops its sync and requires an explicit request to replace it.
- For a shared sign-in, let the person with access complete the provider’s consent and any workspace, channel or page selection. Use the offered Slack, Notion or Klaviyo action for that workspace. Air can also be connected in Settings by signing in and selecting the Air workspace. For Google Drive or Airtable, the person who needs the files signs in and chooses their own scope.
- When the key is held by someone else and the service offers a colleague link, an owner or admin can use `create_connect_request`. For Trustpilot or Reviews.io select the own brand. Give the requester the returned link and note to forward. Each link works once, expires after seven days and replaces an earlier request for the same integration and brand. An outstanding link waits on its holder. To replace a working key, use the provider’s Settings card.
- Follow the provider card for other setup. Shopify pairs through its app where available. Focal offers a board or workflow destination. PostHog and Churnkey use their Settings forms. Yolodex pixel setup also needs the Yolodex pixel script added to the site and a conversion source. For attribution setup or a purchase-source decision, read `references/purchase-attribution.md`.

## Check that the requested work can proceed

After sign-in or key entry, read the updated state. An embedded control in Yolodex chat can resume the request on success. When setup takes place elsewhere, check it when the person returns. If a call reports a missing grant, page or workspace, use its recovery action and keep the existing connection when its scope can be updated.

Verify one thing that answers the original request. For a file integration, read the intended file or board if accessible. While a requested file can't be read, use another source for it only with the person's agreement. For a data integration, check its sync result, dates and coverage. A saved credential can coexist with a refused read, an import in progress or an empty result. Report which step succeeded, what remains and who can act. Where a check sends something externally, such as Focal’s workflow test, let the person choose whether to send it.
