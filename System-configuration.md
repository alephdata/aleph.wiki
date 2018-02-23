
You will need to provide a value for the `ALEPH_SECRET_KEY`. A good example of a value is the output of `openssl rand -hex 24`.

### OAuth

Using OAuth for login is optional. Skip this section (and leave the config commented out) if you don't want to use it.

To get the OAuth credentials please visit the [Google Developers Console](https://console.developers.google.com/).
There you will need to [create an API key](https://support.google.com/googleapi/answer/6158862).
In the **Authorized redirect URIs** section, use this URL:

```
http://localhost:8080/api/2/sessions/callback/google
```

Save the client ID and the client secret as `ALEPH_OAUTH_*` values.

