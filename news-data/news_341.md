Starting January 5, 2027, developers registering a GitHub App or OAuth app on GitHub.com or GHE.com will lose the option to issue user access tokens that never expire. The GitHub Changelog says the new registrations will use eight-hour user tokens. Applications can exchange a refresh token for a new access token without asking the user to sign in again. Tokens that have already been issued keep their current behavior.

GitHub already enables expiration by default. Teams that opted out in development may first encounter the required refresh flow when they create a separate production registration. Login can succeed and the integration can still fail later, when a scheduled job runs after its saved access token has expired. GitHub documents an opt-in for individual authorizations through the offline_access scope, so developers can exercise that path before the cutoff.

A useful test starts with one expired access token and two workers trying to resume jobs for the same authorization. Let one worker refresh the token and save the new access and refresh tokens together. Have the other worker pick up the saved pair, then run another refresh cycle. That catches clients that keep using the previous refresh token after GitHub has replaced it.

https://blog.github.com/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/
