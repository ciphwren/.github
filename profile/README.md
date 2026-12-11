<p align="center">
  <a href="https://www.ciphwren.com/"><img src="assets/banner.webp" alt="Ciphwren — your notes, not ours. Calendar, tasks, notes, bookmarks and contacts, encrypted on your device. App previews show the desktop calendar, a note in dark mode and the Android notes app." width="100%" /></a>
</p>

<p align="center">
  <strong>Your private personal workspace.</strong><br />
  Calendar, tasks, notes, bookmarks and contacts, end-to-end encrypted before they leave your device.<br />
  Use a free hosted account, or run the open-source server yourself.
</p>

<p align="center">
  <a href="https://www.ciphwren.com/"><strong>ciphwren.com</strong></a>
  &nbsp;·&nbsp;
  <a href="https://app.ciphwren.com/signup">Create a free account</a>
  &nbsp;·&nbsp;
  <a href="https://www.ciphwren.com/self-host">Host it yourself</a>
  &nbsp;·&nbsp;
  <a href="https://www.ciphwren.com/security">Security</a>
</p>

## The apps

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ciphwren/ciphwren-desktop"><img src="assets/card-desktop.webp" alt="Ciphwren Desktop" width="100%" /></a>
      <h3><a href="https://github.com/ciphwren/ciphwren-desktop">Ciphwren Desktop</a> · Linux</h3>
      Calendar, tasks, notes, bookmarks and contacts in one app. Works offline.<br />
      <a href="https://github.com/ciphwren/ciphwren-desktop/releases">Download</a> · <a href="https://ciphwren.github.io/ciphwren-desktop/">Website</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ciphwren/ciphwren-notes"><img src="assets/card-notes.webp" alt="Ciphwren Notes" width="100%" /></a>
      <h3><a href="https://github.com/ciphwren/ciphwren-notes">Ciphwren Notes</a> · Android</h3>
      Markdown notes and bookmarks. Share a link from any app to save it.<br />
      <a href="https://github.com/ciphwren/ciphwren-notes/releases">Download</a> · <a href="https://ciphwren.github.io/ciphwren-notes/">Explore the app</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ciphwren/ciphwren-android"><img src="assets/card-android.webp" alt="Ciphwren for Android" width="100%" /></a>
      <h3><a href="https://github.com/ciphwren/ciphwren-android">Ciphwren for Android</a></h3>
      Contacts, calendars and tasks, synced into your phone's own apps.<br />
      <a href="https://github.com/ciphwren/ciphwren-android/releases">Download</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ciphwren/ciphwren-web"><img src="assets/card-web.webp" alt="Ciphwren Web" width="100%" /></a>
      <h3><a href="https://github.com/ciphwren/ciphwren-web">Ciphwren Web</a> · Browser</h3>
      Contacts, calendars and tasks. Nothing to install.<br />
      <a href="https://github.com/ciphwren/ciphwren-web/releases">Download a release</a>
    </td>
  </tr>
</table>

Also: [**Ciphwren DAV**](https://github.com/ciphwren/ciphwren-dav) connects Thunderbird, GNOME, macOS and any CalDAV or CardDAV app ·
[**Ciphwren CLI**](https://github.com/ciphwren/ciphwren-cli) gives read-only access for scripts and backups ·
[**Ciphwren for iOS**](https://github.com/ciphwren/ciphwren-ios) is in the works.

## A closer look

| Calendar | Tasks |
| :---: | :---: |
| [<img src="assets/desktop-calendar.webp" alt="Ciphwren Desktop: the month view, with the chosen day's events" />](https://github.com/ciphwren/ciphwren-desktop) | [<img src="assets/desktop-tasks.webp" alt="Ciphwren Desktop: tasks by due date" />](https://github.com/ciphwren/ciphwren-desktop) |
| **Notes** | **Contacts** |
| [<img src="assets/desktop-notes.webp" alt="Ciphwren Desktop: a Markdown note in a notebook" />](https://github.com/ciphwren/ciphwren-desktop) | [<img src="assets/desktop-contacts.webp" alt="Ciphwren Desktop: a contact with its details" />](https://github.com/ciphwren/ciphwren-desktop) |

| Notes | Bookmarks | Dark mode | Android sync | Calendars |
| :---: | :---: | :---: | :---: | :---: |
| [<img src="assets/notes-notes.webp" alt="Ciphwren Notes: notes with pinned items" />](https://github.com/ciphwren/ciphwren-notes) | [<img src="assets/notes-bookmarks.webp" alt="Ciphwren Notes: bookmarks with lists and tags" />](https://github.com/ciphwren/ciphwren-notes) | [<img src="assets/notes-dark-mode.webp" alt="Ciphwren Notes in dark mode" />](https://github.com/ciphwren/ciphwren-notes) | [<img src="assets/android-account.webp" alt="Ciphwren for Android: an account with its address book, calendars and task list" />](https://github.com/ciphwren/ciphwren-android) | [<img src="assets/android-calendar.webp" alt="Ciphwren for Android: a calendar and its change journal" />](https://github.com/ciphwren/ciphwren-android) |

| Web: calendar | Web: dark mode |
| :---: | :---: |
| [<img src="assets/web-calendar.webp" alt="Ciphwren Web: the calendar" />](https://github.com/ciphwren/ciphwren-web) | [<img src="assets/web-dark-mode.webp" alt="Ciphwren Web in dark mode" />](https://github.com/ciphwren/ciphwren-web) |

## How it keeps your data yours

- **Encrypted on your device.** Everything is encrypted before it syncs. The server stores sizes and times, never content or titles.
- **Your password is the key.** Nobody can reset it, and nobody else can open your data.
- **Your choice of server.** A free hosted account at [ciphwren.com](https://www.ciphwren.com/), or [your own server](https://github.com/ciphwren/ciphwren-server) with Docker or Podman. The same apps work with both.
- **Open source, no trackers.** Every app and the server are here, built on the Etebase protocol.

## Run your own server

```sh
git clone https://github.com/ciphwren/ciphwren-server
cd ciphwren-server/deploy
docker compose up -d
```

The [self-hosting guide](https://www.ciphwren.com/self-host) walks through the rest.

## For developers

The apps build on the Etebase client libraries, kept up to date here:

| Library | Language | Used by |
| --- | --- | --- |
| [etebase-rs](https://github.com/ciphwren/etebase-rs) | Rust | the base of every binding below |
| [etebase-js](https://github.com/ciphwren/etebase-js) | TypeScript | Desktop, Notes, Web, iOS |
| [etebase-java](https://github.com/ciphwren/etebase-java) | Kotlin / Java | Ciphwren for Android |
| [etebase-py](https://github.com/ciphwren/etebase-py) | Python | Ciphwren DAV, Ciphwren CLI |
| [libetebase](https://github.com/ciphwren/libetebase) | C | |
| [etebase-csharp](https://github.com/ciphwren/etebase-csharp) | C# | |

Android libraries: [cert4android](https://github.com/ciphwren/cert4android), [vcard4android](https://github.com/ciphwren/vcard4android), [ical4android](https://github.com/ciphwren/ical4android).

---

<sub>Ciphwren is an independent project based on the work of [EteSync](https://github.com/etesync) and Etebase. It is not affiliated with, endorsed by or supported by EteSync.</sub>
