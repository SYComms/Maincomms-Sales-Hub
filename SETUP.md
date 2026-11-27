# Maincoms Hub: setup

A copy of the SW Telecoms Sales Hub, rebuilt for Maincoms. It works the **Maincomms** leads from SY Comms' Zoho: the Caller, Call-backs, Customers, Pipeline, Local hit list and Overview pages all work as before. The new **🔄 Zoho sync** page brings the Maincomms leads in from Zoho and sends call outcomes back.

## What the app can see in Zoho

The app only reaches **leads whose Lead Source is `Maincomms`**. This is enforced in the code, in `ZohoCRM._request` (see "MAINCOMMS DATA FENCE" in `app.py`):

- Every search (COQL) is rewritten to add `Lead_Source = 'Maincomms'`. Searches on Accounts, Contacts or any other module are refused.
- Before any update, note, email, tag or delete on a lead, Zoho has to confirm that lead is a Maincomms lead.
- New leads made by the app are always created with Lead Source Maincomms and the Maincomms tag. An update can't change a lead's Lead Source.
- The Zoho key the app asks for has no Accounts or Contacts permissions at all.

The source name is fixed in the code, not in Secrets, so nobody can widen it from the app settings.

**Keep the code repo and the Streamlit app under SY Comms' GitHub and Streamlit accounts.** Maincoms staff only need their own logins (see `[HUB_USERS]` below). Anyone who can edit the code could remove the fence.

## 1. Code repo

1. Create a new **private** repo under SY Comms, for example `SYComms/maincoms-hub`.
2. Upload everything in this folder, including the hidden `.streamlit` and `.github` folders:

```
app.py
requirements.txt
SETUP.md
.streamlit/config.toml
.github/workflows/keep-alive.yml
```

## 2. Data repo

Create a second private repo for the hub's saved data, for example `SYComms/maincoms-hub-data`. It can be empty: the app makes its `sales-hub/` folder the first time it saves.

Make a GitHub fine-grained token limited to that repo, with **Contents: Read and write**.

## 3. Deploy

Go to share.streamlit.io → **Create app** → pick the code repo, branch `main`, file `app.py`. Keep it **private**.

Then edit `APP_URL` in `.github/workflows/keep-alive.yml` to the app's address, so it stays awake.

## 4. Secrets (App settings → Secrets)

Put the main settings **above** the `[HUB_USERS]` block. TOML puts every line under a `[section]` into that section.

```
APP_PASSWORD = "a-shared-fallback-password"

# Data
GITHUB_TOKEN = "github_pat_xxxx"
GITHUB_REPO = "SYComms/maincoms-hub-data"

# Enrichment and local search (optional)
COMPANIES_HOUSE_KEY = "xxxx"
GOOGLE_PLACES_API_KEY = "xxxx"

# Zoho: give this app its own key (step 5)
ZOHO_CLIENT_ID = "1000.xxxx"
ZOHO_CLIENT_SECRET = "xxxx"
ZOHO_REFRESH_TOKEN = ""
ZOHO_WRITE_BACK = "on"          # "off" = read from Zoho only, never update it

# Branding and sender (used on emails and PDFs)
COMPANY_NAME = "Maincoms"
SENDER_EMAIL = ""               # a verified From address in Zoho
SENDER_WEBSITE = ""
SENDER_PHONE = ""
SENDER_ADDRESS = ""

# Optional: change how hub statuses map to Zoho Lead Status
# [ZOHO_STATUS_MAP]
# "No answer" = "Attempted to Contact"

[HUB_USERS]
Alex = "alexs-password"
Sam = "sams-password"
```

## 5. Connect Zoho (key helper)

1. Leave `ZOHO_REFRESH_TOKEN = ""` and open the app.
2. In the sidebar, open **Connect Zoho** and copy the scope it shows (Leads only).
3. In api-console.zoho.eu → Self Client → **Generate Code**, paste the scope, choose 10 minutes and click Create.
4. Paste the code into the sidebar helper and click **Connect Zoho**.
5. Copy the `ZOHO_REFRESH_TOKEN = "..."` line it gives you into Secrets, save, and reboot the app.

**In Zoho:** add **Maincomms** to the Lead Source picklist (Setup → Modules and Fields → Leads → Lead Source). The 18,035 leads already carry it, but until it's in the list it can't be picked in Zoho filters, and new leads from the hub may be refused.

## 6. First run

1. Log in, go to **🔄 Zoho sync**, choose **All Maincomms leads** and click **Pull from Zoho**. With about 18,000 leads this takes a few minutes.
2. Go to **📞 Caller** and start calling.
3. Later, click **Pull from Zoho** with **New and changed since the last pull** to pick up changes made in Zoho.

### How the sync behaves

- **Pull:** new Maincomms leads are added. Leads already here get blank fields filled in. Turn on **Zoho's details win** to overwrite them instead. Call history, status and appointments made here are never overwritten.
- **Status on first pull:** Attempted to Contact → No answer, Contact in Future / Contacted → Call back, Not Qualified → Not interested, Lost Lead → Lost, Junk Lead → Bad number. Everything else starts as New.
- **Push back** (when "Update Zoho as we work" is on): each call outcome adds a note to the Zoho lead and sets its Lead Status. Edits to company, contact, phone, mobile, email, website, town, postcode, job title and provider are copied too. If Zoho can't be reached, the update waits on the record. **Send waiting updates** on the sync page sends it later.
- **Prospecting:** "Add enriched firms to Zoho" is **off** by default. When on, new firms go in as Maincomms leads. Duplicate checks can only see Maincomms leads, not SY Comms' other leads or customers.
