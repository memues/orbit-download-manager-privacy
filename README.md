# Orbit Download Manager privacy policy

**Windows app and Chrome extension** · Last updated December 26, 2026

Orbit Download Manager by omni.apps downloads files on your Windows PC. The optional Chrome extension finds media in your tabs and lets you send supported files to the app. You can view the media list without the desktop app.

> [!IMPORTANT]
> **Automatic handoff is on by default.** Orbit can send an eligible browser download’s URL and file details to the local Windows app without a separate click. Turn off **Automatic handoff** in the extension popup to keep ordinary downloads in Chrome.

[Data access](#what-orbit-reads-and-why) · [Where data goes](#where-data-goes) · [Your controls](#storage-retention-and-your-choices) · [Limited Use](#chrome-web-store-limited-use) · [Contact](#contact-the-developer)

## What Orbit reads and why

### Windows app

When you enter a download link, Orbit uses it to contact the source server and save the file in your chosen folder. Orbit checks standard Windows installation folders and application registrations for compatible browsers. It does not scan browser history or saved passwords. When browser integration is enabled, Orbit registers its local connector under your Windows account. On first interactive launch, it can open the official extension listing in each detected browser. The optional test page serves sample files on your computer using a temporary local address.

Orbit can start in the system tray at sign-in to receive downloads. You can disable startup in Windows Settings under **Apps → Startup**. To remove connector registrations for this copy, choose **Browsers → Disconnect** before uninstalling. Partial files and resume records are stored in your download folder. Microsoft handles Store licensing and payments. Orbit does not receive your card details.

### Media on websites

On HTTP and HTTPS sites you allow, Orbit checks media players, embedded frames, resource timings and network response details as pages load and play. Starting with version 1.0.3 it also checks media links, structured page data, player configuration and embedded streaming manifests. On YouTube it reads the player’s video ID, title, duration and playback quality for display only. It uses tab IDs, page and media URLs, source domains, media or page titles, file names, content types, sizes, bitrates and resolution labels to build each tab’s list and update the toolbar count. This happens even when the popup is closed.

Orbit checks the responding server’s IP address to decide whether it can inspect a streaming playlist. With Chrome DevTools open, Orbit can also read completed Network entries for media URLs, types and sizes. It does not export the full network log.

### Browser downloads

Orbit receives Chrome download events. For automatic handoff, it checks the download’s original and final URLs, referring page, file path, type, size, progress and Chrome safety status. This helps it skip unsuitable downloads. It sends only the file name from the local path to the desktop app. The extension does not run in Incognito.

### Desktop connection

Orbit checks the local connector when the extension is installed or updated, when Chrome starts, when you open an Orbit setup invitation and when the popup checks its connection. The check sends a ping and the browser family, such as Chrome.

## Where data goes

### The Orbit app on your computer

When you choose a media item or automatic handoff applies, Chrome’s native messaging channel passes the source URL, suggested file name (which may include the media title), transfer type and, when available, file size to the local Orbit connector. URLs can contain temporary access tokens. Orbit does not copy your browser cookies, passwords or authorization headers to the desktop app.

For automatic handoff, the extension pauses the Chrome download while the app checks the file. If the app accepts it, the extension cancels Chrome’s copy. Starting with version 1.0.2, Orbit also removes that specific canceled entry from Chrome’s download history. If handoff fails, the extension asks Chrome to resume and keeps its entry.

### Websites and file hosts

Opening the popup can request previously detected HLS playlists and, from version 1.0.3, DASH manifests from their source servers to find available resolutions. These checks omit cookies, credentials and the page referrer. The desktop app contacts file hosts, media servers and permitted redirect destinations to check and download files. Servers receive the requested URL and connection details, including your IP address. Plain HTTP connections lack the transport encryption provided by HTTPS.

Orbit has no publisher-operated download server, advertising service or analytics tracker. The Microsoft Store edition of the Windows app uses Microsoft’s services for licenses and purchases. The Chrome extension does not process payment details.

## Storage, retention and your choices

- **Tab records.** Media lists stay in Chrome’s session storage and clear when you navigate away, close a tab or end the browser session. Temporary handoff warnings clear when shown or when the session ends.

- **Browser settings.** Chrome stores your handoff preference locally until you change it or remove the extension. Use Chrome’s extension controls to limit site access, disable Orbit or remove it.

- **Desktop queue.** Orbit saves source URLs, file names, destinations, transfer status, setup invitation history and preferences in a file protected for your Windows user account. Queue entries remain until you remove them. For completed entries, choose **Settings → Clear list**. Use **Browsers → Disconnect** to turn off the local connector.

- **Files and history.** Removing the extension leaves the desktop queue and saved files in place. Removing an unfinished job discards its partial data after confirmation. Delete completed files in File Explorer and manage Chrome’s own download records separately.

## Chrome Web Store Limited Use

Orbit’s use and transfer of information received through Google APIs comply with the [Chrome Web Store User Data Policy and its Limited Use requirements](https://developer.chrome.com/docs/webstore/program-policies/limited-use). Orbit uses this data only to identify media and manage download transfers. It does not sell data or use it for advertising, profiling, lending or credit decisions. The extension does not provide the developer with access to read your media lists or download queue.

## Contact the developer

For privacy questions or requests, use the developer contact information on the [Orbit Download Manager listing in the Chrome Web Store](https://chromewebstore.google.com/detail/orbit-download-manager/iolbilbikecpjahnpihignjbomehkcjh). Include the app or extension version and a short description of your question. Avoid sending private download links, access tokens or passwords.
