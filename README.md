# Google Calendar & Telegram Automation

This project is an n8n workflow that connects Telegram with Google Calendar using AI.  
Users can manage their calendar events by sending text or voice messages directly in Telegram.

## How It Works

1. Telegram Trigger  
   The workflow listens for incoming text or voice messages in Telegram.

2. Voice Transcription (Optional)  
   If a voice message is received, it is automatically transcribed using OpenAI.

3. AI Agent  
   An AI agent understands the user’s intent and decides whether to create, update, delete, or retrieve calendar events.

4. Google Calendar Integration  
   Based on the request, the workflow interacts with Google Calendar to:
   - Create events
   - Update events
   - Delete events
   - List upcoming events

5. Telegram Response  
   The result is sent back to the user in Telegram as a message.

## Supported Actions

- Create new calendar events  
- Update existing events  
- Delete events  
- Get events for a specific date or time range  
- Use both text and voice commands  

## Requirements

- n8n
- Telegram Bot
- Google Calendar account
- OpenAI API key

## Use Case

This automation is ideal for:
- Managing calendars via chat
- Hands-free scheduling with voice commands
- Personal productivity automation

## Status

The workflow is currently inactive and can be enabled from the n8n dashboard.
