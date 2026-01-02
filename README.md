# Daily IT Learning - n8n Workflow

This n8n workflow automatically generates and delivers daily IT learning content via Telegram. It's designed to help you learn advanced IT concepts in a beginner-friendly way, one topic at a time.

## Overview

The workflow runs on a daily schedule and uses Google Gemini AI to generate educational content about various IT topics. The generated content is then formatted and sent to your Telegram chat.

## Workflow Components

### 1. Schedule Trigger
- **Type**: `scheduleTrigger`
- **Schedule**: Runs daily at 12:00 PM (noon)
- Automatically triggers the workflow at the specified time

### 2. Basic LLM Chain
- **Type**: `chainLlm`
- **Purpose**: Generates educational IT content using AI
- **Prompt**: Asks the AI to:
  - Pick one advanced IT concept (e.g., "What is an API?" or "Java OOP principles")
  - Explain it clearly for beginners in plain, conversational English
  - Avoid markdown, headings, lists, or special formatting
  - Include at least one simple example

### 3. Google Gemini Chat Model
- **Type**: `lmChatGoogleGemini`
- **Purpose**: Provides the AI language model for content generation
- **Requirement**: Requires Google Gemini (PaLM) API credentials

### 4. Code in JavaScript
- **Type**: `code`
- **Purpose**: Formats the AI-generated text
- **Function**: Converts escaped newline characters (`\\n`) into actual line breaks for better readability in Telegram

### 5. Send a Text Message
- **Type**: `telegram`
- **Purpose**: Delivers the formatted educational content to your Telegram chat
- **Requirement**: Requires Telegram Bot API credentials

## Setup Instructions

### Prerequisites
- n8n instance (cloud or self-hosted)
- Google Gemini API key
- Telegram bot token and chat ID

### Installation Steps

1. **Import the Workflow**
   - Open your n8n instance
   - Go to Workflows → Import from File
   - Select `My workflow.json`

2. **Configure Google Gemini API**
   - Create or use an existing Google Gemini API credential
   - Add it to the "Google Gemini Chat Model" node

3. **Configure Telegram Bot**
   - Create a Telegram bot via [@BotFather](https://t.me/botfather)
   - Get your chat ID (you can use [@userinfobot](https://t.me/userinfobot))
   - Add Telegram API credentials to the "Send a text message" node
   - Update the `chatId` parameter with your chat ID

4. **Activate the Workflow**
   - Click the "Active" toggle in the workflow editor
   - The workflow will now run automatically at the scheduled time

## Customization

### Change Schedule
Edit the Schedule Trigger node to modify when the workflow runs:
- Current setting: Daily at 12:00 PM
- You can change to hourly, weekly, or custom intervals

### Modify AI Prompt
Edit the "Basic LLM Chain" node to customize the type of content generated:
- Change the IT topics focus
- Adjust the complexity level
- Modify the output format requirements

### Change Delivery Method
Replace the Telegram node with other notification channels:
- Email
- Slack
- Discord
- SMS
- Webhook to your own service

## Workflow Flow

```
Schedule Trigger (12:00 PM daily)
    ↓
Basic LLM Chain (Generate IT learning content)
    ↓
Code in JavaScript (Format text with proper line breaks)
    ↓
Send a Text Message (Deliver via Telegram)
```

## Example Output

The workflow generates conversational explanations like:

> **What is an API?**
>
> Think of an API as a waiter in a restaurant. You (the customer) want food from the kitchen, but you don't go into the kitchen yourself. Instead, you tell the waiter what you want, and the waiter brings it to you. 
>
> An API (Application Programming Interface) works the same way. It's a messenger that takes your request, tells a system what you want, and returns the response back to you.
>
> For example, when you use a weather app on your phone, the app uses an API to ask a weather service for current conditions. The API fetches that data and brings it back to display in your app.

## Troubleshooting

- **Workflow not running**: Check that the workflow is activated
- **No messages received**: Verify Telegram credentials and chat ID
- **AI not generating content**: Confirm Google Gemini API credentials are valid
- **Formatting issues**: Check the JavaScript code node for errors

## License

This workflow is provided as-is for educational purposes.

## Contributing

Feel free to modify and enhance this workflow for your learning needs!
