GoIndex Extended has a lot of extra features that cannot be seen in other GoIndex variants. And also a lot of features are on their way. Here you can find what features this variant has and how they would be helpful.

### 🔎 Search Function for both Drive and Folder root types

By default, Google Drive API doesn't offer an option to search within folders that has multiple levels. That's why search option in other GoIndex variants doesn't give results when working with folder root type. But this project uses a workaround which lets users use the search option even with folder root type.

In this method, ids of all subfolders inside the folder(which is selected as the root) are collected, encrypted and stored in a text file. Then hosted on the internet(GitHub is preferred). Since the content inside the text file is encrypted, nobody is able to read it. When someone triggers the search option, data inside the text file will be fetched and search results will be displayed.

If you need more information on how it works, here you go:

***
| [Previous](https://github.com/w3b573r/wiki/wiki/About-GoIndex-Extended) | [Next]() |
|------|-----|