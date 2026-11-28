# Tab Brain for Firebase #BuildHybridAI 2026

[Open the Devpost event](https://firebasehybridaihackathon.devpost.com/) · [Download the submission kit](https://tab-brain-demo-review.vercel.app/tab-brain-devpost-kit.zip) · [Official rules](https://firebasehybridaihackathon.devpost.com/rules)

- **Project name** Tab Brain
- **Platform** Web (Chrome)
- **Elevator pitch** Save readable text from your Chrome tabs, find it offline, and compare the excerpts you approve with Gemini.
- **Submit by** November 30, 2026 at 22:00 UTC
- **Keep judging access free and available through** December 16, 2026 at 22:00 UTC

## Form links and files

| Devpost field | Material |
| --- | --- |
| Repository | [Public Apache-2.0 repository](https://github.com/NSEVEjk0/tab-brain) |
| Try it out | [Hosted app](https://tab-brain-memory.vercel.app/) |
| Video | [Two-minute MP4](https://tab-brain-demo-review.vercel.app/tab-brain-devpost-demo.mp4) · [English captions](https://tab-brain-demo-review.vercel.app/tab-brain-captions.srt). Upload the MP4 to YouTube as **Public** and enter the resulting YouTube URL. |
| Images | [Desktop library](images/workspace-desktop.png) · [Cloud source review](images/source-review-desktop.png) · [Mobile library](images/workspace-mobile.png) |
| Test instructions | [Judge testing guide](testing-the-app.md) · [Validation results](validation.md#november-28-release-checks) |
| Chrome extension | [Extension ZIP](https://tab-brain-memory.vercel.app/downloads/tab-brain-extension.zip) · [Installation guide](get-started.md#install-the-chrome-extension) |
| Built with | Firebase AI Logic, Gemini Nano, Gemini 3.5 Flash-Lite, Firebase App Check, Chrome Extensions Manifest V3, React, TypeScript, IndexedDB, and Mozilla Readability |

**Suggested YouTube title** Tab Brain demo for Firebase #BuildHybridAI 2026

## Project description

### The problem

When you compare tools for a project, one tab has the price, another explains offline editing, and a third is worth reading later. You keep all three open because a bookmark only keeps the address. Tab Brain saves the readable text and original link, so you can close the tabs and still find the details you were looking for.

### What it does

Select the pages you want to save in the Chrome side panel. Tab Brain stores the text before offering to close saved tabs. Pinned tabs and tabs that changed after capture stay open. Search your saved reading offline, add private notes and tags, group pages into collections, or set a reminder to read something later.

When you need to compare several pages, Tab Brain shows you the question and the exact excerpts it will send. Remove any source, approve the request, and follow the numbered citations in Gemini’s answer. You can download the cited answer as a Markdown research brief.

### How it uses Firebase AI Logic

Gemini Nano runs through Firebase AI Logic on supported desktop Chrome. It summarizes one saved page and adds three topic tags on the device. Tab Brain keeps the original text searchable, including offline. When a question spans several pages, a separate Firebase AI Logic call uses Gemini 3.5 Flash-Lite in the cloud. Firebase App Check verifies the browser before the approved question and excerpts are sent. Tab Brain saves a model receipt with each completed AI result, and personal notes stay on the device.

### What was built during the hackathon

The entry includes the Chrome side panel, local library, confirmed capture and close flow, both Firebase AI Logic paths, source review, cited brief exports, and reading reminders. The first public commit was November 18. The November 28 release verified the Chrome extension download, the Gemma 4 device path and offline recall, and the redesigned desktop and mobile library. [Repository history](https://github.com/NSEVEjk0/tab-brain/commits/main/)

## Judge testing instructions

1. Open the [hosted library](https://tab-brain-memory.vercel.app/) in regular desktop Chrome. The example library opens without an account. Search for `full offline editing` and open the saved Folio passage. After the first page load, put the tab offline, reload, and repeat the search.
2. Reconnect so Chrome can download the local model. Use supported desktop Chrome with **Gemma 4 for Built-in AI** enabled at `chrome://flags/#gemma4-for-built-in-ai`. Relaunch Chrome and choose **Summarize on your device → Enable on-device AI**. Open Folio and click **Summarize locally**. Look for the summary, tags, and **Gemini Nano · on device** receipt.
3. Open **Settings & backups → Verify connection**. In **Ask my tabs**, choose **Compare my research tools**, review the excerpts, and choose **Approve & send to Gemini**. Check the timestamp and cloud receipt on the new answer, then open a citation. [Full judge guide](testing-the-app.md)
4. To test capturing and closing actual tabs, unzip the [Chrome ZIP](https://tab-brain-memory.vercel.app/downloads/tab-brain-extension.zip). In `chrome://extensions`, enable Developer mode and use **Load unpacked**. Then open two articles and follow the capture instructions in the side panel. [Extension guide](get-started.md#install-the-chrome-extension)

The project owner reported seeing a cited Gemini Flash-Lite brief after testing in regular Chrome on November 28. Separate automated Chrome sessions on November 28 received an App Check `403`. The demo includes the verified November 18 cloud result and a dated automated test. The production website offers reading-brief previews and downloads. Scheduled inbox delivery requires a separate sender and Firebase setup. [Test history](validation.md#november-28-release-checks)

## Before you submit

1. Upload the demo to YouTube as **Public** and confirm it plays while signed out. Use that YouTube URL in the video field.
2. Sign in to Devpost, select **Web (Chrome)**, fill the project fields above, and add your teammates if applicable. The rules ask entrants to disclose work reused from before the submission period if applicable.
3. Click **Submit** and confirm the entry shows as submitted. Keep the app, repository, and video accessible through the judging period. [Official rules](https://firebasehybridaihackathon.devpost.com/rules)
