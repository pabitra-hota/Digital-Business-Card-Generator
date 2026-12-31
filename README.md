<p align="center"><img src="docs/banner.svg" alt="Punched card for CardForge with a QR code that opens the live site" width="640"></p>

<p align="center">
  <a href="https://pabitra-hota.github.io/Digital-Business-Card-Generator/">Live demo</a> |
  <a href="#run-it-locally">Run it locally</a> |
  <a href="#limits">Limits</a> |
  <a href="LICENSE">MIT license</a>
</p>

CardForge makes a digital business card and a QR code for it. Someone scans the code, your card opens in their phone's browser, and one tap saves you as a contact. They don't need an account or an app.

<p align="center"><img src="docs/preview.png" alt="A card opened from its QR code" width="640"></p>

## How to use it

1. Sign up, then open the link in the verification email.
2. Fill in your details and pick one of 8 themes, a font and an alignment. The preview updates as you type.
3. Press "Generate QR Code".
4. Share the code, or download the card or the QR code as a PNG.

Your cards are saved to your account and listed on the dashboard.

## How the QR code works

The whole card is packed into the link inside the QR code:

```text
card.html?data=<card details as base64 JSON>
```

`card.html` unpacks that text and draws the card, so opening a card needs no database and no login.

## Run it locally

There is nothing to install or build. Serve the folder with any static server:

```bash
git clone https://github.com/pabitra-hota/Digital-Business-Card-Generator.git
cd Digital-Business-Card-Generator
python3 -m http.server 8000
```

Open http://localhost:8000. A QR code made on localhost won't open on a phone, because the phone looks for localhost on itself.

## Use your own Firebase project

1. Create a Firebase project and turn on Email/Password sign-in and Firestore.
2. Replace the config in `js/firebase.js` with yours.
3. Add your domain under Authentication, Settings, Authorized domains.
4. Publish these Firestore rules:

```js
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /cards/{cardId} {
      allow read: if request.auth != null
                  && request.auth.uid == resource.data.userId;
      allow create: if request.auth != null
                    && request.auth.token.email_verified == true
                    && request.auth.uid == request.resource.data.userId;
    }
  }
}
```

## Files

| File | Job |
|---|---|
| `js/auth.js` | Sign up, email verification, login |
| `js/main.js` | Dashboard, themes, QR code, PNG download |
| `js/storage.js` | Saves and loads cards in Firestore |
| `js/card.js` | The page that opens from a QR code |

## Limits

- Anyone with the QR code or link can read everything on the card.
- A printed QR code can't be edited. If your details change, make a new one.
- The card form accepts only Gmail addresses.

## License

[MIT](LICENSE), by Pabitra Ranjan Hota.
