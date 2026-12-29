# Bright Path Academy – Student Records (installable app)

## 1. Put it on GitHub Pages
1. Create a **public** repository and unzip this file and upload all the files in it. There are no folders.
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Your app is at `https://YOUR-NAME.github.io/REPO-NAME/`.

## 2. Make a GitHub token (once)
GitHub → your profile picture → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate.
- Repository access: **Only select repositories** → pick this repository.
- Permissions → Repository permissions → **Contents: Read and write**.
- Expiration: the longest allowed. Copy the token.

## 3. Set up the admin (once)
Open the app → **Admin Panel** → *First time? Set up this device with a GitHub token*.
Paste the token and choose an admin username and password. The token is locked with your password and is never stored in plain text.
From then on, sign in with username and password only.

## 4. Use it
- **Admin → Staff access**: add staff with a username and password (regular access: records, subjects and scores only).
- Edits are kept on the device straight away. Tap **Save** to write them to GitHub (this replaces the saved records file).
- Offline or GitHub down: the app shows the copy saved on the device. Tap Save again when you are back online.
- First job: open **Subjects** and add the subject lists, then add students.

## Notes
- Records are saved in `records.json` and logins in `auth.json` in the same repository. To keep them in a different repository, set `repo:'your-data-repo'` in `GH` at the top of the script in `index.html`.
- The repository must be public so students can read results without signing in.
- Make an app with pwabuilder.com using your GitHub Pages link.
