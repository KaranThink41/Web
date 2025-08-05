# HealthEdge WhatsApp Bot Implementation Guide

This document provides technical instructions for implementing the HealthEdge WhatsApp bot flow based on the specification.

## Code Structure Changes

### 1. Configuration Updates

Add the following environment variables to your configuration:

```javascript
// Configuration
const WHATSAPP_TOKEN = process.env.WHATSAPP_TOKEN || 'your_whatsapp_access_token';
const WHATSAPP_PHONE_NUMBER_ID = process.env.WHATSAPP_PHONE_NUMBER_ID || 'your_phone_number_id';
const WEBHOOK_VERIFY_TOKEN = process.env.WEBHOOK_VERIFY_TOKEN || 'your_webhook_verify_token';
const HEALTHEDGE_BUSINESS_NUMBER = '+91 92204 62705';
const HEALTHEDGE_CUSTOMER_CARE = '+91 7948515000';
```

### 2. Session Management

Create a simplified session management system:

```javascript
// Simple in-memory session store (replace with database in production)
const sessions = {};

// Session management functions
const getUserSession = (phoneNumber) => {
  if (!sessions[phoneNumber]) {
    sessions[phoneNumber] = {
      currentStep: 'welcome',
      context: {}
    };
  }
  return sessions[phoneNumber];
};

const updateUserSession = (phoneNumber, updates) => {
  const session = getUserSession(phoneNumber);
  Object.assign(session, updates);
  return session;
};
```

### 3. Message Handling Functions

Create the main message handler:

```javascript
const handleIncomingMessage = async (from, message) => {
  const session = getUserSession(from);
  
  // Handle button responses
  if (message.type === 'interactive' && message.interactive?.button_reply) {
    const buttonId = message.interactive.button_reply.id;
    await handleButtonResponse(from, buttonId, session);
    return;
  }
  
  // Handle text messages or any other input - default to welcome message
  await sendWelcomeMessage(from);
};
```

### 4. Welcome Message Function

Create a function to send the welcome message with buttons:

```javascript
const sendWelcomeMessage = async (to) => {
  const buttons = [
    {
      id: 'register',
      title: 'Register on HealthEdge'
    },
    {
      id: 'app',
      title: 'Get Healthedge App'
    },
    {
      id: 'info',
      title: 'Know more about the Program'
    },
    {
      id: 'care',
      title: 'Connect with Customer Care'
    }
  ];

  await sendInteractiveMessage(
    to,
    'HealthEdge',
    'Thank You for Connecting with HealthEdge. Please select your query so we can assist you better.',
    buttons
  );
  
  // Update session
  updateUserSession(to, {
    currentStep: 'main_menu'
  });
};
```

### 5. Button Response Handler

Implement the button response handler:

```javascript
const handleButtonResponse = async (from, buttonId, session) => {
  switch (buttonId) {
    case 'register':
      await handleRegisterButton(from);
      break;
    case 'app':
      await handleAppButton(from);
      break;
    case 'info':
      await handleInfoButton(from);
      break;
    case 'care':
      await handleCareButton(from);
      break;
    case 'back_to_menu':
      await sendWelcomeMessage(from);
      break;
    default:
      await sendWelcomeMessage(from);
  }
};
```

### 6. Individual Button Handlers

```javascript
const handleRegisterButton = async (from) => {
  await sendTextMessage(
    from, 
    "Thank you for your interest in registering with HealthEdge. Please complete your registration by clicking on the link below:\n\nhttps://docs.google.com/forms/d/e/1FAIpQLSdo9OEK96BLipC0-XdBWFEIKuUmx-763KFHaOZ-Y8GHy5Kufw/viewform?usp=header\n\nDo you need any assistance with the registration process?"
  );
  
  // Add follow-up buttons
  const buttons = [
    {
      id: 'need_reg_help',
      title: 'Yes, I need help'
    },
    {
      id: 'back_to_menu',
      title: 'Back to Main Menu'
    }
  ];
  
  await sendInteractiveMessage(
    from,
    'Registration Help',
    'Would you like assistance with registration?',
    buttons
  );
  
  updateUserSession(from, {
    currentStep: 'registration_follow_up'
  });
};

const handleAppButton = async (from) => {
  await sendTextMessage(
    from,
    "Great! You can download the HealthEdge app from the Google Play Store:\n\nhttps://play.google.com/store/apps/details?id=com.medcords.mhcpanel&hl=en_IN\n\nThe app provides exclusive tools for chemists to boost your income and manage your business efficiently."
  );
  
  // Add follow-up buttons
  const buttons = [
    {
      id: 'app_features',
      title: 'App Features'
    },
    {
      id: 'back_to_menu',
      title: 'Back to Main Menu'
    }
  ];
  
  await sendInteractiveMessage(
    from,
    'App Information',
    'Would you like to know more about the app features?',
    buttons
  );
  
  updateUserSession(from, {
    currentStep: 'app_follow_up'
  });
};

const handleInfoButton = async (from) => {
  // First send text message
  await sendTextMessage(
    from,
    "HealthEdge is Entero's exclusive chemist club designed to help you grow your business."
  );
  
  // Then send an image message with the program benefits
  await sendImageMessage(
    from,
    'https://your-server.com/images/healthedge-membership.jpg', // Replace with actual image URL
    'JOIN MEMBERSHIP\nUNLOCK YOUR OWN:\n- BRANDED APP & WEBSITE\n- POWERFUL TOOLS\n- BOOST YOUR CHEMIST INCOME LIKE NEVER BEFORE!'
  );
  
  // Add follow-up buttons
  const buttons = [
    {
      id: 'register',
      title: 'Register Now'
    },
    {
      id: 'back_to_menu',
      title: 'Back to Main Menu'
    }
  ];
  
  await sendInteractiveMessage(
    from,
    'HealthEdge Program',
    'Would you like to register for the program now?',
    buttons
  );
  
  updateUserSession(from, {
    currentStep: 'info_follow_up'
  });
};

const handleCareButton = async (from) => {
  await sendTextMessage(
    from,
    `Our customer care executive will be happy to assist you. You can reach them at ${HEALTHEDGE_CUSTOMER_CARE}.\n\nOur operating hours are:\nMonday to Saturday: 9:00 AM to 6:00 PM\n\nIs there anything specific you'd like to discuss with our customer care executive?`
  );
  
  // Add follow-up buttons
  const buttons = [
    {
      id: 'back_to_menu',
      title: 'Back to Main Menu'
    }
  ];
  
  await sendInteractiveMessage(
    from,
    'Customer Care',
    'Need anything else?',
    buttons
  );
  
  updateUserSession(from, {
    currentStep: 'care_follow_up'
  });
};
```

### 7. Add a Function to Send Images

```javascript
const sendImageMessage = async (to, imageUrl, caption = '') => {
  return sendWhatsAppMessage(to, {
    type: "image",
    image: {
      link: imageUrl,
      caption: caption
    }
  });
};
```

### 8. Webhook Endpoint Updates

Update or ensure your webhook endpoints are properly configured:

```javascript
// Webhook endpoints
app.get('/webhook', (req, res) => {
  const mode = req.query['hub.mode'];
  const token = req.query['hub.verify_token'];
  const challenge = req.query['hub.challenge'];

  if (mode === 'subscribe' && token === WEBHOOK_VERIFY_TOKEN) {
    console.log('Webhook verified');
    res.status(200).send(challenge);
  } else {
    console.error('Verification failed. Token mismatch.');
    res.sendStatus(403);
  }
});

app.post('/webhook', (req, res) => {
  try {
    console.log('Received webhook:', JSON.stringify(req.body, null, 2));
    
    const data = req.body;
    
    if (data.object === 'whatsapp_business_account') {
      if (data.entry && data.entry.length > 0) {
        const entry = data.entry[0];
        
        if (entry.changes && entry.changes.length > 0) {
          const change = entry.changes[0];
          
          if (change.value && change.value.messages && change.value.messages.length > 0) {
            const message = change.value.messages[0];
            const from = message.from;
            
            // Process message asynchronously
            handleIncomingMessage(from, message);
          }
        }
      }
    }
    
    // Return a 200 OK response immediately
    res.status(200).send('OK');
  } catch (error) {
    console.error('Error processing webhook:', error);
    res.sendStatus(500);
  }
});
```

## Implementation Steps

1. **Back up your existing code** before making changes
2. Add the new configuration variables
3. Implement the session management functions
4. Add the message handler functions for each button response
5. Update the webhook endpoints if needed
6. Test each flow thoroughly

## Testing

Test the following scenarios:
1. Initial contact - User should receive welcome message with 4 buttons
2. Each button response - Verify correct response and follow-up options
3. Follow-up interactions - Ensure proper flow navigation
4. Error handling - Test with invalid inputs

## Deployment

1. Ensure all environment variables are set
2. Deploy the updated code to your server
3. Configure your WhatsApp Business API to point to your webhook URL
4. Test the live webhook
5. Monitor initial user interactions for any issues

## Monitoring and Maintenance

1. Implement logging for all user interactions
2. Set up error notifications
3. Review user engagement metrics regularly
4. Update content as needed based on user feedback

---

**Note:** This implementation provides a starting point. You may need to adapt it further based on your specific environment and requirements.
