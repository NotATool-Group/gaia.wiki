Some functionalities in gAIa require emails, for example the activation email during registration, or the password recovery email.
Until we will have an email server of our own available, we will have to use some other way to send email.

One way, is simply to avoid sending emails; the activation email can be disabled with an environment variable (see `.env.template`). The password recovery can just be ignored, since it's not a core functionality.

However, for testing/debugging purposes, it's important being able to send emails.
To do so, your own email can be configured as the address used to send the email in behalf of gAIa.

If you are using gmail, this steps will allows you to set it up correctly:
- **Setup the SMTP server**

  In your `.env` file, set the following environment variables to the given values:
  
  - `CONFIRMATION_EMAIL_ENABLED=True`
  - `EMAIL_HOST=smtp.gmail.com`
  - `EMAIL_PORT=587`
  - `EMAIL_USE_TLS=True`
  - `EMAIL_USE_SSL=False`

- Set the environment variable `EMAIL_HOST_USER` to your gmail address (e.g. `EMAIL_HOST_USER=whatever@gmail.com`)
- If you do **not** have 2FA in your Google account, proceed writing your gmail password in `EMAIL_HOST_PASSWORD`.
- If you **do** have 2FA, you must generate an "app password". To do so, follow the guide [here](https://knowledge.workspace.google.com/kb/how-to-create-app-passwords-000009237). Once you have your app password, put it in `EMAIL_HOST_PASSWORD`.


Everything's ready! Run the Django server and it will be able to send emails with your gmail account! :)