# Connect and verify purchase attribution

Read the connection and identify the own brand and Meta ad account whose purchases the team wants to measure. If they want to connect a provider, complete that connection and check its first import. Keep the brand’s existing purchase source unless they ask to change it.

- **Converge** asks for a workspace on the first connection. To reconnect, sign in with access to the previously selected workspace. Yolodex restores that workspace automatically and starts an import. Inspect its sync state and any reported issue with the saved report. A completed import makes its purchase-source choice available.
- **Northbeam and Triple Whale** use the secure form for the provider account or shop, credentials and the attribution window to use. Use the models and window available for this connection. For Triple Whale, inspect any shop, currency or account-matching problem that prevents imported credit from counting.
- **Hyros** imports sales and ad touches. **Yolodex pixel** records ad landings once its script is added to the site and needs conversions sent from the server or a supported webhook. In the pixel card, check recorded landings, conversions and conversions with an ad touch. These journey sources offer first- or last-click credit.
- **Shopify** pairs its shop and can report order attribution. Read its order evidence for a Shopify question. The purchase-source choices for the brand are the ones listed under **Use for purchases**.

For a reporting question, use the requested period and distinguish a measured zero from dates or ads without coverage. Read the purchase basis and freshness on the performance result. When the question is about a particular provider’s model, keep its model and window with the figures.

When the team asks to change the basis, identify the brand, source and rule or model/window they want. Changing it recalculates stored purchases, purchase value, CPA and scores across the brand’s reporting history. An owner or admin can use the brand’s **Use for purchases** selection in Settings or `update_brand` with the own brand ID and its exact `purchaseSource`. A member can check the current basis and ask their workspace admin to change it. Meta is the default. Its original figures remain available separately. If a sync is running or the requested view is unavailable, use the returned reason and the available choices.

A successful selection can return a background re-derivation job. Check completion and then re-read the source and dates on the brand’s performance before reporting updated figures.
