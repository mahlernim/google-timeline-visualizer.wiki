# Frequently Asked Questions

**English** · [[한국어|FAQ-ko]] · [[日本語|FAQ-ja]] · [[Español|FAQ-es]] · [[Português|FAQ-pt]] · [[简体中文|FAQ-zh-CN]] · [[Français|FAQ-fr]]

- Android · [Get Timeline Visualizer Original by MahlerLab on Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)
- iPhone, iPad, or computer · [Open the web app](https://ahn-lab.org/google-timeline-visualizer/)

## What does Timeline Visualizer use?

It creates a travel animation from a Google Maps Timeline JSON export, such as `Timeline.json` or `location-history.json`. It does not use Google Photos, photo metadata, or live device location.

## Does it work on iPhone, iPad, or a computer?

Yes. Open the [web app](https://ahn-lab.org/google-timeline-visualizer/) in a supported browser. No installation is needed. On iPhone or iPad, export your Timeline from **Google Maps → profile picture → Settings → Personal content → Export Timeline data** and save the JSON in Files. To use a computer, transfer the JSON exported from your phone and select it in the web app.

MP4 creation on iPhone and iPad requires Safari 16.4 or newer with H.264 encoding support. Keep the browser tab open while creating the video. The downloadable APK is only for Android.

## What should I download for Android?

Install [Timeline Visualizer Original by MahlerLab from Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer). The Android app requires Android 8.0 or newer. Play shows whether your device and country are supported.

Alternatively, download the `.apk` from the [official GitHub release](https://github.com/mahlernim/google-timeline-visualizer/releases/latest). You do not need the source-code archives or checksum file to install it. For an APK installation, Android may ask you to allow your browser or file manager to install unknown apps. You can disable that permission again afterward.

## How do I recognize the original app?

Look for **Timeline Visualizer Original** by **MahlerLab** on [Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer). The official website is [ahn-lab.org/google-timeline-visualizer/](https://ahn-lab.org/google-timeline-visualizer/), and the source repository is [mahlernim/google-timeline-visualizer](https://github.com/mahlernim/google-timeline-visualizer).

Other apps or websites may use similar names. Check the developer and use these official links. Timeline Visualizer is independent and is not affiliated with or endorsed by Google.

## How do I export Timeline.json?

On Android, open **Phone Settings → Location → Location services → Timeline → Export Timeline data**. The exact labels may vary by phone.

On iPhone or iPad, open **Google Maps → profile picture → Settings → Personal content → Export Timeline data**.

If the menu is missing, consult [Google Maps Timeline Help](https://support.google.com/maps/answer/6258979).

## Why is my Timeline empty or missing older trips?

Timeline Visualizer can only show Timeline data you have imported. The Android Travel Journal can retain useful history from earlier imports. It cannot recreate locations from a period when Google Maps Timeline was disabled.

If history disappeared after changing or resetting a phone, first try the [Google Maps Timeline restoration guide](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.md). Restore the history in Google Maps, then export a new JSON file.

## Does it support Apple Maps or other location files?

Not currently. The supported input is a Google Maps Timeline JSON export. Apple Maps data uses a different format. Follow or comment on [the Apple Maps request](https://github.com/mahlernim/google-timeline-visualizer/issues/100) instead of opening a duplicate issue.

## Is my location history uploaded?

The Android app processes the selected JSON and creates media on the device. The web app processes them in the browser tab. The Timeline JSON, complete route, titles, frames, and generated videos are not uploaded to the developer.

The Android Travel Journal keeps imported journeys in private storage on this device. It is excluded from Android backup and device transfer. Clearing app storage or uninstalling the app removes the Journal, so keep your source exports if you may need to import them again.

Map tiles come from CARTO using OpenStreetMap data. Tile requests and normal network information can reveal the displayed map areas to CARTO. The hosted web app also uses aggregate Cloudflare Web Analytics that does not include Timeline contents or route coordinates.

Read the [Android privacy explanation](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.md) or [web privacy explanation](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md) for details.

## Can I hide home, work, or another private place?

The stable app does not include masking for home, work, or other private locations. **Hide dates** removes the date from the video overlay while keeping distance visible. It does not change the title or hide your route. Review the title and complete route in any video or image before sharing it publicly.

## What should I do if importing or video creation fails?

1. Update the Android app through [Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer) or the [official GitHub release](https://github.com/mahlernim/google-timeline-visualizer/releases/latest), depending on how you installed it. For the web app, reload the page before selecting your file again.
2. Confirm that the selected file is a Google Maps Timeline JSON export, such as `Timeline.json` or `location-history.json`, not a ZIP or an unrelated JSON file.
3. If importing succeeds but video creation fails, try a shorter date range, especially on a device with limited memory.
4. Record the app version, Android or browser version, device model, approximate JSON file size, selected date range, and exact error message.
5. Ask in [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a). Open an Issue if the problem is reproducible.

Never attach or publicly share your complete Timeline JSON. It contains sensitive location history. If a developer needs an example, provide a small redacted sample that preserves only the structure needed to reproduce the problem.

## Where should I ask a question or suggest a feature?

- Use [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a) for help and usage questions.
- Use [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas) for early suggestions.
- Use [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues) for reproducible bugs or concrete, testable feature work.

Search the Wiki, Discussions, and open or closed Issues before posting.
