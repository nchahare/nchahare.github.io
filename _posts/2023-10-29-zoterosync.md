---
title: "Zotero: How to sync files"
author: Nimesh Chahare
layout: post
date: 2023-10-29
description: Using zotfile to sync PDFs across multiple devices
tags: resources
---

I wrote this one for myself. I keep changing devices, and every time I have to set up Zotero syncing again and remember how I did it.

**Warning: don't sync your PDFs with Zotero.** People coming from Mendeley often think their PDFs get synced online for free. In Zotero, the free online storage is only 300MB. That's it. So I sync my references with Zotero, and my PDFs through my own cloud storage, for free.

Zotero keeps your references, notes and other metadata (the data) separately from the PDFs and other attachments (the files). By default, both are stored locally on your computer, and syncing is optional.

To set up syncing, make a Zotero account on their website if you don't have one. Then in Zotero, go to Edit > Preferences, and enter your account details in the Sync section. Once you have some references in your library, click the green circular arrow to sync.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/Pasted image 20231029124616.jpg" title=" " class="img-fluid rounded z-depth-1" %}
</div>

On another computer, log in with the same account, and your references and notes will appear there straight away.

But if you sync PDFs through Zotero, the 300MB goes very fast. So I only sync the data, and untick "File Syncing" in the Sync preferences.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/Pasted image 20231025084203.png" title=" " class="img-fluid rounded z-depth-1" %}
</div>

You can check how much storage you are using by logging in on zotero.org and opening your storage settings. If you already uploaded too many PDFs by mistake, there is a red button in the settings that deletes the files from the Zotero cloud. You keep the PDFs on your computer, you just can't open them from the web library anymore.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/Pasted image 20231029123629.png" title=" " class="img-fluid rounded z-depth-1" %}
</div>

For the PDFs, I use Zotfile. It keeps Zotero's sync for the data, and moves the PDFs into a folder on a cloud service you already have, like OneDrive, Google Drive or Dropbox. Download the Zotfile extension from [zotfile.com](http://zotfile.com). In Zotero, go to Tools > Add-ons, drag and drop the XPI file you downloaded, install it and restart Zotero.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/Pasted image 20231029125406.png" title=" " class="img-fluid rounded z-depth-1" %}
</div>

Then make a folder in your OneDrive (or whatever you use), for example "Zoterodb". In Zotero, go to Preferences > Advanced > Files and Folders, and set this folder as the base directory.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/Pasted image 20231029125457.jpg" title=" " class="img-fluid rounded z-depth-1" %}
</div>

Next, go to Tools > ZotFile Preferences, and choose the same "Zoterodb" folder as the custom location.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/Pasted image 20231029125557.jpg" title=" " class="img-fluid rounded z-depth-1" %}
</div>

From now on, every new PDF you add is renamed and moved into that folder automatically. For the articles you already had, select them all, right-click, go to Manage Attachments, and choose rename and move. Then all your PDFs end up in the "Zoterodb" folder.

To use the same library on a second computer, log in to your Zotero account there. The database will sync, but without the PDFs, so you won't see them attached to your articles yet. Install OneDrive on the new computer and make sure the "Zoterodb" folder is synced there too. The folder can be in a different place on each computer, that's fine. Then set it as the base directory in Preferences > Advanced > Files and Folders, and as the custom location in ZotFile Preferences, just like on the first computer.

The Zotero help page on [file syncing](https://www.zotero.org/support/preferences/sync#file_syncing) has more details. And big thanks to [this guy](https://youtu.be/MfFXQ5JYPeA?si=ctgNQkwj_--2ncnF) for teaching me Zotfile.
