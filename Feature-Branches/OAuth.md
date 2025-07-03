> In this branch, the `username` and `password` fields in the `users` table have been made _optional_, with the default value set to `NULL`

## New Environment

| **Variable**                | **Description**                                                                   | **Example Value**                                    | **Actions secrets and variables** |
| --------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------- | --------------------------------- |
| **Auth Provider: Google**   |                                                                                   |                                                      |                                   |
| `GOOGLE_CLIENT_ID`          | The client ID obtained from Google Cloud Console for OAuth2.0 authentication      | `1234567890-abc123def456.apps.googleusercontent.com` | `secret`                          |
| `GOOGLE_CLIENT_SECRET`      | The secret key used along with the client ID to authenticate your app with Google | `GOCSPX-abcdEfGhIjKlMnOpQrStUvWxYz123456`            | `secret`                          |
| `GOOGLE_REDIRECT_URI`       | The redirect URL where Google sends the user after successful authentication      | `https://yourdomain.com/oauth/google/callback`       | `secret`                          |
| **Auth Provider: Facebook** |                                                                                   |                                                      |                                   |
| `FACEBOOK_APP_ID`           | The App ID from the Facebook application registered via Facebook for Developers   | `123456789012345`                                    | `secret`                          |
| `FACEBOOK_APP_SECRET`       | The App secret used to authenticate your app with Facebook                        | `abcdef1234567890abcdef1234567890`                   | `secret`                          |
| `FACEBOOK_REDIRECT_URI`     | The redirect URL where Facebook sends the user after successful authentication    | `https://yourdomain.com/oauth/facebook/callback`     | `secret`                          |
