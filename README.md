# WhatsApp Bot for Pharmacy Services

A WhatsApp bot for browsing medicines, uploading prescriptions, viewing cart, and placing orders using Node.js and Express.

## Features

- Browse medicine categories
- Search for medicines
- Upload prescriptions
- Add items to cart
- Place orders
- View order history
- Integration with Django backend API

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- A WhatsApp Business API account
- Django backend server running

## Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   cd whatsapp_flow/single_hook
   ```

2. Install dependencies:
   ```
   cd whatsappbot
   npm install
   ```

## Configuration

Create a `.env` file in the whatsappbot directory with the following variables:

```
PORT=3000
WHATSAPP_TOKEN=your_whatsapp_access_token
WHATSAPP_PHONE_NUMBER_ID=your_phone_number_id
WEBHOOK_VERIFY_TOKEN=WkLp!9x#Zq7$Hj2@Mv_d
DJANGO_BASE_URL=http://localhost:8000/api/pharmacy
```

Replace the placeholder values with your actual credentials.

## Running the Application

Start the server:

```
cd whatsappbot
npm start
```

For development with auto-restart:

```
npm run dev
```

The server will start on port 3000 (or the port specified in your .env file).

## Webhook Setup

To receive WhatsApp messages, you need to set up a webhook:

1. Make your server publicly accessible (using ngrok or similar)
2. Configure your WhatsApp Business API to send webhooks to `https://your-domain.com/webhook`
3. Use the WEBHOOK_VERIFY_TOKEN from your .env file for verification

## API Endpoints

- `GET /webhook`: For WhatsApp webhook verification
- `POST /webhook`: Receives WhatsApp messages and events

## License

[MIT License](LICENSE)
