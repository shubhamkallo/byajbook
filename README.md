# Byaj Book

Track every loan you give, the interest it earns, and when to collect. Works on phones, installs to the home screen, and keeps each person's ledger private.

The app is a plain website (no build step). GitHub Pages hosts it for free. Firebase handles sign in (Google, or mobile number / email with a password) and stores each user's data. Everything runs on Firebase's **free Spark plan**, no card needed.

## Files in this folder

| File | What it is |
|:--|:--|
| `index.html` | The whole app |
| `manifest.json` | Lets phones install it like an app |
| `sw.js` | Service worker: offline opening and reminder alerts |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | App icons |
| `pay-qr.png` | Your UPI QR code, shown on the Pay now screen |
| `firestore.rules` | Security rules: each user sees only their own data |
| `README.md` | This guide |

## Setup (about 30 minutes, once)

The order matters: you create your own account in the app first (step 7), then make it the admin (step 8).

You need a Google account and a GitHub account. Pick your GitHub username first, because you need it in step 4. Your app address will be `https://YOURNAME.github.io/byajbook/`.

### 1. Create the Firebase project

1. Open https://console.firebase.google.com and click **Create a project**. Name it `byajbook`. You can switch Google Analytics off.
2. On the project home page, click the **Web** icon (`</>`) to add a web app. Name it `Byaj Book`. Leave "Firebase Hosting" unticked.
3. Firebase shows a `firebaseConfig` block. Keep this page open, you need it in step 5.

### 2. Create the database

1. Left menu: **Build > Firestore Database > Create database**.
2. Location: **asia-south1 (Mumbai)**. Start in **production mode**.
3. Open the **Rules** tab, delete what is there, paste everything from `firestore.rules`, and click **Publish**.

### 3. Switch on sign in

1. Left menu: **Build > Authentication > Get started > Sign in method**.
2. **Google**: click it, switch on, choose your support email, Save.
3. **Email/Password**: click it, switch on the first toggle (Email/Password), Save. Leave "Email link" off. This powers mobile number or email login, Create account and Forgot password.
4. Optional, nicer reset emails: **Authentication > Templates > Password reset** lets you change the sender name to "Byaj Book".

Both are free. Mobile OTP is switched off for now, because it needs the Blaze plan.

### 4. Allow your website to sign in

**Authentication > Settings > Authorized domains > Add domain**, then type `YOURNAME.github.io` (your GitHub username, no `https://`, no folder).

### 5. Paste your config

Open `index.html` in any text editor (Notepad works). Near the top:

1. In `FIREBASE_CONFIG`, replace the `PASTE_...` values with the ones from step 1. Keep the quotes and commas exactly as they are.
2. Leave `ADMIN_UIDS` as it is for now. You fill it in step 8.
3. Check `UPI_ID`, `UPI_NAME`, `PRO_AMOUNT` (₹ per month) and `PRO_DAYS` (days of Pro per approved payment). To change the QR, replace `pay-qr.png` with your new QR image, same file name.
4. Optional: in `UPGRADE_LINK`, put your Razorpay subscription link, or `https://wa.me/91XXXXXXXXXX` so users can message you on WhatsApp to upgrade.
5. Save.

The Firebase config is meant to be public. It is not a password. The rules from step 2 keep everyone's data private.

### 6. Put it on GitHub Pages

1. On https://github.com click **New repository**. Name: `byajbook`. Visibility: **Public**. Create.
2. Click **uploading an existing file**, drag in all the files from this folder (not the zip itself), and click **Commit changes**.
3. Open **Settings > Pages**. Under **Build and deployment** set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, then Save.
4. Wait 1 to 2 minutes. Your app is live at `https://YOURNAME.github.io/byajbook/`.

### 7. Test it, then share it

1. Open the link on your phone. You see **Log in**. Tap **Create now** and create **your own** account (Google, or 7326813521 with an email for reset and a password).
2. Add a test loan, log out, log in again. The loan should still be there.
3. Try **Forgot password?** once to check the reset email arrives (look in spam too).
4. Install it: on Android Chrome tap **⋮ > Add to Home screen**. On iPhone Safari tap **Share > Add to Home Screen**.

### 8. Make yourself the admin

1. In the app, tap the plan badge at the top. At the bottom you see **Account ID** with a Copy button. (It's also in Firebase console > Authentication > Users > User UID.)
2. In `index.html`, replace `PASTE_YOUR_ADMIN_UID` in `ADMIN_UIDS` with that ID. Upload the new `index.html` to GitHub.
3. In `firestore.rules`, replace `PASTE_YOUR_ADMIN_UID` with the same ID. Paste the rules into Firebase (**Firestore > Rules**) and click **Publish**.
4. Reopen the app. The shield icon appears at the top. Now share the link with your friends on WhatsApp.

Do step 1 of section 7 before sharing the link, so nobody else registers your mobile number first.

## Plans and the admin panel

Every new user gets a **14 day free trial**. The badge at the top counts down by itself.

When the trial ends, the app becomes **view only**: the user still sees all their loans, but cannot add, edit, mark received or delete anything until you switch them to Pro. This is enforced by the Firebase rules, not just hidden in the app, so it cannot be bypassed.

**To manage users:** log in to your own account. The shield icon appears at the top only for the account ID in step 8. Nobody else can get your account ID's login, and Firebase refuses admin data to anyone else even if they edit the page. Tap it to open the admin panel. There you can:

1. See every user, their plan, how many loans they have, money out and interest earned.
2. Open **All loans** to see who lent to whom, how much, and the status.
3. Tap a user to change their plan: **Trial** (pick the end date), **Pro** (pick until when), or **Paused**. Use the +7 days, +1 month and +1 year buttons. Tap Save. Their phone updates within seconds.

**Payments:** users tap the plan badge, then **Pay now**. They see your QR and UPI ID, pay, and upload the payment screenshot with the UPI reference number. Users can do this even after their trial has ended.

You get a red number on the shield icon. In the admin panel, open **Payments**, tap the screenshot to see it full size, and check it against your Paytm or bank app. Then tap **Approve, +30 days Pro** (this adds 30 days to whatever Pro they already have) or **Reject**. The user's phone switches to Pro within seconds.

Always check the money actually reached your account before approving. A screenshot alone can be edited.

**Be upfront with your users.** The sign in screen tells them the admin can view accounts. Also mention it in your privacy policy, which Razorpay will ask for anyway.

## Login, sign up and forgot password

1. The app opens on **Log in**: Continue with Google, or mobile number / email with password.
2. **Don't have an account? Create now** opens sign up: name, mobile number or email, password twice. With a mobile number they also add an email, used only for password reset.
3. If the mobile number or email already has an account, they see **An account with this ... already exists** with a **Log in instead** button.
4. **Forgot password?**: they type their mobile number or email and get a reset link by email (for mobile accounts, to the email they added). They set a new password from the link and log in.

Mobile numbers are not verified by SMS until OTP is switched on, so anyone could type any number when signing up. Each number can only have one account, so create yours first.

## One device at a time

Each account can be signed in on only one device. When someone signs in on a new phone, the old phone signs itself out within seconds and shows "Your account was opened on another device". Nothing is deleted: all loans, borrowers, payments and settings stay in Firebase, and come back exactly as they were on the next sign in. Logging out also never deletes anything. In the admin panel, each user shows which device they are signed in on.

## Updating the app later

Upload the new `index.html` to the same repository (Add file > Upload files, replace). Remember to paste your Firebase config into the new file before uploading. Friends get the update the next time they open the app.

## If something goes wrong

| What you see | Fix |
|:--|:--|
| "This website is not on the authorized domains list" | Step 4: add `YOURNAME.github.io` |
| "This sign in method is not switched on" | Step 3: switch on Google and Email/Password |
| Reset email not arriving | Check spam. Gmail sometimes takes a few minutes |
| "Could not load your data" | Step 2.3: publish the rules |
| Admin panel says "Firebase refused" | Publish the latest `firestore.rules` (step 2.3) |
| No shield icon at the top | Step 8: the account ID must be in both `index.html` and `firestore.rules`, and the rules published |
| Signed out with "opened on another device" | Someone signed in to that account on another phone. Sign in again to take it back |
| Page shows the old version | Close the app fully and open again, or wait a minute after uploading |
| Accounts only save on one phone | Step 5: the Firebase config was not pasted, so the app is in demo mode |

## What is not included yet

1. **Mobile OTP.** Switch it on later: get the Blaze plan working, enable **Phone** in Sign in method, and set `PHONE_OTP_ENABLED = true` in `index.html`. The admin number 7326813521 is already allowed in the rules for OTP sign in.

2. **Reminders when the app is closed.** Right now the reminder shows when the app is opened. Alerts that arrive with the app closed need Firebase Cloud Messaging and a scheduled Cloud Function.
3. **Automatic Pro switch after payment.** For now you check payments in Razorpay and switch the user to Pro in the admin panel. Making it automatic needs a Razorpay webhook and a Cloud Function.
