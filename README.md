# E-commerce by Porter Metrics

All your sales channels together. Claude compares Shopify, WooCommerce, Amazon, TikTok Shop and VTEX, shows what sells where, and updates your Shopify catalog when you approve.

## What you can ask

- "How did each sales channel do this month?"
- "Which products sell on Amazon but not on Shopify?"
- "Which best sellers are low on stock?"
- "What is my average order value by store?"
- "Update the price of this product in Shopify."
- "Connect my accounts."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `compare-stores` and `top-products`.
- **Skills:** shopify reporting, shopify audit, shopify store management and ecommerce comparison, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `ga4-ecommerce-dashboard`, `ad-landing-page-outline-builder`, `landing-page-hero-section-writer`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official Shopify Admin API with the access you grant when you sign in. WooCommerce, Amazon Seller, Amazon Vendor, TikTok Shop and VTEX work through the same server. Through it, Claude can:

- **Read** orders, customers, products, collections, discounts, stock and sales.
- **Create** products, variants, collections, discounts and pages.
- **Change** prices, stock, descriptions, status and pages, including publishing products to your store.
- **Delete** variants. Products are archived, never deleted. Deleting cannot be undone.
- **Read and change** the other platforms of this server with the actions Porter has for them, such as creating, editing and deleting records.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-ecommerce --marketplace portermetrics/claude-porter-ecommerce-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the accounts you want to use.

Support: support@portermetrics.com
