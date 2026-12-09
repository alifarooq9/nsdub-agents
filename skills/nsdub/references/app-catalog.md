# Tool and route catalog

Generated from this application's Neutral State catalog at build time. The caller's live `tools/list` result is authoritative; a name below that is absent from it was disabled, renamed, or is outside the caller's grant.

## Tool groups

| Group | Title | Description | Members |
| --- | --- | --- | --- |
| `analytics` | Analytics, customers and logs | How links perform: click, lead and sale numbers for links, folders and the whole workspace, the individual events behind them, customers (people who signed up or bought through a tracked link), shared stats pages and the workspace's API request logs. Use it for any question about clicks, leads, sales or customers, and give numbers only from what it returns, never estimates. Deleting a customer or a shared stats page always waits for a person's approval. | `activity-logs_list`, `analytics_dashboard_list`, `analytics_export_list`, `analytics_list`, `audit-logs_export_create`, `customers_byId_activity_list`, `customers_byId_delete`, `customers_byId_get`, `customers_byId_stripe-invoices_list`, `customers_byId_update`, `customers_count_list`, `customers_create`, `customers_export_list`, `customers_list`, `customers_search-stripe_list`, `dashboards_byId_delete`, `dashboards_byId_update`, `dashboards_create`, `dashboards_list`, `events_export_list`, `events_list`, `logs_byLogId_get`, `logs_count_list`, `logs_list` |
| `automation` | Helpers for Dub's own screens | Small helpers Dub's own screens use: writing suggestions, the support chat, help guides, favicon and workspace-name checks, Unsplash image search and the list of payout countries. An AI rarely needs them; use the other areas (links, domains, analytics, workspaces) for real tasks. Sending a message to Dub's support team always waits for a person's approval. | `ai_completion_create`, `ai_support-chat_create`, `ai_support-chat_upload_create`, `docs_guides_byGuide_get`, `misc_check-favicon_list`, `misc_check-workspace-slug_list`, `supported-countries_list`, `unsplash_download_create`, `unsplash_search_list` |
| `billing` | Partner commissions and payouts | What partners in the partner program earned and were paid: commissions (list, look up, count, chart, export, add by hand, change status or amount) and payouts (list, look up, count, export). Use it when someone asks about a partner's earnings or payments. Nothing here sends money, but adding or changing a commission changes what a partner is paid, so it always waits for a person's approval. | `commissions_analytics_list`, `commissions_bulk_update`, `commissions_byCommissionId_get`, `commissions_byCommissionId_update`, `commissions_count_list`, `commissions_create`, `commissions_export_list`, `commissions_list`, `payouts_byPayoutId_get`, `payouts_count_list`, `payouts_export_list`, `payouts_list` |
| `domains` | Domains | The domains short links live on: custom domains, Dub's own domains, the free .link domain, and the email domain a partner program sends from. It works in the person's current workspace, so do not ask which; if they have several, the answer lists them to choose from. New links go on the primary domain unless the person names another, so an ordinary link task needs nothing here. Adding, registering, editing, moving or deleting a domain, or making one primary, always waits for a person's approval. | `domains_byDomain_delete`, `domains_byDomain_get`, `domains_byDomain_primary_create`, `domains_byDomain_transfer_create`, `domains_byDomain_update`, `domains_byDomain_validate_list`, `domains_byDomain_verify_list`, `domains_client_register_create`, `domains_client_saved_create`, `domains_count_list`, `domains_create`, `domains_default_list`, `domains_default_update`, `domains_list`, `domains_register_create`, `domains_search-availability_list`, `domains_status_list`, `email-domains_byDomain_delete`, `email-domains_byDomain_update`, `email-domains_byDomain_verify_list`, `email-domains_create`, `email-domains_list` |
| `integrations` | Installed apps and webhooks | Apps installed in the workspace (such as Slack, Stripe, Zapier or HubSpot) and the webhooks that send link and conversion events to other systems. Use it to see what is connected and what a webhook has delivered. Uninstalling an app or deleting a webhook always waits for a person's approval. An AI cannot list or read webhooks, because those answers include secret keys; creating or editing webhooks is done in Dub's settings. | `integrations_list`, `integrations_uninstall_delete`, `webhooks_byWebhookId_delete`, `webhooks_byWebhookId_events_list`, `webhooks_byWebhookId_folders_list`, `webhooks_byWebhookId_get`, `webhooks_byWebhookId_links_list`, `webhooks_list` |
| `library` | Folders, tags and UTM templates | Organize links with folders (and who may see or edit them), tags and saved UTM templates. Make the folder or tag here, then put links in it with the short link tools. It works in the person's current workspace, so do not ask which; if they have several, the answer lists them to choose from. Deleting a folder or tag keeps its links. Deleting a folder, tag or UTM template always waits for a person's approval. | `folders_access-requests_list`, `folders_byFolderId_dashboard_list`, `folders_byFolderId_delete`, `folders_byFolderId_get`, `folders_byFolderId_update`, `folders_byFolderId_users_list`, `folders_count_list`, `folders_create`, `folders_list`, `folders_permissions_list`, `tags_byId_delete`, `tags_byId_replace`, `tags_byId_update`, `tags_count_list`, `tags_create`, `tags_list`, `utm_byId_delete`, `utm_byId_update`, `utm_create`, `utm_list` |
| `links` | Short links | Short links: create, find, edit, tag, move and delete them. Use it for any task about a link, its destination or its short key. It works in the person's current workspace, so do not ask which; if they have several, the answer lists them to choose from. A new link goes on the primary domain unless the person names another. Creating a link checks its own result, so do not repeat it. Deleting links and moving one to another workspace always wait for a person's approval. links_count_list and links_list with no folder or filter cover only links outside folders; to count every link, call links_count_list with {"query":{"groupBy":"folderId"}} and add up the _count values. A delete or move that waits answers PROPOSAL_PENDING and has not happened: tell the person it is waiting for their approval in Dub, give them the reviewUrl that get_proposal returns for it, and do not send it again. Name things as the person does (the short link, the folder's or tag's name), never by id or tool name. | `links_bulk_create`, `links_bulk_delete`, `links_bulk_update`, `links_byLinkId_dashboard_list`, `links_byLinkId_delete`, `links_byLinkId_get`, `links_byLinkId_replace`, `links_byLinkId_transfer_create`, `links_byLinkId_update`, `links_count_list`, `links_create`, `links_exists_list`, `links_export_list`, `links_iframeable_list`, `links_info_list`, `links_list`, `links_metatags_list`, `links_random_list`, `links_sync_create`, `links_upsert_replace` |
| `partner-account` | Your partner account | For a person who is a partner in another company's program, acting on their own partner account: the programs they joined, their links, earnings, referrals, customers, bounties, payouts and messages, their team and invites, and their postbacks. Use it only when the signed-in person is a partner; a program owner managing their partners uses Partners and affiliates. Inviting, changing or removing team members, accepting an invite, deleting a partner link and changing or deleting a postback always wait for a person's approval. | `partner-profile_invites_accept_create`, `partner-profile_invites_create`, `partner-profile_invites_delete`, `partner-profile_invites_list`, `partner-profile_invites_update`, `partner-profile_list`, `partner-profile_messages_count_list`, `partner-profile_messages_list`, `partner-profile_notification-preferences_list`, `partner-profile_payouts_count_list`, `partner-profile_payouts_list`, `partner-profile_payouts_settings_list`, `partner-profile_postbacks_byPostbackId_delete`, `partner-profile_postbacks_byPostbackId_events_list`, `partner-profile_postbacks_byPostbackId_get`, `partner-profile_postbacks_byPostbackId_send-test_create`, `partner-profile_postbacks_byPostbackId_update`, `partner-profile_postbacks_list`, `partner-profile_programs_byProgramId_activity-logs_list`, `partner-profile_programs_byProgramId_analytics_export_list`, `partner-profile_programs_byProgramId_analytics_list`, `partner-profile_programs_byProgramId_bounties_byBountyId_get`, `partner-profile_programs_byProgramId_bounties_by_93496a9e44`, `partner-profile_programs_byProgramId_bounties_list`, `partner-profile_programs_byProgramId_customers_byCustomerId_get`, `partner-profile_programs_byProgramId_customers_count_list`, `partner-profile_programs_byProgramId_customers_list`, `partner-profile_programs_byProgramId_earnings_count_list`, `partner-profile_programs_byProgramId_earnings_list`, `partner-profile_programs_byProgramId_earnings_timeseries_list`, `partner-profile_programs_byProgramId_events_export_list`, `partner-profile_programs_byProgramId_events_list`, `partner-profile_programs_byProgramId_get`, `partner-profile_programs_byProgramId_groups_byGroupIdOrSlug_get`, `partner-profile_programs_byProgramId_links_byLinkId_delete`, `partner-profile_programs_byProgramId_links_byLinkId_update`, `partner-profile_programs_byProgramId_links_create`, `partner-profile_programs_byProgramId_links_list`, `partner-profile_programs_byProgramId_referrals_count_list`, `partner-profile_programs_byProgramId_referrals_list`, `partner-profile_programs_byProgramId_resources_list`, `partner-profile_programs_byProgramId_submitted-leads_count_list`, `partner-profile_programs_byProgramId_submitted-leads_list`, `partner-profile_programs_count_list`, `partner-profile_programs_list`, `partner-profile_referrals_list`, `partner-profile_referrals_stats_list`, `partner-profile_referrals_timeseries_list`, `partner-profile_rewind_list`, `partner-profile_users_delete`, `partner-profile_users_list`, `partner-profile_users_update` |
| `partners` | Partners and affiliates | The program owner's side of the partner program: partners and their applications, partner groups, rewards, discount codes, partner links, fraud alerts, and finding new partners in the Dub network. Use it when the person runs a partner program and asks about its partners. Approving, rejecting, adding, banning or deactivating a partner, moving partners between groups, changing or deleting a group or its default links, changing fraud rules and deleting a discount code always wait for a person's approval. | `discount-codes_byDiscountCodeId_delete`, `discount-codes_create`, `discount-codes_list`, `fraud_events_count_list`, `fraud_events_list`, `fraud_groups_count_list`, `fraud_groups_list`, `fraud_rules_list`, `fraud_rules_update`, `groups_byGroupIdOrSlug_default-links_byDefaultLinkId_delete`, `groups_byGroupIdOrSlug_default-links_byDefaultLinkId_update`, `groups_byGroupIdOrSlug_default-links_create`, `groups_byGroupIdOrSlug_default-links_list`, `groups_byGroupIdOrSlug_default_create`, `groups_byGroupIdOrSlug_delete`, `groups_byGroupIdOrSlug_get`, `groups_byGroupIdOrSlug_partners_create`, `groups_byGroupIdOrSlug_update`, `groups_count_list`, `groups_create`, `groups_list`, `groups_rules_list`, `network_partners_count_list`, `network_partners_invites-usage_list`, `network_partners_list`, `network_programs_count_list`, `network_programs_list`, `network_programs_summary_list`, `partners_analytics_list`, `partners_applications_analytics_list`, `partners_applications_approve_create`, `partners_applications_byApplicationId_get`, `partners_applications_export_list`, `partners_applications_history_list`, `partners_applications_list`, `partners_applications_reject_create`, `partners_ban_create`, `partners_byPartnerId_application-risks_list`, `partners_byPartnerId_comments_count_list`, `partners_byPartnerId_comments_list`, `partners_byPartnerId_cross-program-summary_list`, `partners_byPartnerId_get`, `partners_byPartnerId_referral_list`, `partners_count_list`, `partners_create`, `partners_deactivate_create`, `partners_export_list`, `partners_links_create`, `partners_links_list`, `partners_links_upsert_replace`, `partners_list`, `partners_tags_count_list`, `partners_tags_list`, `rewards_byRewardId_get`, `rewards_list` |
| `programs` | Bounties, campaigns and partner messages | Running the partner program: its settings and brand kit, bounties (create, edit, review partner submissions), email campaigns to partners (draft, test, schedule), partner messages, leads partners submitted, and payouts ready to pay. Use it for bounties, campaigns, messages and program settings. Creating, editing or deleting a bounty, approving or rejecting a submission (approving creates a commission), refreshing a bounty's social stats, sending a test email, and changing or deleting a campaign (scheduling one emails real people) always wait for a person's approval. | `bounties_byBountyId_delete`, `bounties_byBountyId_get`, `bounties_byBountyId_submissions_bySubmissionId_approve_create`, `bounties_byBountyId_submissions_bySubmissionId_reject_create`, `bounties_byBountyId_submissions_list`, `bounties_byBountyId_sync-social-metrics_create`, `bounties_byBountyId_update`, `bounties_count_submissions_list`, `bounties_create`, `bounties_list`, `campaigns_byCampaignId_delete`, `campaigns_byCampaignId_duplicate_create`, `campaigns_byCampaignId_events_count_list`, `campaigns_byCampaignId_events_list`, `campaigns_byCampaignId_get`, `campaigns_byCampaignId_preview_create`, `campaigns_byCampaignId_summary_list`, `campaigns_byCampaignId_update`, `campaigns_count_list`, `campaigns_create`, `campaigns_list`, `messages_count_list`, `messages_list`, `programs_byProgramId_discounts_list`, `programs_byProgramId_get`, `programs_byProgramId_payouts_eligible_count_list`, `programs_byProgramId_payouts_eligible_list`, `programs_byProgramId_resources_list`, `programs_byProgramId_submitted-leads_count_list`, `programs_byProgramId_submitted-leads_list`, `programs_rewardful_campaigns_list` |
| `workspaces` | Account and workspace settings | The signed-in person's own account and their workspaces: profile, members and invites, roles, workspace API keys, OAuth apps, plan, invoices and payment methods, usage, and importing links from Bitly, Rebrandly or Short.io. Use it for settings and team questions, not for links. Most changes need the workspace owner, and every account, member, invite, API key, OAuth app and billing change needs a person's approval. SAML, SCIM and referral reads are not available to agents. | `me_list`, `oauth_apps_byAppId_delete`, `oauth_apps_byAppId_get`, `oauth_apps_byAppId_update`, `oauth_apps_list`, `providers_list`, `tokens_byId_delete`, `tokens_byId_get`, `tokens_byId_update`, `tokens_list`, `user_delete`, `user_list`, `user_referrals-token_list`, `user_replace`, `user_set-password_create`, `user_tokens_delete`, `user_tokens_list`, `user_update`, `workspaces_byIdOrSlug_billing_activate-paid-plan_create`, `workspaces_byIdOrSlug_billing_cancel_create`, `workspaces_byIdOrSlug_billing_invoices_byInvoiceId_get`, `workspaces_byIdOrSlug_billing_invoices_list`, `workspaces_byIdOrSlug_billing_payment-methods_delete`, `workspaces_byIdOrSlug_billing_payment-methods_list`, `workspaces_byIdOrSlug_billing_payment-methods_update`, `workspaces_byIdOrSlug_billing_usage_list`, `workspaces_byIdOrSlug_delete`, `workspaces_byIdOrSlug_get`, `workspaces_byIdOrSlug_import_bitly_create`, `workspaces_byIdOrSlug_import_bitly_list`, `workspaces_byIdOrSlug_import_byImportId_download_list`, `workspaces_byIdOrSlug_import_csv_create`, `workspaces_byIdOrSlug_import_rebrandly_create`, `workspaces_byIdOrSlug_import_rebrandly_list`, `workspaces_byIdOrSlug_import_short_create`, `workspaces_byIdOrSlug_import_short_list`, `workspaces_byIdOrSlug_invites_accept_create`, `workspaces_byIdOrSlug_invites_create`, `workspaces_byIdOrSlug_invites_decline_create`, `workspaces_byIdOrSlug_invites_delete`, `workspaces_byIdOrSlug_invites_list`, `workspaces_byIdOrSlug_invites_update`, `workspaces_byIdOrSlug_notification-preferences_list`, `workspaces_byIdOrSlug_replace`, `workspaces_byIdOrSlug_saml_list`, `workspaces_byIdOrSlug_scim_delete`, `workspaces_byIdOrSlug_scim_list`, `workspaces_byIdOrSlug_sitemaps_import_create`, `workspaces_byIdOrSlug_support_slack-invite_create`, `workspaces_byIdOrSlug_update`, `workspaces_byIdOrSlug_upload-url_create`, `workspaces_byIdOrSlug_users_delete`, `workspaces_byIdOrSlug_users_list`, `workspaces_byIdOrSlug_users_update`, `workspaces_create`, `workspaces_list` |

## MCP UI components

| Component | ID | Attached tools | Show tool |
| --- | --- | --- | --- |
| Analytics | `analytics` | `analytics` | `show_mcp_ui_65f98121a162a56a` |
| Analytics (view only) | `analytics-read-only` | `analytics` | `show_mcp_ui_64f0db2a3376eb8c` |
| API request logs | `logs` | `analytics` | `show_mcp_ui_98f38f12db221a8c` |
| Bounties | `bounties` | `programs` | `show_mcp_ui_a2a334d47617b8af` |
| Commissions | `commissions` | `billing` | `show_mcp_ui_0564798a1c753cba` |
| Custom domains | `domains` | `domains` | `show_mcp_ui_1b0ec1954eec51e2` |
| Custom domains (view only) | `domains-read-only` | `domains` | `show_mcp_ui_ceb88ef08c22bc0a` |
| Customers | `customers` | `analytics` | `show_mcp_ui_21eb2153dd1483cd` |
| Email campaigns | `campaigns` | `programs` | `show_mcp_ui_7a4c3d21f9c6ee03` |
| Email domains | `email-domains` | `domains` | `show_mcp_ui_3d6c0cc00ca652b1` |
| Events | `events` | `analytics` | `show_mcp_ui_862417b9e7c3720b` |
| Folders | `folders` | `library` | `show_mcp_ui_63b8533061410c19` |
| Folders (view only) | `folders-read-only` | `library` | `show_mcp_ui_cef1788e84b09aa9` |
| Links | `links` | `links` | `show_mcp_ui_eef8b9fd5d437dd9` |
| Links (view only) | `links-read-only` | `links` | `show_mcp_ui_641b4333893562e1` |
| Partner groups | `groups` | `partners` | `show_mcp_ui_4ed379d418bb8629` |
| Partner messages | `messages` | `programs` | `show_mcp_ui_f5cccfb737512bed` |
| Partners | `partners` | `partners` | `show_mcp_ui_06cb75f132725b4b` |
| Payouts | `payouts` | `billing` | `show_mcp_ui_92026d2711e8562e` |
| Rewards | `rewards` | `partners` | `show_mcp_ui_55684e2ca2bace0a` |
| Shared stats pages | `dashboards` | `analytics` | `show_mcp_ui_21b2e2095fd38f7d` |
| Tags | `tags` | `library` | `show_mcp_ui_978c2f8941354cf5` |
| Tags (view only) | `tags-read-only` | `library` | `show_mcp_ui_359686e028259261` |
| UTM templates | `utm` | `library` | `show_mcp_ui_39d90059cd420625` |

## Navigable routes

| Route | Description |
| --- | --- |
| `/` | Home |
| `/[slug]/domains` | Slug · Domains |
| `/[slug]/invite` | Slug · Invite |
| `/[slug]/links` | All of the workspace's short links: search and filter them, create a new link (it opens in a window on this page), and edit, organize or archive existing ones. |
| `/[slug]/links/[...link]` | One short link's own page: change its destination, short key, folder, tags and other settings, and see how many clicks it has. |
| `/[slug]/links/analytics` | Charts of the clicks, leads and sales your links recorded, which you can filter by date, link, country, device, referrer and more. |
| `/[slug]/links/customers` | The customers your links brought in, with what they bought and how much they are worth. |
| `/[slug]/links/customers/[customerId]/earnings` | What partners earned from one customer's purchases. |
| `/[slug]/links/customers/[customerId]/sales` | One customer's sales. |
| `/[slug]/links/domains` | The workspace's custom domains for short links: add a domain, check that it is set up, and choose which one is primary. |
| `/[slug]/links/domains/default` | Turn Dub's own branded short domains on or off for this workspace. |
| `/[slug]/links/domains/email` | Email domains that let the partner program send emails from your own address. |
| `/[slug]/links/events` | A list of individual clicks, leads and sales, showing when and where each one happened. |
| `/[slug]/links/folders` | Folders that group links: create a folder, open one to see and add its links, and set who in the workspace can use it. |
| `/[slug]/links/folders/[folderId]/members` | Who in the workspace can view or edit the links in one folder. |
| `/[slug]/links/tags` | Tags for labelling links: create, rename, recolor or delete them. A tag is added to a link from the link's editor. |
| `/[slug]/links/utm` | Saved UTM templates: reusable sets of campaign tracking parameters to add to a link's destination URL. |
| `/[slug]/program` | Overview of the partner program: recent results, partner activity and things waiting for your review. |
| `/[slug]/program/analytics` | Charts of the clicks, leads, sales and commissions your partners brought in. |
| `/[slug]/program/analytics/[tab]` | Slug · Program · Analytics · Tab |
| `/[slug]/program/bounties` | Bounties: extra rewards partners can earn by completing a task. |
| `/[slug]/program/bounties/[bountyId]` | One bounty and the submissions partners sent for it. |
| `/[slug]/program/campaigns` | Email campaigns sent to your partners. |
| `/[slug]/program/campaigns/[campaignId]` | One email campaign to partners. |
| `/[slug]/program/commissions` | Commissions partners earned for leads and sales, with the status of each. |
| `/[slug]/program/commissions/[commissionId]` | One commission's details. |
| `/[slug]/program/customers` | Customers your partners referred, with their sales. |
| `/[slug]/program/customers/[customerId]/earnings` | Slug · Program · Customers · CustomerId · Earnings |
| `/[slug]/program/customers/[customerId]/sales` | Slug · Program · Customers · CustomerId · Sales |
| `/[slug]/program/customers/leads` | Leads your partners referred. |
| `/[slug]/program/events` | A list of individual clicks, leads and sales that came through partners. |
| `/[slug]/program/groups` | Partner groups, each with its own rewards, discounts, links and branding. |
| `/[slug]/program/groups/[groupSlug]/branding` | How the program looks to one group's partners. |
| `/[slug]/program/groups/[groupSlug]/discounts` | Discounts that customers referred by one group's partners receive. |
| `/[slug]/program/groups/[groupSlug]/links` | The referral links each partner in one group gets, and the link formats they may create. |
| `/[slug]/program/groups/[groupSlug]/rewards` | What partners in one group earn for clicks, leads and sales. |
| `/[slug]/program/groups/[groupSlug]/settings` | One partner group's name and other settings. |
| `/[slug]/program/messages` | Your conversations with partners. |
| `/[slug]/program/messages/[partnerId]` | Your conversation with one partner. |
| `/[slug]/program/network` | Find partners in Dub's partner network and invite them. |
| `/[slug]/program/network/ignored` | Partners from the network you chose to hide. |
| `/[slug]/program/new` | Set up a partner program for this workspace. |
| `/[slug]/program/new/overview` | Slug · Program · New · Overview |
| `/[slug]/program/new/partners` | Slug · Program · New · Partners |
| `/[slug]/program/new/rewards` | Slug · Program · New · Rewards |
| `/[slug]/program/new/support` | Slug · Program · New · Support |
| `/[slug]/program/partners` | Your partners: invite new ones, and review, edit or remove existing ones. |
| `/[slug]/program/partners/[partnerId]/comments` | Your team's notes about one partner. |
| `/[slug]/program/partners/[partnerId]/customers` | The customers one partner referred. |
| `/[slug]/program/partners/[partnerId]/links` | One partner's links and how they perform. |
| `/[slug]/program/partners/[partnerId]/payouts` | Payouts made or due to one partner. |
| `/[slug]/program/partners/applications` | People who applied to join the program, waiting for you to approve or reject them. |
| `/[slug]/program/partners/applications/rejected` | Applications to the program that were rejected. |
| `/[slug]/program/payouts` | Payouts to partners: see what is due and pay it. |
| `/[slug]/program/payouts/[payoutId]` | One payout's details. |
| `/[slug]/program/payouts/success` | Slug · Program · Payouts · Success |
| `/[slug]/program/resources` | Brand files and help material you share with partners. |
| `/[slug]/program/risks` | Possible fraud and risk alerts about partners, waiting for your review. |
| `/[slug]/program/risks/expired` | Slug · Program · Risks · Expired |
| `/[slug]/program/risks/resolved` | Slug · Program · Risks · Resolved |
| `/[slug]/settings` | General workspace settings: the workspace's name, web address and logo, and deleting the workspace. |
| `/[slug]/settings/billing` | The workspace's plan and this period's usage, with ways to upgrade and manage payment. |
| `/[slug]/settings/billing/invoices` | The workspace's past invoices. |
| `/[slug]/settings/billing/upgrade` | Compare Dub's plans and upgrade the workspace. |
| `/[slug]/settings/domains` | The workspace's custom domains for short links, the same page as Domains under Links. |
| `/[slug]/settings/domains/default` | Turn Dub's own branded short domains on or off for this workspace, the same page as under Links. |
| `/[slug]/settings/domains/email` | Email domains for partner program emails, the same page as under Links. |
| `/[slug]/settings/integrations` | Browse apps that connect to the workspace and install them. |
| `/[slug]/settings/integrations/[integrationSlug]` | One app's details, with a button to install it. |
| `/[slug]/settings/integrations/[integrationSlug]/manage` | Settings for one installed app, and removing it. |
| `/[slug]/settings/integrations/enabled` | The apps installed in this workspace. |
| `/[slug]/settings/integrations/new` | Slug · Settings · Integrations · New |
| `/[slug]/settings/logs` | A log of the API calls made to this workspace. |
| `/[slug]/settings/logs/[logId]` | One logged API call, with what was sent and what came back. |
| `/[slug]/settings/members` | The workspace's people: invite members, change their roles, and remove members or pending invites. |
| `/[slug]/settings/notifications` | Choose which emails you get about this workspace, such as domain updates, monthly usage and partner program alerts. |
| `/[slug]/settings/oauth-apps` | Slug · Settings · Oauth apps |
| `/[slug]/settings/oauth-apps/[appId]` | Slug · Settings · Oauth apps · AppId |
| `/[slug]/settings/oauth-apps/new` | Slug · Settings · Oauth apps · New |
| `/[slug]/settings/referrals` | Slug · Settings · Referrals |
| `/[slug]/settings/security` | Workspace security: single sign-on, automatic member setup from your company's sign-in provider, and audit log export, on plans that include them. |
| `/[slug]/settings/tags` | Slug · Settings · Tags |
| `/[slug]/settings/tokens` | The workspace's API keys: create, rename and revoke them. |
| `/[slug]/settings/tracking` | Set up conversion tracking: add Dub's tracking script to your website to record leads and sales. |
| `/[slug]/settings/webhooks` | Webhooks that send the workspace's link and partner program events to your own systems. |
| `/[slug]/settings/webhooks/[webhookId]` | One webhook's recent deliveries and whether each succeeded. |
| `/[slug]/settings/webhooks/[webhookId]/edit` | Change one webhook's address and events. |
| `/[slug]/settings/webhooks/new` | Create a webhook: where to send events and which events to send. |
| `/[slug]/wrapped` | Slug · Wrapped |
| `/[slug]/wrapped/[year]` | Slug · Wrapped · Year |
| `/about` | About — About this copy of Dub |
| `/account/settings` | Your own account: your name, email and picture, your default workspace, and deleting your account. |
| `/account/settings/referrals` | Your referral link for recommending Dub, and the rewards it has earned. |
| `/account/settings/security` | Your account's password. |
| `/account/settings/tokens` | Your personal API keys, which let other apps act as you. |
| `/analytics` | Analytics |
| `/auth/confirm-email-change/[token]` | Auth · Confirm email change · Token |
| `/auth/reset-password/[token]` | Auth · Reset password · Token |
| `/auth/saml` | Auth · Saml |
| `/contact` | Contact |
| `/deeplink/[domain]/[[...key]]` | Deeplink · Domain · ...key |
| `/embed/referrals` | Embed · Referrals |
| `/embed/support-chat` | Embed · Support chat |
| `/forgot-password` | Forgot password |
| `/invites/[code]` | Invites · Code |
| `/login` | Login |
| `/oauth/authorize` | Oauth · Authorize |
| `/onboarding/domain` | Onboarding · Domain |
| `/onboarding/domain/custom` | Onboarding · Domain · Custom |
| `/onboarding/domain/register` | Onboarding · Domain · Register |
| `/onboarding/domain/subdomain` | Onboarding · Domain · Subdomain |
| `/onboarding/plan` | Onboarding · Plan |
| `/onboarding/products` | Onboarding · Products |
| `/onboarding/program` | Onboarding · Program |
| `/onboarding/program/reward` | Onboarding · Program · Reward |
| `/onboarding/success` | Onboarding · Success |
| `/onboarding/welcome` | Onboarding · Welcome — Welcome to Dub |
| `/onboarding/workspace` | Onboarding · Workspace |
| `/pricing` | Pricing |
| `/privacy` | Privacy |
| `/register` | Register |
| `/sandbox` | Sandbox |
| `/share/[dashboardId]` | Share · DashboardId |
| `/unsubscribe/[token]` | Unsubscribe · Token |

## Live widgets

| Component | Resource | Show tool | Read tool | Action tools | Clicks |
| --- | --- | --- | --- | --- | --- |
| Analytics | `analytics` | `show_mcp_ui_65f98121a162a56a` | `analytics_list` |  | `act` |
| Analytics (view only) | none | `show_mcp_ui_64f0db2a3376eb8c` | none |  | `act` |
| API request logs | `logs` | `show_mcp_ui_98f38f12db221a8c` | `logs_list` |  | `act` |
| Bounties | `bounties` | `show_mcp_ui_a2a334d47617b8af` | `bounties_list` | `bounties_byBountyId_delete`, `bounties_byBountyId_submissions_bySubmissionId_approve_create`, `bounties_byBountyId_submissions_bySubmissionId_reject_create`, `bounties_byBountyId_sync-social-metrics_create`, `bounties_byBountyId_update`, `bounties_create` | `act` |
| Commissions | `commissions` | `show_mcp_ui_0564798a1c753cba` | `commissions_list` | `commissions_bulk_update`, `commissions_byCommissionId_update`, `commissions_create` | `act` |
| Custom domains | `domains` | `show_mcp_ui_1b0ec1954eec51e2` | `domains_list` | `ai_completion_create`, `domains_byDomain_delete`, `domains_byDomain_primary_create`, `domains_byDomain_transfer_create`, `domains_byDomain_update`, `domains_client_register_create`, `domains_client_saved_create`, `domains_create`, `folders_create`, `links_byLinkId_update`, `links_create`, `tags_create`, `unsplash_download_create`, `utm_create`, `workspaces_byIdOrSlug_billing_activate-paid-plan_create`, `workspaces_byIdOrSlug_delete`, `workspaces_byIdOrSlug_replace`, `workspaces_byIdOrSlug_update`, `workspaces_create` | `act` |
| Custom domains (view only) | none | `show_mcp_ui_ceb88ef08c22bc0a` | none |  | `act` |
| Customers | `customers` | `show_mcp_ui_21eb2153dd1483cd` | `customers_list` | `customers_byId_delete`, `customers_byId_update`, `customers_create` | `act` |
| Email campaigns | `campaigns` | `show_mcp_ui_7a4c3d21f9c6ee03` | `campaigns_list` | `campaigns_byCampaignId_delete`, `campaigns_byCampaignId_duplicate_create`, `campaigns_byCampaignId_preview_create`, `campaigns_byCampaignId_update`, `campaigns_create` | `act` |
| Email domains | `email-domains` | `show_mcp_ui_3d6c0cc00ca652b1` | `email-domains_list` | `email-domains_byDomain_delete`, `email-domains_byDomain_update`, `email-domains_create` | `act` |
| Events | `events` | `show_mcp_ui_862417b9e7c3720b` | `events_list` |  | `act` |
| Folders | `folders` | `show_mcp_ui_63b8533061410c19` | `folders_list` | `dashboards_byId_delete`, `dashboards_byId_update`, `dashboards_create`, `folders_byFolderId_delete`, `folders_byFolderId_update`, `folders_create` | `act` |
| Folders (view only) | none | `show_mcp_ui_cef1788e84b09aa9` | none |  | `act` |
| Links | `links` | `show_mcp_ui_eef8b9fd5d437dd9` | `links_list` | `ai_completion_create`, `dashboards_byId_delete`, `dashboards_byId_update`, `dashboards_create`, `domains_client_register_create`, `domains_client_saved_create`, `domains_create`, `folders_create`, `links_bulk_delete`, `links_bulk_update`, `links_byLinkId_transfer_create`, `links_byLinkId_update`, `links_create`, `tags_create`, `unsplash_download_create`, `utm_create`, `workspaces_byIdOrSlug_billing_activate-paid-plan_create`, `workspaces_byIdOrSlug_delete`, `workspaces_byIdOrSlug_replace`, `workspaces_byIdOrSlug_update`, `workspaces_create` | `act` |
| Links (view only) | none | `show_mcp_ui_641b4333893562e1` | none |  | `act` |
| Partner groups | `groups` | `show_mcp_ui_4ed379d418bb8629` | `groups_list` | `groups_byGroupIdOrSlug_default-links_byDefaultLinkId_delete`, `groups_byGroupIdOrSlug_default-links_byDefaultLinkId_update`, `groups_byGroupIdOrSlug_default-links_create`, `groups_byGroupIdOrSlug_default_create`, `groups_byGroupIdOrSlug_delete`, `groups_byGroupIdOrSlug_update`, `groups_create` | `act` |
| Partner messages | `messages` | `show_mcp_ui_f5cccfb737512bed` | `messages_list` |  | `act` |
| Partners | `partners` | `show_mcp_ui_06cb75f132725b4b` | `partners_list` | `groups_byGroupIdOrSlug_partners_create`, `partners_applications_approve_create`, `partners_applications_reject_create`, `partners_ban_create`, `partners_create`, `partners_deactivate_create`, `partners_links_create`, `partners_links_upsert_replace` | `act` |
| Payouts | `payouts` | `show_mcp_ui_92026d2711e8562e` | `payouts_list` |  | `act` |
| Rewards | `rewards` | `show_mcp_ui_55684e2ca2bace0a` | `rewards_list` |  | `act` |
| Shared stats pages | `dashboards` | `show_mcp_ui_21b2e2095fd38f7d` | `dashboards_list` | `dashboards_byId_delete`, `dashboards_byId_update`, `dashboards_create` | `act` |
| Tags | `tags` | `show_mcp_ui_978c2f8941354cf5` | `tags_list` | `links_create`, `tags_byId_delete`, `tags_byId_update`, `tags_create` | `act` |
| Tags (view only) | none | `show_mcp_ui_359686e028259261` | none |  | `act` |
| UTM templates | `utm` | `show_mcp_ui_39d90059cd420625` | `utm_list` | `utm_byId_delete`, `utm_byId_update`, `utm_create` | `act` |

Leave out a scope input (`query.workspaceId`, `query.projectSlug`) the user did not name: a Show fills it, or lists theirs to ask about.

The user acts in these widgets too. On an `act` widget a click runs its action; on a `record` widget it only records, and what they send is what they want done. The footer's **Send** button sends you a sentence, then a fenced `neutral-state` block whose `userActions` names the widget, its resource and what they did.

1. **Ask before guessing.** For a vague target ("this", "these", a count with no names, "between", "the row"), ask the user to click it in the widget, then press **Send**: the first and last item of a count or range; one item of a row, column or group. For a question about one item, ask them to type it. Open the widget with its Show tool if needed, then wait for their answer.
2. **A `neutral-state` block with `userActions` is the user's own actions,** sent by them or by your `_sendWhen`, answering your open question. Read its `activity` first; call its `history` only if `more` is above 0 or you need older history. An `intent.outcome` of `done`, `pending` or `waiting for approval` is handled: never redo it; `rejected (<error>)` did not run: tell the user why, and retry only if they ask; `outcome unknown` may have run, so read before redoing. Act on each block once, joining those that answer one question. On `waiting for approval`, never retry: tell the user to approve at its `review` link.
3. **Several items, fewest calls.** Take them in the app's order (the read tool's result). If two readings of a range differ, use the one the user's count fits; with no count, or no single fit, ask. Send them as ONE `op: "batch"`, `mode: "each"` call to the group listing the action tool, at most 10 calls per batch. Report every outcome; if any failed, ask before going further.
4. **No `userActions` block** (the host can't send one): read `getRecentActivity({"lanes":["widget"],"sent":false})`, or ask the user to type the items.
5. **To hear the moment the user has done something in a live widget:** when that widget is already open in this conversation (you have its `widgetSession`), set the rule on it with `updateLiveWidget({widgetSession, sendWhen})` and never open it again; otherwise pass `_sendWhen` to its Show tool: `{"say": "<what you asked, in their words>", "when": [<clauses>], "times"?: n}`.
   - `{"match": <part of an activity row>, "count"?: n}` counts this widget's activity rows that match. The fields are those the blocks carry: `event`, `componentId`, `what`, `value`, `entity` `{key, label}`, and `intent` `{tool, outcome, args}`. A composed widget's rows carry `slot`; add it to `match` to watch one side. `intent.tool` may list up to 8, any of them: to watch each edit or each delete, list every Action tool that does it, with `"outcome": "done"`; for any change, omit `tool`.
   - `{"rows": {<field>: <value>}, "count"?: n}` counts live rows. It stays true while they match: add `"times": 1` unless every later action should send.

   Every clause must hold, counted over actions since the last send. It fires each time it holds, up to `times` (default: no limit).

   A generated live widget's component ids (`<key>`: a row's key):
   - `op.<tool>`: an operation's button; `op.more`, `op.reads`: More and Other reads;
   - `form.<tool>.<field>` and `form.<tool>.submit`: a form's field and its submit;
   - `row.<tool>.<key>`: a row's button; `row.show.<key>`: its details toggle.

   Examples:
   - a component clicked: `{"match": {"componentId": "row.<tool>.<key>"}}`, with `"times": 1`;
   - every two calls of a tool: `{"match": {"intent": {"tool": "<tool>"}}, "count": 2}`;
   - every two clones done: `{"match": {"intent": {"tool": "<clone tool>", "outcome": "done"}}, "count": 2}`.

   A live Show's answer `sendWhen` lists the widget's `widgetSession` and `tools`; a native widget's `tools` are its own buttons' calls: name those in `_sendWhen`. The table's Action tools already name them: no catalog read is needed. `updateLiveWidget({widgetSession})` lists the `componentIds` the open widget renders (`componentIdsSeen: false`: not published yet; ask again a moment later or build them from the ids above). Think, then set or change the rule on the open widget with `updateLiveWidget({widgetSession, sendWhen})`; `null` removes it.

   The block arrives with `sendWhen`: continue the task from it. A check outside the app (does a page load?) is yours to run with your own fetch or browser tool; with none, say you could not check it. The setting is off unless the user or the developer turned it on; if an answer says `off_in_settings`, ask the user to press Send. Sending on its own is the owner's setting: for any ask about how clicks reach you in general or from now on ("always", "stop sending automatically", "only when I press Send"), file `mcpUi.interaction.set` (`references/agent-settings.md`), never just a reply or `updateLiveWidget`. A widget whose Resource is none has no rows: use `match`, never `rows`; `send_off` means its owner turned sending off (no Send, no rule): follow rule 4.
