# HealthEdge WhatsApp Bot Specification

## Overview
This document outlines the specifications for the HealthEdge WhatsApp chatbot flow. The bot will provide an interactive interface for users to engage with HealthEdge services through WhatsApp.

## Business Information
- Business Name: HealthEdge
- WhatsApp Business Number: +91 92204 62705
- Customer Care Number: +91 7948515000

## Bot Flow

### 1. Initial Contact
When a user sends any message to the WhatsApp number, the bot responds with:

```
Thank You for Connecting with HealthEdge. Please select your query so we can assist you better.
```

Along with this message, the following buttons will be displayed:
1. Register on HealthEdge
2. Get Healthedge App
3. Know more about the Program
4. Connect with Customer Care Executive

### 2. Button Responses

#### Button 1: Register on HealthEdge
When selected, the bot sends:
```
Thank you for your interest in registering with HealthEdge. Please complete your registration by clicking on the link below:
```
- Link: [Register Now](https://docs.google.com/forms/d/e/1FAIpQLSdo9OEK96BLipC0-XdBWFEIKuUmx-763KFHaOZ-Y8GHy5Kufw/viewform?usp=header)
- Follow-up: "Do you need any assistance with the registration process?"

#### Button 2: Get Healthedge App
When selected, the bot sends:
```
Great! You can download the HealthEdge app from the Google Play Store:
```
- Link: [Download HealthEdge App](https://play.google.com/store/apps/details?id=com.medcords.mhcpanel&hl=en_IN)
- Additional information: "The app provides exclusive tools for chemists to boost your income and manage your business efficiently."
- Follow-up: "Would you like to know more about the app features?"

#### Button 3: Know more about the Program
When selected, the bot sends:
```
HealthEdge is Entero's exclusive chemist club designed to help you grow your business.
```
- Image: Send the membership benefits image
- Details about the program:
  ```
  JOIN MEMBERSHIP
  UNLOCK YOUR OWN:
  - BRANDED APP & WEBSITE
  - POWERFUL TOOLS
  - BOOST YOUR CHEMIST INCOME LIKE NEVER BEFORE!
  ```
- Follow-up: "Would you like to register for the program now?"

#### Button 4: Connect with Customer Care Executive
When selected, the bot sends:
```
Our customer care executive will be happy to assist you. You can reach them at +91 7948515000.

Our operating hours are:
Monday to Saturday: 9:00 AM to 6:00 PM
```
- Follow-up: "Is there anything specific you'd like to discuss with our customer care executive?"

### 3. User Follow-up Responses

For all button interactions, provide appropriate follow-up responses based on user queries and direct them to the appropriate next steps or back to the main menu.

## Technical Requirements

### WhatsApp Business API Integration
- Use the WhatsApp Business API for sending and receiving messages
- Configure webhooks to receive user messages
- Implement message templates for consistent formatting

### Button Implementation
- Use interactive message templates with buttons
- Ensure proper tracking of button clicks
- Maintain session context for follow-up messages

### Media Handling
- Support sending images (especially for program information)
- Optimize images for WhatsApp delivery
- Ensure proper formatting of links and buttons

### Error Handling
- Implement fallback responses for unrecognized messages
- Handle timeout scenarios
- Provide clear error messages when needed

### Logging and Analytics
- Log all interactions for future analysis
- Track button click rates
- Monitor user engagement and drop-off points

## Implementation Plan

### Phase 1: Setup and Configuration
- Set up WhatsApp Business API
- Configure webhooks
- Implement basic message handling

### Phase 2: Core Functionality
- Implement welcome message
- Set up the four main buttons
- Program responses for each button

### Phase 3: Enhanced Features
- Add follow-up message handling
- Implement media sharing
- Fine-tune user experience

### Phase 4: Testing and Deployment
- Test all user journeys
- Verify link functionality
- Deploy to production

## Maintenance
- Regular monitoring of system performance
- Updating response content as needed
- Analyzing user interaction data for improvements
