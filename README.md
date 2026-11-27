# Log Downloader

A small Windows app for reading and downloading the log files of Kubernetes pods, without typing `kubectl` commands. Pick a cluster and a namespace at the top, an app on the left, and it lists the files in that app's log folder, with **View** and **Download** on each.

**[Download LogDownloader.exe](https://github.com/NikolaCunovic/logdownloader-releases/releases/latest/download/LogDownloader.exe)** (Windows 10 and 11, always the newest version)

## What it does

- **Clusters** come from your kubeconfig files: every context is a cluster. It uses the files in `KUBECONFIG` and `~/.kube/config` at first; add more in Settings.
- **Apps** are the Deployments, StatefulSets and DaemonSets in the namespace, with their pods. The first running pod is picked; click another pod to switch.
- **Log folder** is found by itself: a volume mounted on a path with "log" in it, else the container's working folder plus `/logs`. Type another one and it's remembered for that app.
- **Files**, newest first, filtered by All, Today, Yesterday, This week, or Last week + this week, and by name.
- **View** shows the last 5,000 lines of a file (or the last 100,000), `.gz` files unpacked. Search highlights matches; Enter and Shift+Enter step through them; "Only matching lines" filters.
- **Download** one file, the ones you tick, or all shown. Files go to your download folder (`%USERPROFILE%\logdownloader` unless you change it), never overwriting anything. **Open logs folder** at the top opens it.
- **kubectl logs** for apps that only log to the console: View, Download and Previous run, per pod.

## It only reads

Log Downloader runs your own `kubectl` and only ever reads: it lists, views and copies files out of pods, and never creates, changes or deletes anything in a cluster. It uses your kubeconfig as it is, so every sign-in method that works for `kubectl` works here.

## Install

1. Download **LogDownloader.exe**. If your browser says the file "isn't commonly downloaded", choose **Keep**.
2. Put it in a folder where it can stay, for example `C:\Users\<you>\Apps\LogDownloader\`.
3. Run it. Windows may show **"Windows protected your PC"**: click **More info**, then **Run anyway**. This appears because the app isn't signed with a paid certificate.
4. If no cluster shows up, add your kubeconfig in **Settings › Kubeconfigs**. If `kubectl` isn't found, set its path in Settings.

## Your data stays on your PC

- Settings: `%APPDATA%\LogDownloader\settings.json` (kubeconfig paths, last cluster and namespace, log folders you typed, download folder, theme).
- The app talks only to your clusters, through `kubectl`. There's no account, cloud or tracking.

## Updating

Download the newest version from the link above and replace `LogDownloader.exe` (close the app first). Your settings are kept.

## Requirements

Windows 10 or 11 with the Microsoft Edge WebView2 Runtime, which Windows 11 and up-to-date Windows 10 already include. `kubectl` and a kubeconfig for your clusters. Pods need `sh` and `find` (busybox is fine); `tar` for faster downloads.
