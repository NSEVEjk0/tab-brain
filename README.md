# Tab Brain

Save the readable text and original links from your Chrome tabs. Find a passage after closing the tab, keep notes, set a reminder, or compare selected sources with Gemini.

[Open Tab Brain](https://tab-brain-memory.vercel.app) · [Download the Chrome extension](https://tab-brain-memory.vercel.app/downloads/tab-brain-extension.zip) · [Watch the two-minute demo](https://tab-brain-demo-review.vercel.app/) · [Judge testing guide](docs/testing-the-app.md)

![Tab Brain’s library with saved pages and collections](docs/images/workspace-desktop.png)

## Why tabs pile up

You're comparing four tools for a project. One page has the price, another explains how offline editing works, and a third is worth reading later. A bookmark keeps the address. You still have to reopen the page and find the passage that mattered.

Tab Brain saves readable text, your notes, and the original link in a library on your device. Close the tabs after the extension confirms the save. When you come back, search for a phrase you remember or set a reminder for the page you want to finish.

## Try it in Chrome

1. Open the website in regular desktop Chrome. Search the sample library for `full offline editing` and open the saved Folio passage. You can also add your own title, URL, and text through **Save a page**.
2. Choose **Summarize on your device** and follow the Chrome setup. Open a saved page and choose **Summarize locally** to see the Gemini Nano receipt, summary, and tags.
3. Choose **Compare saved sources → Compare my research tools**. Review the sample excerpts, approve the request, and follow a citation from the fresh answer.
4. To save actual browser tabs, [load the Chrome extension](docs/get-started.md#install-the-chrome-extension), open its side panel, and choose **Snap all open tabs**. Select the pages you want and check the save receipt before closing them.

[Step-by-step testing guide](docs/testing-the-app.md) · [Install and run from source](docs/get-started.md)

## Features

| Feature | What you can do |
| --- | --- |
| Capture and close tabs | In the Chrome side panel, choose a single page or select from the readable tabs. Close eligible tabs after the save succeeds. Pinned tabs and tabs that changed after capture stay open. |
| Save on the web | Paste a title, original URL, and page text. Read the saved text alongside its capture date, excerpts, and a link to the original source. |
| Read and search offline | Reload the library offline after its first online load. Search saved text, titles, summaries, tags, and notes. |
| Organize saved pages | Edit private notes and tags, group pages into collections, and use favorites and recently saved. Archive, restore, or delete pages. Switch between grid, list, and topic views. |
| Remember what to read | Mark pages read or unread. Set, reschedule, or remove reminders. See due, upcoming, and unread pages in **Return visits**, enable browser notifications, or download a calendar event. |
| Summarize on your device | On supported desktop Chrome, use Gemini Nano to add a two-sentence summary and three tags. The original text remains available. |
| Compare with Gemini | Review and approve the excerpts for a cloud question. Open numbered citations, check what the sources leave unanswered, revisit recent answers, or download a cited Markdown brief. |
| Preview a reading brief | Choose the saved page titles and links to include, add optional short summaries or dates, and download the preview as HTML. |
| Move your library | Export saved pages, notes, reading status, reminders, and collections as a JSON backup. Import them into the website or extension. |
| Change appearance | Switch between light and dark mode. Tab Brain remembers the choice in that browser. |

[Detailed feature guide](docs/features.md) · [Example workflows](docs/use-cases.md)

## How Firebase fits

Firebase AI Logic gives Tab Brain one SDK for Chrome's on-device Gemini Nano and a cloud Gemini model. Each task uses a fixed inference mode so a local summary stays on the device.

**When you request a local summary**, Firebase AI Logic calls Gemini Nano in Chrome with `ONLY_ON_DEVICE`. Tab Brain keeps the original text and shows a model receipt when the SDK confirms that the summary ran on the device. You can keep saving and searching excerpts while Chrome’s model is unavailable.

**When you compare pages**, Firebase AI Logic uses Gemini 3.5 Flash-Lite with `ONLY_IN_CLOUD`. You review the question and excerpts for up to eight sources. Firebase App Check verifies the browser before Tab Brain sends the approved copy. Personal notes stay in your library. Each completed answer keeps its model receipt, source links, and capture dates.

[Model implementation](src/ai.ts) · [How it works](docs/architecture.md) · [Firebase and Chrome setup](docs/firebase-setup.md) · [Test results](docs/validation.md)

## Browser and service requirements

- The website and extension each keep a local library in IndexedDB. Use a backup to move saved reading between them. The web library and sample flow open without an account.
- Gemini Nano 4 needs supported desktop Chrome, **Gemma 4 for Built-in AI** enabled, and the initial model download. The extension itself requires desktop Chrome 139 or later.
- The hosted website comes with a Firebase cloud connection. Cloud comparisons require internet access and App Check verification. Local builds and unpacked extensions can be connected to a separate Firebase project.
- The public deployment offers offline reading-brief previews and downloads. Scheduled inbox delivery is an optional backend that requires a verified sender and Firebase setup.

[Data and backups](docs/privacy.md) · [Email setup](docs/email-setup.md)

## Run it locally

Use Node 24 and Python 3.

```sh
npm ci
npm run dev
```

`npm run build` builds the website, the unpacked extension, and both download bundles. `npm test` runs the unit tests. [Install the extension or run the browser checks](docs/get-started.md).

[Apache-2.0 license](LICENSE) · [Devpost submission materials](docs/submission.md)
