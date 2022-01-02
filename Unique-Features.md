GoIndex Extended has a lot of extra features that cannot be seen in other GoIndex variants. And also a lot of features are on their way. Here you can find what features this variant has and how they would be helpful.

## 🔎 Search Function for both Drive and Folder root types

By default, Google Drive API doesn't offer an option to search within folders that has multiple levels. That's why the search option in other GoIndex variants doesn't give results when working with folder root type. But this project uses a workaround that lets users use the search option even with folder root type.

In this method, ids of all subfolders inside the folder(which is selected as the root) are collected, encrypted and stored in a text file. Then hosted on the internet(GitHub is preferred). Since the content inside the text file is encrypted, nobody is able to read it. When someone triggers the search option, data inside the text file will be fetched and search results will be displayed.

If you need more information on how it works, here you go:

## 🗂️ Support for duplicated file and folder names

In Google Drive, folders are also treated as a kind of file type. To make the explanation clear, "files" is used to mention both files and folders.

When there are multiple files with the same name, it is not possible to access data inside each of them. Instead, it shows the same content even different files are selected. This happens because all files are accessed with an URL. When multiple files have the same name, clicking on them will take you to the same destination which has the same URL. To avoid this issue, when there are multiple files found in a directory, GoIndex Extended assigns a unique id to each file and appends that ID to the URL of them in order to identify which item is requested to access. This ID assignment is only done on the front end. So, files on your Google Drive won't be renamed.

## ⌛ Ability to force the index to load

Since this project uses Google Drive API, API limits are applied. Once the number of requests made within a time period is exceeded the API limit, API returns an error. That's why the index suddenly stops loading. if you enable this force loading feature, the index will wait until it receives a successful response from the API. That's why sometimes index site takes a little longer to load. This may minimize the loading errors but may increase the loading time.

If you are using your own client ID and secret for your index site, then this issue may not occur more often. But if you are using Rclone's Client Id, then there will be more possibility of getting this issue. Because it is already oversubscribed and thousand of requests are made using Rclone client id and secret in each second. Therefore, using your own client ID and secret for making the index site is recommended.

References:  
[What is the limit on Google Drive API usage?](https://stackoverflow.com/questions/10311969/what-is-the-limit-on-google-drive-api-usage)  
[For google suite account, gdrive, better is own client_id or build in rclone?](https://forum.rclone.org/t/for-google-suite-account-gdrive-better-is-own-client-id-or-build-in-rclone/2572)  

## 🚀 Quick actions tab

The quick action tab lets users copy URLs of desired files, open them in a new tab and download files directly. When clicking on multimedia files, the index will provide a preview instead of letting users download them. In such cases, the quick actions tab would be very helpful.

## 🔐 File id encryption

Previously File ids were stored in the front-end and the reason for it is using them to get results for search queries. Since it can expose the owner of the files, later this feature was added. This encrypts ids before sending them to the frontend.

More info: [Issues/DMCA question](https://github.com/cheems/goindex-extended/issues/24)

## 🖥️ Both Plyr and DPlayer video players

GoIndex Extended supports both Plyr and DPlayer HTML5 video players. Since Plyr cannot play video formats like FLV, DPlayer is included. And also, it is possible to assign certain video formats to a specific video player. Then others will be played with the other video player. By default, videos with FLV extension are assigned to DPlayer since they cannot be played with Plyr.

## 📃 Both VTT and SRT subtitle support

Unlike other GoIndex variants, GoIndex Extended supports both VTT and SRT subtitle formats. It lets you set the default subtitle format. But if you want a single video to use the other format, you can override the default subtitle format with the file name of the specific video.

For example, suppose you selected the VTT subtitle format as default. Then video player will check for any available VTT subtitle files before playing the video selected. But suppose one video file in your index only has SRT subtitles and the video player doesn't load it. Then the only thing you need to do is append ".sub-srt" to the file name of that video file. Then the player will identify which subtitle format it should check for and it will load the desired subtitle file.

`sample video.mp4` --> `sample video.sub-srt.mp4`

Usage of this option is well explained on this page:

## 🧾 Support for Multiple subtitles

With GoIndex Extended, you can also assign multiple subtitles to a single video file. Suppose you have multiple subtitles in different languages for a video file. Then you can specify which languages are available in the file name of the video file. Then video player will check and load all the subtitle files specified.

Example scenario:
You got subtitles for "sample video.mp4" in four different languages such that English, Dutch, Spanish and Russian, then file names of the video file and subtitles should be renamed like below.
```
sample video.mp4   ------------------->   sample video.sublang-en-nl-es-ru.mp4
english sub for sample video.srt   --->   sample video-en.srt
dutch sub for sample video.srt   ----->   sample video-nl.srt
spanish sub for sample video.srt   --->   sample video-es.srt
russian sub for sample video.srt   --->   sample video-ru.srt
```
A full explanation of the usage of this option and language codes can be found here:

## 🔢 File size in 1024 bytes system

Unlike other indexing programs, this variant shows the file sizes in the commonly used 1024 bytes system.

Reference:  
[What is the difference between a kibibyte, a kilobit, and a kilobyte?](https://superuser.com/questions/287498/what-is-the-difference-between-a-kibibyte-a-kilobit-and-a-kilobyte)

## 👥 Support for multiple (unlimited) username/password pairs

This feature lets you create multiple(unlimited) username/password pairs for a single root.

## 📚 Ability to download files of Google Workspace apps in all available formats

With this index, files created by Google workspace apps such as Google Docs, Google Sheets, Jamboard documents and etc. can be downloaded in available formats.
| Type | Available Formats |
|------|-----|
| Google Documents | docx, odt, rtf, pdf, plain text, html, html/zipped, epub  |
| Google Spreadsheets | xlsx, ods, csv, pdf, html/zipped |
| Google Presentations | pptx, odp, pdf, plain text |
| Google Drawings | pdf, jpg, png, svg |
| Google Jamboards | pdf |
|Google Apps Scripts | json |
|Google Forms | html/zipped |

## 🗃️ Ability to change the order which files are listed in

With this GoIndex, you can change the sorting method. You can sort the index by either file name or modified time.

## 📂 Ability to access/download shortcuts of files and folders

Unlike other GoIndex variants, this index lets users access content inside shortcuts created in your Google Drive.

## 🦠 Ability to download files that Google has flagged as a virus

You can make files that Google has flagged as a virus downloadable. If you need to prevent users from downloading such files, you can disable this option.

## 🗑️ Ability to download trashed files (can be disabled)

In the same way the previously mentioned option works, you can let users access files that are currently available in the trash bin. If you enable this feature, trashed files will appear in locations they were at before being deleted.

## 🔡 Support for all characters including slashes('/', '\') and emojies in file/folder names

None of the GoIndex variants available on the internet supports characters like backward/forward slashes but this one. GoIndex Extended supports all the characters including slashes, other symbols and emojis.

## 📅 Shows modified date & time in your local time

You may have already spotted that other GoIndex variants you have tried don't show the modified date and time of files in your local time. But GoIndex Extended can show the modified date and time in your local time.

***

| [← Prev](https://github.com/w3b573r/wiki/wiki/About-GoIndex-Extended) | [Next →]() |
|------|-----|