# Dialogflow CX Design Specification

Agent name: ESG Sustainability Support Assistant
Region: australia-southeast1 or closest available region
Use case: sustainability incident reporting for water leaks, energy waste, recycling contamination, accessibility barriers and unsafe disposal.

## Intents
- report_incident
- ask_policy
- check_status
- accessibility_barrier
- fallback_help

## Entity / parameter design
- issue_type: water_leak, energy_waste, recycling_contamination, accessibility_barrier, unsafe_disposal, supplier_policy
- location: free text / sys.location where appropriate
- description: free text
- urgency: LOW, MEDIUM, HIGH, CRITICAL
- contact_consent: yes/no

## Conversation pages
1. Start Page
2. Issue Capture Page
3. Location and Detail Form Page
4. Urgency Decision Page
5. Confirmation or Escalation Page

## Fallback
The no-match event asks the user to rephrase using examples: "report a leak", "report blocked access" or "ask about recycling". After repeated failure, route to ESG Operations.

## Endpoint
The prototype creates a ticket record. A production version could call an Azure Function or Google Cloud Function, save the ticket to a service desk system and publish analytics to a Power BI or Looker dashboard.
