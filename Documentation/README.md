WhatsApp AI Real Estate Bot — Project Documentation

1. Project Overview

AadiLabs WhatsApp AI Real Estate Bot is an AI-powered chatbot designed to assist real estate businesses in handling customer inquiries through WhatsApp.

The bot communicates with customers, understands their property requirements, answers basic questions, and collects potential lead information.

2. Problem Statement

Real estate businesses often receive customer inquiries through WhatsApp. Manually responding to every inquiry can consume time and may result in missed leads.

This project demonstrates how AI automation can help streamline customer communication and lead collection.

3. Workflow Architecture

The workflow includes the following components:

1. WhatsApp Trigger — Receives incoming customer messages.
2. IF Node — Checks whether the incoming message contains text.
3. AI Agent — Understands customer queries and generates responses.
4. Google Gemini Chat Model — Provides AI language capabilities.
5. Simple Memory — Maintains conversation context.
6. Google Sheets Tool — Saves customer lead information.
7. WhatsApp Send Message — Sends the AI-generated response to the customer.

4. Tools & Technologies

- n8n — Workflow automation
- WhatsApp Business Cloud API — Customer communication
- Google Gemini — AI responses
- Google Sheets — Lead storage
- AI Agent — Conversation handling
- Simple Memory — Conversation context

5. Lead Information Collection

The bot is designed to collect:

- Customer Name
- Location Preference
- Property Type
- Budget
- Property Requirement
- Contact Details
- Preferred Callback Time
- Lead Status

6. Lead Qualification

The AI Agent is instructed to classify potential leads into three categories:

- Hot
- Warm
- Cold

Classification is based on the customer's overall conversation and buying intent.

7. Demo Use Case

A customer sends a WhatsApp message asking about a 2 BHK flat.

The AI bot responds, asks about the preferred location and budget, and guides the customer through the inquiry process.

Relevant lead information can be saved in Google Sheets for follow-up.

8. Project Status

Status: Working Prototype

This project is a demonstration of AI-powered WhatsApp automation for real estate lead handling.

9. Important Demo Disclaimer

All builder names, property details, prices, and inventory information used in this project are sample demonstration data. They do not represent verified live property listings.

10. Developer

Developed by AadiLabs

AI Automation | n8n | WhatsApp Business Automation
