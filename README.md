# whatsapp-ai-real-estate-bot
AI-powered WhatsApp chatbot for real estate lead management using n8n.
AadiLabs – AI WhatsApp Real Estate Bot

1. Project Overview

This project is an AI-powered WhatsApp chatbot designed for real estate businesses.

It helps businesses respond to customer enquiries, understand property requirements, and capture potential leads.

2. Problem It Solves

Real estate businesses often receive customer enquiries through WhatsApp. Manually responding to every enquiry can take time and may cause missed leads.

This automation helps improve response speed and lead management.

3. Workflow Architecture

The n8n workflow contains:

1. WhatsApp Trigger – Receives incoming WhatsApp messages.
2. IF Node – Checks the incoming message conditions.
3. AI Agent – Processes customer queries and generates responses.
4. Google Gemini Chat Model – Provides AI capabilities.
5. Simple Memory – Provides conversation context.
6. Google Sheets – Appends lead information to a spreadsheet.
7. WhatsApp Send Message – Sends the AI-generated response to the customer.

4. Technologies Used

- n8n
- WhatsApp Business Cloud API
- AI Agent
- Google Gemini
- Simple Memory
- Google Sheets

5. Example Use Case

A customer asks about available 2BHK flats.

The bot responds with sample property information, asks about the preferred location and budget, and captures relevant enquiry details.

6. Business Benefits

- Faster customer responses
- Automated enquiry handling
- Better lead capture
- Reduced manual work
- Improved customer experience

7. Project Status

Working prototype tested through WhatsApp.

Note: Property names, prices and availability shown in demonstration conversations are sample/demo data and should not be treated as verified live listings.

8. Developed By

AadiLabs – AI Automation Solutions
