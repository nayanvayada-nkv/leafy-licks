# Leafy Licks

Lucky customer counter for the Leafy Licks ice cream shop. Every 50th customer (and customer #1) eats free.

The app lives in `www/index.html`. GitHub builds it into an Android APK for you.

## Get the APK (about 10 minutes, one time)

1. Make a free account at github.com and click **New repository**. Name it `leafy-licks` and choose **Public**.
2. Upload everything in this folder to the repository. Keep the `.github` folder and the `www` folder as they are.
3. Open the **Actions** tab. The **Build APK** job starts by itself. If it does not, open **Build APK** and click **Run workflow**.
4. Wait 5 to 10 minutes for the green tick.
5. Open the **Releases** section on the repository's main page. Under **Leafy Licks APK**, download `LeafyLicks.apk`.
6. Send that download link to your partner. They open it on an Android phone and tap Install.

If Android says "Install blocked", tap Settings and allow installs from this source, then try again.

## Change the app later

Edit `www/index.html` on GitHub and save. GitHub rebuilds the APK and replaces the file in Releases.

## Things to know

- Each phone keeps its own customer count. Use one phone or tablet at the shop counter.
- Uninstalling the app or clearing its data resets the count.
- This is a test build. It is not on the Play Store.
