# identity-extension-app

An extension project for [connect-id](https://github.com/dimagi/connect-id), the PersonalID
server.

This is the PersonalID identity app (`com.dimagi.connectid.identity`): an Android app that
captures biometrics on the device and seals them so that only the identity vault can read them.
Palm is the first modality.

CommCare calls the app from a form when a person needs to enrol or be checked. The app captures,
turns the capture into a template on the device, seals it, and hands it back to CommCare to send
on. The app has no network access of its own, and the biometric models it uses reach it through
CommCare.

## Related repos

- [connect-id](https://github.com/dimagi/connect-id): the PersonalID server.
- [identity-protocols](https://github.com/dimagi/identity-protocols): the shared message formats
  and test vectors.
- [identity-vault](https://github.com/dimagi/identity-vault): the isolated service that stores
  templates and does the matching.
- [commcare-android](https://github.com/dimagi/commcare-android): CommCare, which calls this app.

## Status

Early development. Nothing here is ready for use yet.
