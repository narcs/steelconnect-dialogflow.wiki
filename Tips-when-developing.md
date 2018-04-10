When you run into a problem and finally fix it, share how you did it here!

- When editing a Dialogflow agent, you can go to the top-right, enter text that you would say to the bot, and click "Show JSON", which gives you some JSON you can copy and send to a locally running instance of the app to test it.
- When testing listing WANs, even though it worked locally using JSON from the Dialogflow test console and running the app via `dev_appserver.py`, I kept getting the default message from my Telegram bot. 
  - Don't forget to enable "Enable webhook call for this intent" under Fulfillment when editing the intent, otherwise the webhook won't even be called.
- To see exceptions and tracebacks in the console while running the app under `dev_appserver.py`, in `app.py` you can add `app.debug = True` under `app = Flask(__name__)`.
- If you deploy to App Engine frequently, you may run into a message which says you have 15 versions and can't deploy any more. You can list uploaded versions with `gcloud app versions list` and delete them with `gcloud app versions delete <version> [version] ...`. I haven't figured out how to delete all but the latest, or delete the old one while deploying, yet.
- Use their dashboard here https://console.cloud.google.com/appengine to delete multiple versions of your app
- Use this command if you want to use only one version as this will replace the previous version `gcloud app deploy --version 1`