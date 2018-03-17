Welcome to the steelconnect-dialogflow wiki!

Here's my understanding so far of how this whole system works:
- You set up DialogFlow with a webhook pointing to a running instance of this app.
- Whenever DialogFlow receives a message from somewhere (eg. Telegram bot), it decodes it into intent, objects, etc., then sends a HTTP POST to this app with the decoded information.
- This app then interacts with the SteelConnect REST API and carries out the specified action.
- This app then sends a response back to DialogFlow with what to say back to the user and probably other stuff.