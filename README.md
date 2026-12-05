# Genesys Cloud CX – Salesforce CRM Integration

A demonstration project showing how a Genesys Cloud CX Architect inbound IVR can retrieve customer information from Salesforce CRM using a Genesys Cloud Data Action, then route callers based on a premium-customer flag.

## Project overview

The inbound flow reads the caller's ANI, normalizes the phone number, invokes a Salesforce Contact lookup Data Action, and evaluates the returned customer attributes.

- **Salesforce:** Contact data, External Client App and OAuth configuration.
- **Postman:** OAuth authorization and REST/SOSL API validation.
- **Genesys Cloud CX:** Salesforce integration, Data Action configuration and testing, and Architect routing.

## Architecture

The diagram below illustrates the Manav Fitness Happiness Center inbound voice experience, including caller ANI normalization, the Genesys Cloud Data Action request to Salesforce CRM, premium-customer evaluation, and the resulting queue or menu routing.

![Manav Fitness Happiness Center – Genesys Cloud CX inbound routing architecture](architecture/manav-fitness-inbound-routing-architecture.webp)


```text
Caller
  |
  v
Genesys Cloud CX – Architect inbound flow
  |
  |  Normalize Call.Ani (remove "tel:" prefix)
  v
Genesys Cloud Data Action
  |
  |  Search Salesforce Contact by phone number
  v
Salesforce CRM
  |
  |  Return Contact ID, name, mobile number,
  |  and Premium_Customer__c
  v
Genesys Cloud CX – Architect
  |
  +--> Premium customer     --> Premium queue
  |
  +--> Non-premium / no match --> General menu or queue
  |
  +--> Data Action failure or timeout --> Fallback route
```

## Screenshots and implementation walkthrough

Screenshots are grouped by platform and presented in approximate implementation order.

## 1. Salesforce – CRM and OAuth application setup

These screenshots cover the Salesforce Contact record, user setup, External Client App creation and OAuth scopes.

### 1.1 Contact record

The sample Contact record represents the customer the IVR looks up using the caller's phone number.

![Salesforce Contact record](screenshots/salesforce/01-salesforce-contact-list.webp)

### 1.2 Salesforce users

The Salesforce development org and user setup used while preparing the API integration.

![Salesforce users](screenshots/salesforce/02-salesforce-users.webp)

### 1.3 External Client Apps navigation

Navigate to Setup → Apps → External Client Apps to configure an OAuth client for API access.

![External Client Apps navigation](screenshots/salesforce/03-external-client-app-navigation.webp)

### 1.4 External Client App details

Configure the app name, API name, contact email and distribution settings.

![External Client App details](screenshots/salesforce/04-external-client-app-details.webp)

### 1.5 OAuth scopes

Set the callback URL and select the OAuth scopes required by the integration. Grant only the access the application needs.

![Salesforce OAuth scopes](screenshots/salesforce/05-oauth-scopes.webp)

## 2. Postman – Authentication and API validation

These screenshots show the Salesforce Platform APIs collection, OAuth 2.0 authorization and SOSL Contact search testing.

### 2.1 Salesforce Platform APIs collection

Use the Salesforce Platform APIs collection as the starting point for authorization and REST API testing.

![Salesforce Platform APIs collection](screenshots/postman/06-postman-salesforce-api-collection.webp)

### 2.2 Configure OAuth 2.0

Configure the authorization-code flow, Salesforce authorization and token endpoints, callback URL and client credentials. Keep credentials private.

![Postman OAuth configuration](screenshots/postman/07-postman-oauth-configuration.webp)

### 2.3 Authorize the Salesforce API client

Approve the requested permissions in the Salesforce test org as part of the Postman OAuth authorization flow.

![Salesforce OAuth consent](screenshots/postman/08-salesforce-oauth-consent.webp)

### 2.4 Search Contacts using SOSL

Search Salesforce phone fields and return the Contact fields required by the IVR.

```sql
FIND {+1XXXXXXXXXX} IN PHONE FIELDS
RETURNING Contact(
    Id,
    FirstName,
    LastName,
    MobilePhone,
    Phone,
    Premium_Customer__c
)
```

Replace the placeholder with a test number. Confirm that `Premium_Customer__c` is the actual custom field API name in your Salesforce org.

![SOSL Contact search in Postman](screenshots/postman/09-salesforce-sosl-contact-search.webp)

## 3. Genesys Cloud CX – Data Actions and Architect IVR

These screenshots show the integration architecture, Salesforce connection, Data Action setup and testing, and Architect routing logic.

### 3.1 Integration architecture

The diagram summarizes the request and response relationship between Genesys Cloud CX and Salesforce CRM.

![Integration architecture](screenshots/genesys/10-integration-architecture.webp)

### 3.2 Configure Salesforce credentials

Configure the Salesforce connection in Genesys Cloud. Store credentials securely and never commit passwords, tokens or client secrets to GitHub.

![Genesys Salesforce credentials](screenshots/genesys/11-genesys-salesforce-credentials.webp)

### 3.3 Select the Contact lookup Data Action

Choose the Salesforce integration and the action that searches for a Contact using the caller's mobile number.

![Genesys Data Action selection](screenshots/genesys/12-genesys-data-action-selection.webp)

### 3.4 Test the Data Action

Run the action with a test phone number and verify the returned Contact ID, name, mobile number and premium-customer value.

![Genesys Data Action test](screenshots/genesys/13-genesys-data-action-test.webp)

### 3.5 Starting task – normalize caller ANI

The flow removes the `tel:` prefix from `Call.Ani` before passing the phone number to the reusable task.

```text
replace(Call.Ani, "tel:", "")
```

![Architect starting task](screenshots/genesys/14-architect-starting-task.webp)

### 3.6 Premium-customer decision and routing

After a successful Data Action response, evaluate the premium-customer value. Route premium callers to the premium queue and handle failure or timeout outcomes separately.

![Architect premium routing](screenshots/genesys/15-architect-premium-routing-flow.webp)

### 3.7 Non-premium route

Callers who are not identified as premium customers continue to the general support menu or queue.

![Architect non-premium menu](screenshots/genesys/16-architect-non-premium-menu.webp)

## Key implementation points

- Normalize the caller ANI before sending it to Salesforce.
- Use a Salesforce lookup based on the caller's phone number.
- Return only the fields needed by the IVR.
- Evaluate the premium-customer flag in Architect.
- Provide separate handling for successful lookup, no match, failure and timeout.

## Security and privacy

This repository is a visual implementation walkthrough, not a deployable configuration export. Never publish real passwords, security tokens, OAuth client secrets, access tokens or customer personal information. Use test data and redact sensitive values before sharing screenshots publicly.

## Repository structure

```text
.
├── README.md
├── SECURITY.md
├── .gitignore
└── screenshots/
    ├── salesforce/
    ├── postman/
    └── genesys/
```
