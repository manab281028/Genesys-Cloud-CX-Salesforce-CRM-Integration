# Genesys Cloud CX – Salesforce CRM Integration

A demonstration project showcasing how Genesys Cloud CX Architect integrates with Salesforce CRM using REST APIs and Genesys Cloud Data Actions to identify customers and deliver personalized inbound call routing.

## Project Overview

This project demonstrates an end-to-end contact center integration between Genesys Cloud CX and Salesforce CRM.

When a customer calls the contact center:

1. Genesys Cloud captures the caller's phone number (ANI).
2. The phone number is normalized by removing the `tel:` prefix.
3. A Genesys Cloud Data Action invokes the Salesforce Contact lookup API.
4. Salesforce returns customer information, including the premium customer flag.
5. Genesys Architect evaluates the response and routes the caller accordingly.

### Technologies Used

- **Genesys Cloud CX:** Architect, Data Actions, IVR and ACD routing.
- **Salesforce CRM:** Contacts, External Client App and OAuth 2.0.
- **Postman:** OAuth authentication, REST API and SOSL testing.
- **API Integration:** Salesforce REST API and Genesys Cloud Data Actions.

---

## Architecture

The following architecture illustrates the inbound voice experience implemented for Manav Fitness Happiness Center.

It shows how Genesys Cloud CX communicates with Salesforce CRM, retrieves customer information and determines the appropriate routing destination.

![Manav Fitness Happiness Center – Genesys Cloud CX Inbound Routing Architecture](architecture/manav-fitness-inbound-routing-architecture.webp)

### Architecture Workflow

1. **Incoming Call:** Caller enters the Genesys Cloud CX inbound flow.
2. **Welcome Message:** Plays "Thank you for calling Manav Fitness Happiness Center."
3. **ANI Normalization:** Removes the `tel:` prefix from the caller number.
4. **Salesforce Integration:** Genesys Data Action searches for the Contact using the caller's phone number.
5. **Customer Identification:** Salesforce returns Contact details and the `Premium_Customer__c` value.
6. **Decision Logic:** Architect evaluates whether the caller is a premium customer.
7. **Call Routing:**
   - Premium customer → Premium Queue.
   - Non-premium customer → Department selection menu.
   - Data Action failure or timeout → Fallback route.

---

## Screenshots and Implementation Walkthrough

The following screenshots document the implementation process, grouped by platform.

# 1. Salesforce – CRM and OAuth Configuration

These screenshots demonstrate Salesforce Contact records, user setup, External Client App creation and OAuth configuration.

### 1.1 Salesforce Contact Record

The sample Contact record represents the customer information that the Genesys IVR retrieves using the caller's phone number.

![Salesforce Contact Record](screenshots/sales
