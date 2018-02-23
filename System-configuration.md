The main `aleph` configuration file is `aleph.env`, which is loaded by docker-compose and can modify many aspects of system behaviour. A template for the configuration with details regarding many of the options is available in the `aleph.env.tmpl` file.

## Configuration options

* You will need to provide a value for the `ALEPH_SECRET_KEY`. A good example of a value is the output of `openssl rand -hex 24`.
* In order to send out notifications, Aleph needs to know the URL under which the web interface is mounted. Make sure to set the correct public `ALEPH_UI_URL` (if one is available).

## OAuth Credentials

Using OAuth for login is optional. Skip this section (and leave the config commented out) if you don't want to use it.

To get the OAuth credentials please visit the [Google Developers Console](https://console.developers.google.com/).
There you will need to [create an API key](https://support.google.com/googleapi/answer/6158862).
In the **Authorized redirect URIs** section, use this URL:

```
http://localhost:8080/api/2/sessions/callback/google
```

Save the client ID and the client secret as `ALEPH_OAUTH_*` values.
