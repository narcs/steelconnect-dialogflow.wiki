When you run into a problem and finally fix it, share how you did it here!

- When editing a Dialogflow agent, you can go to the top-right, enter text that you would say to the bot, and click "Show JSON", which gives you some JSON you can copy and send to a locally running instance of the app to test it.
- When testing listing WANs, even though it worked locally using JSON from the Dialogflow test console and running the app via `dev_appserver.py`, I kept getting the default message from my Telegram bot. 
  - Don't forget to enable "Enable webhook call for this intent" under Fulfillment when editing the intent, otherwise the webhook won't even be called.
- To see exceptions and tracebacks in the console while running the app under `dev_appserver.py`, in `app.py` you can add `app.debug = True` under `app = Flask(__name__)`.