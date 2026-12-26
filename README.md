# New Hope

A text message bot that keeps you company. You text it, and it answers with something kind. It also has menu options for jokes, quotes, advice, ideas for when you're bored and a crisis line.

Built in April 2022 with Python, Flask, Twilio and TextBlob. It isn't running anywhere today.

**This is a hobby project, not a crisis service.** If you or someone else needs help now, find a line in your country at [findahelpline.com](https://findahelpline.com/).

## Run it

You need Python 3 and a [Twilio](https://www.twilio.com/) account with a phone number.

```
git clone https://github.com/Am1r8/New-hope
cd New-hope
pip install flask twilio textblob
```

Set three environment variables: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` and `TWILIO_PHONE_NUMBER`. Then:

```
python Script.py
```

It starts a web server on port 9090, open to your whole network. In Twilio, point your number's incoming message webhook at `/sms` on that server. Twilio has to be able to reach it from the internet.

In December 2026 the replies were tested without Twilio. Sending real texts was not.

Check the crisis line number in `Script.py` before you let anyone use this. It's from 2022.

Amir Soleimanian
