---
layout: default
title: Privacy Policy
permalink: /privacy/
description: How Ugarit collects, uses, shares and protects information, and how to delete it.
---

# Privacy Policy

<p class="meta">Last updated: {{ site.policy_updated }}</p>

This policy explains what information Ugarit collects, why, who we share it with, and what you can do about it.

<nav aria-label="On this page">
<ol class="toc">
  <li><a href="#who-operates-ugarit">Who operates Ugarit</a></li>
  <li><a href="#what-ugarit-is">What Ugarit is</a></li>
  <li><a href="#information-we-collect">Information we collect</a></li>
  <li><a href="#how-we-use-information">How we use information</a></li>
  <li><a href="#connected-accounts">Connected social media and other accounts</a></li>
  <li><a href="#ai-processing">AI processing</a></li>
  <li><a href="#third-party-services">Third-party services</a></li>
  <li><a href="#international-transfers">Where information is stored and processed</a></li>
  <li><a href="#retention">How long we keep information</a></li>
  <li><a href="#your-rights">Your choices and rights</a></li>
  <li><a href="#data-deletion">How to delete your data</a></li>
  <li><a href="#security">Security</a></li>
  <li><a href="#children">Children</a></li>
  <li><a href="#changes">Changes to this policy</a></li>
  <li><a href="#contact">Contact</a></li>
</ol>
</nav>

<h2 id="who-operates-ugarit">Who operates Ugarit</h2>

Ugarit is a product and brand. It is operated by **{{ site.operator_legal_name }}**, a company registered in Egypt (commercial register number {{ site.operator_registration_number }}), with its registered address at {{ site.operator_registered_address }} ("we", "us"). The operator is responsible for the personal information described in this policy.

Ugarit's website is [{{ site.website }}]({{ site.website }}). For any question about this policy or your information, write to [{{ site.privacy_email }}](mailto:{{ site.privacy_email }}).

<h2 id="what-ugarit-is">What Ugarit is</h2>

Ugarit is a software service for businesses (our "clients"). Clients use AI agents to plan and draft marketing content, review it, and publish it to accounts they connect. People at a client (their "users") sign in to use it. Our own staff use a separate administration tool to set up and support clients.

Some features described in this policy are available now and others are being added. Where a feature is not available yet, this policy says so.

<h2 id="information-we-collect">Information we collect</h2>

- **Account information:** the name, email address and role of the people who sign in to Ugarit for a client, and of our own staff. Sign-in is handled by Microsoft's identity services (see [Third-party services](#third-party-services)). We do not receive or store Ugarit sign-in passwords.
- **Business information clients give us:** the company profile (what the business does, its products, audience, markets, languages and brand voice, with samples of its own writing), its preferred terms, its organization (branches, departments and people) and documents it uploads.
- **Content:** drafts, posts, approvals and the other work the agents produce for the client.
- **Connected accounts:** when a client connects an outside account, we store the account's name and identifier at that platform, the permissions the client granted, the connection's status and history, and the access tokens the platform gives us. We never ask for or store the passwords of those accounts. See [Connected social media and other accounts](#connected-accounts).
- **Usage and billing records:** how much AI processing each client used (counts and cost, not content), prices, invoices and payments.
- **Audit and technical records:** an audit trail of important actions (who did what and when, recorded with identifiers and codes) and limited error and performance records. These records are designed not to include the content of documents, prompts or posts.

<h2 id="how-we-use-information">How we use information</h2>

- To provide the service: run the client's agents, show drafts and publish content according to the client's approval settings.
- To keep connected accounts working: renew access before it expires and check once a day that it still works.
- To bill clients for the service and the AI processing they used.
- To keep Ugarit secure: control access, keep an audit trail of important actions, and investigate problems.
- To contact clients about their account, for example when a connected account stops working.

We do not sell personal information. We do not use clients' information for advertising, and we do not use it to train AI models.

<h2 id="connected-accounts">Connected social media and other accounts</h2>

### Availability

Connecting outside accounts is being added one platform at a time. Each platform reviews and approves Ugarit before it can be used with clients' accounts, so a platform is only offered once that platform has approved Ugarit. Planned platforms are LinkedIn (organization pages), Meta (Facebook pages and Instagram professional accounts), Google Ads and Microsoft 365. This section explains how connections work for each of them.

### How connecting works (OAuth)

1. A person with authority over the client's account starts the connection from a one-time link that Ugarit staff send them (a link works once and expires after 7 days). Starting it directly from the client's Ugarit dashboard is being added.
2. They are sent to the platform's own sign-in page (for example LinkedIn's or Facebook's). They sign in there, and the platform shows exactly which permissions Ugarit asks for.
3. If they allow it, the platform gives Ugarit access tokens for that account only. Ugarit never sees or stores the password for that account.
4. Each sign-in is protected against misuse: it is tied to the client that started it, works only once, and expires after 10 minutes.

### Permissions we ask for and why

We ask only for what a feature needs. The exact permission names are shown on the platform's consent screen, and a client can always see what it granted in that platform's settings.

<div class="table-wrap">
<table>
  <thead>
    <tr><th scope="col">Platform</th><th scope="col">What we ask to do</th><th scope="col">Why</th></tr>
  </thead>
  <tbody>
    <tr><td>LinkedIn</td><td>Read the basic details of the organization pages the person manages; publish posts to the chosen page; where the client allows it, read comments on the page's posts and reply.</td><td>To publish the client's content to its page and, if enabled, help answer comments.</td></tr>
    <tr><td>Meta (Facebook and Instagram)</td><td>Read the basic details of the Facebook pages and linked Instagram professional accounts the person manages; publish posts to the chosen accounts; where the client allows it, read comments on those posts and reply.</td><td>The same as for LinkedIn.</td></tr>
    <tr><td>Google Ads</td><td>Manage campaigns in the chosen Google Ads account.</td><td>To create the campaigns the client approved. Campaigns that spend money always need a person's approval and are created paused.</td></tr>
    <tr><td>Microsoft 365</td><td>Read the signed-in person's basic profile; later, read and send email as the client allows.</td><td>To identify the connected account and, when the email features arrive, work with the client's mailbox.</td></tr>
  </tbody>
</table>
</div>

### What we retrieve

From each platform we keep the connected account's identifier and display name (for example the page's name), the permissions granted and the access tokens. When features that read engagement are enabled, we read comments on the client's own posts to show them to the client and to draft replies. We do not build profiles of the people who comment, and we do not use their information for any other purpose.

### How we use it

Ugarit publishes only to the accounts the client chose to connect, and only according to the client's approval settings. By default a person at the client approves each post before it is published. A client can turn on automatic approval for a workflow, in which case that workflow's posts are published without a separate approval. Actions that spend money, such as advertising campaigns, always need a person's approval. We do not use platform data for advertising, for profiling, or for anything unrelated to the client's own accounts.

### How access tokens are protected

Access tokens are encrypted before they are stored. Each set of tokens is encrypted with its own key, and that key is protected with a master key held in a key vault (Microsoft Azure Key Vault) that the application can use but cannot read out. Tokens are never shown to anyone, never sent to an AI model, and are designed never to appear in logs. Ugarit renews tokens before they expire and checks each connection once a day. If a platform stops accepting them, the connection is marked as needing attention and is not used until the client connects it again.

### Disconnecting and revoking access

- **In Ugarit:** open Connections and choose Disconnect. We ask the platform to cancel the tokens where it supports that, delete our copy of the tokens straight away, and stop all actions through that account.
- **At the platform:** a client can remove Ugarit's access at any time in the platform's own settings, for example LinkedIn *Settings → Data privacy → Permitted services*, Facebook *Settings → Business integrations*, or the security settings of a Google or Microsoft account. Ugarit notices at its next check and marks the connection as needing attention.
- **After disconnecting:** we keep a short record that the connection existed (the account's name and identifier, when it was connected and disconnected, and by whom) for the client's history and our audit trail. It contains no tokens. To delete that record too, see [How to delete your data](#data-deletion).

### Google

When Google services become available in Ugarit, Ugarit's use and transfer of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

<h2 id="ai-processing">AI processing</h2>

Ugarit's agents run on OpenAI models provided by Microsoft through the Azure OpenAI service, which is part of Microsoft Foundry. We do not send clients' information to any other AI provider.

- **What is sent:** for each task, the agent's instructions, the client's company profile and preferred terms, the task's inputs, and the results of any tools the agent uses. When document search becomes available, the relevant passages from the client's uploaded documents are sent too. Whole documents are not sent by default.
- **Why:** to produce drafts and results for that client only. Information from one client is never used for another client.
- **Model training:** under Microsoft's terms for the Azure OpenAI service, the information we send is not used to train OpenAI's, Microsoft's or anyone else's models.
- **Abuse monitoring:** Microsoft's terms allow it to keep prompts and results for a limited period to detect misuse of the service, under strict access controls. See Microsoft's [data, privacy and security for Azure OpenAI](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy) for details.
- **Where it runs:** see [Where information is stored and processed](#international-transfers).

<h2 id="third-party-services">Third-party services</h2>

We use the following service providers. Infrastructure providers process information **on our behalf** under their contracts with us. Platforms that a client connects **receive** the content the client publishes there, under that platform's own terms and privacy policy.

<div class="table-wrap">
<table>
  <thead>
    <tr><th scope="col">Provider</th><th scope="col">Role</th><th scope="col">What is shared and why</th><th scope="col">Status</th></tr>
  </thead>
  <tbody>
    <tr><td>Microsoft Azure</td><td>Processor: hosting, databases, file storage, key vault, monitoring</td><td>All information in Ugarit is stored and processed on Azure to run the service.</td><td>In use</td></tr>
    <tr><td>Microsoft Entra ID and Entra External ID</td><td>Processor: sign-in</td><td>Names, email addresses and sign-in details of users and staff, to let them sign in securely.</td><td>In use</td></tr>
    <tr><td>Azure OpenAI (Microsoft Foundry)</td><td>Processor: AI models</td><td>The information described in <a href="#ai-processing">AI processing</a>, to produce the agents' results.</td><td>In use</td></tr>
    <tr><td>Email provider (planned: Azure Communication Services)</td><td>Processor: service emails</td><td>Recipients' names and email addresses and the email's content, for invoices and account notices.</td><td>Planned</td></tr>
    <tr><td>LinkedIn</td><td>Connected platform</td><td>The content the client publishes, sent to the client's own page; account authorization.</td><td>Planned, after LinkedIn approves Ugarit</td></tr>
    <tr><td>Meta (Facebook and Instagram)</td><td>Connected platform</td><td>The same as LinkedIn, for the client's own Facebook pages and Instagram accounts.</td><td>Planned, after Meta approves Ugarit</td></tr>
    <tr><td>Google (Google Ads)</td><td>Connected platform</td><td>Campaign details the client approved, sent to the client's own Google Ads account.</td><td>Planned, after Google approves Ugarit</td></tr>
    <tr><td>Microsoft 365</td><td>Connected platform</td><td>The connected person's basic profile; later, email the client asks Ugarit to read or send.</td><td>Planned</td></tr>
    <tr><td>Exchange-rate service (open.er-api.com)</td><td>Data source</td><td>None: we only download daily currency rates for billing. No client or personal information is sent.</td><td>In use</td></tr>
  </tbody>
</table>
</div>

We also share information with authorities when the law requires it. We will update this list before we start using a new provider that processes personal information.

<h2 id="international-transfers">Where information is stored and processed</h2>

- **Storage:** Ugarit's databases, files, key vault and logs are kept in Microsoft Azure data centres in the **West Europe** region (the Netherlands).
- **AI processing:** to keep the service fast and available, we use Microsoft's *Global* deployments of the AI models. With these, Microsoft may process a request in any Azure region where the model is available, which can be outside Europe and outside Egypt. Microsoft's terms say that stored data stays in the geography we chose.
- **Sign-in:** Microsoft's identity services process sign-in information in the regions Microsoft uses for them.
- **Connected platforms:** LinkedIn, Meta and Google process the content published to them in their own locations, under their own terms.
- **Safeguards:** these transfers rely on our providers' contracts and data protection terms with us, including Microsoft's Products and Services Data Protection Addendum, and on the access controls described in [Security](#security).

<h2 id="retention">How long we keep information</h2>

<div class="table-wrap">
<table>
  <thead>
    <tr><th scope="col">Information</th><th scope="col">How long</th></tr>
  </thead>
  <tbody>
    <tr><td>A client's information while it uses Ugarit</td><td>For as long as the client uses Ugarit.</td></tr>
    <tr><td>Access tokens of a connected account</td><td>Deleted immediately when the account is disconnected.</td></tr>
    <tr><td>A client's information after it stops using Ugarit (routine end of service)</td><td>Deleted within 90 days after the end of the service.</td></tr>
    <tr><td>Information a user or client asks us to delete</td><td>Deleted within 30 days of a verified request. See <a href="#data-deletion">How to delete your data</a>.</td></tr>
    <tr><td>Invoices, payments and other financial and tax records</td><td>Kept separately for as long as Egyptian tax and accounting law requires, even after other information is deleted.</td></tr>
    <tr><td>Audit trail of important actions</td><td>Kept while needed for security and legal obligations. It holds identifiers and codes, not content.</td></tr>
    <tr><td>Error and performance logs</td><td>30 days.</td></tr>
    <tr><td>Backups</td><td>Database backups are replaced within hours. Deleted files and keys can be recovered for 7 days, then they are removed permanently.</td></tr>
  </tbody>
</table>
</div>

Deleted information may remain in backups until those backups expire as shown above. It is not used during that time.

<h2 id="your-rights">Your choices and rights</h2>

You can ask us to:

- **access** the personal information we hold about you;
- **correct** information that is wrong (many details can also be changed directly in Ugarit);
- **export** your information in a common format;
- **delete** your information (see [How to delete your data](#data-deletion));
- **disconnect** a connected account, or **revoke** Ugarit's access at the platform (see [Disconnecting and revoking access](#disconnecting-and-revoking-access)).

Write to [{{ site.privacy_email }}](mailto:{{ site.privacy_email }}) with your request, your name and your business's name. We may ask you to confirm your identity, and we answer within 30 days. If you use Ugarit as a user at a client, some requests may need your client's confirmation, because the client controls its own business information.

We may need to keep some information to meet legal, tax or accounting obligations, or to resolve disputes. In that case we tell you what we kept and why.

<h2 id="data-deletion">How to delete your data</h2>

- **Disconnect an account:** in Ugarit, open Connections and choose Disconnect, or remove Ugarit's access in the platform's own settings (see [Disconnecting and revoking access](#disconnecting-and-revoking-access)). We delete that account's access tokens straight away.
- **Delete your information or your business's account:** email [{{ site.privacy_email }}](mailto:{{ site.privacy_email }}) with the subject "Delete my data" and the name of your business or account. We confirm the request with you, delete the information within 30 days, and confirm by email when it is done. Financial and tax records the law requires us to keep are kept separately, and backups expire as described in [How long we keep information](#retention).

<h2 id="security">Security</h2>

- Information is encrypted in transit (HTTPS, TLS 1.2 or later) and encrypted at rest by Microsoft Azure.
- Access tokens for connected accounts are additionally encrypted, with keys protected in a key vault, as described above.
- Access inside Ugarit is limited by role and permission, and each client can only reach its own information.
- Important actions are recorded in an audit trail.
- Logs are designed to hold identifiers and codes, not the content of documents, prompts, posts or tokens.

No system is perfectly secure. If a security incident affects your personal information, we will tell you and the relevant authorities as the law requires.

<h2 id="children">Children</h2>

Ugarit is a service for businesses and is not meant for anyone under 18.

<h2 id="changes">Changes to this policy</h2>

If we change this policy, we update the date at the top of this page. If a change matters, we also tell clients before it takes effect.

<h2 id="contact">Contact</h2>

{{ site.operator_legal_name }}, operator of Ugarit<br>
{{ site.operator_registered_address }}<br>
[{{ site.privacy_email }}](mailto:{{ site.privacy_email }})
