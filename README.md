> [!WARNING]
> **This software is fully AI-coded.** AI makes new features and fixes possible faster, but the code may contain hidden bugs or security problems. Please test it before you rely on it and keep backups of important data.

# RSS Reader Advanced

## 🔍 Overview

RSS Reader Advanced is a clean, modern Android RSS/Atom feed reader built as a ready-to-use Android Studio project. It lets you subscribe to any number of feeds, organize them as sources, browse all articles in one place, and keep your favorite items for later. It ships with handy extras like OPML import/export, article search, mark-all-as-read, background refresh with notifications, predefined feeds to get started quickly, dark mode, and localization into many languages. There is a single version, and every feature is included. All you need is Android Studio installed on your system, and you can quickly make the necessary changes.

> [!TIP]
> No new features are currently planned for this project. However, users are welcome to create issues or feature requests, which will be reviewed and responded to within 1–3 weeks.

![Screenshot](./_screenshots/demo3.png)

### Installation and Updates

You don't need to compile the project to use the app. RSS Reader Advanced is available in the [Suitefish Store](https://store.suitefish.com), a free software store without ads or tracking. There are two ways to install it from there:

- **Suitefish app for Android (recommended)**: Install the [Suitefish client](https://store.suitefish.com/#android) (Android 7.0 or newer) and keep the default server. Tap "Sync catalog" in the Store tab, open RSS Reader Advanced and tap "Download & install". For updates, tap "Check for updates" in the Installed tab. If a newer version is available, the app is marked with "Update": open it, tap "Update", and the client downloads and installs it for you.
- **Store website**: Open the [RSS Reader Advanced store page](https://store.suitefish.com/item.php?id=8) on your device, download the APK and open it. The website does not update installed apps, so use the Suitefish app if you want to be shown new versions.

Android asks you to allow installs from this source the first time, and to confirm each installation or update.

> [!NOTE]
> Since version 1.0.2 there is only one version, and every feature is included. The former free (Lite) version is no longer updated. To switch, export your feeds (OPML) in the Lite app, import them in this app, and uninstall the Lite app.

### Requirements for Compilation

This software is developed using Android Studio, and we recommend using this development environment to modify the source code and compile the project. You can simply import the source folder into Android Studio.

### Modifying the Source Code

To customize the app for your specific needs, follow these steps:

1. Adjust the app name, texts and developer information in the following file (translations are in the `values-*` folders next to it):
   "app\src\main\res\values\strings.xml"

2. If necessary, replace the default app image by replacing the image files located in:
   "app\src\main\res/"

3. If you intend to publish your own build, remember to update the application ID and namespace in the Gradle files. Using the same App-ID as another app may result in conflicts when installing them on devices simultaneously!

## 📖 Documentation

The following documentation is intended for both end-users and developers.


| **Description**                                                       | **Link**                                                                                         |
|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Access the online documentation for this project. | [https://bugfishtm.github.io/android-advanced-rss-reader/index.html](https://bugfishtm.github.io/android-advanced-rss-reader/index.html)  |
| If you'd prefer to access the documentation locally, you can find it at. | [./docs/index.html](./docs/index.html) |


## ❓ Support Channels

If you encounter any issues or have questions while using this software, feel free to contact us:

- **GitHub Issues** is the main platform for reporting bugs, asking questions, or submitting feature requests: [https://github.com/bugfishtm/android-advanced-rss-reader/issues](https://github.com/bugfishtm/android-advanced-rss-reader/issues)
- **Discord Community** is available for live discussions, support, and connecting with other users: [Join us on Discord](https://discord.com/invite/xCj7AEMmye)  
- **Email support** is recommended only for urgent security-related issues: [security@bugfish.eu](mailto:security@bugfish.eu)

## 📢 Spread the Word

Help us grow by sharing this project with others! You can:  

* **Tweet about it** – Share your thoughts on [Twitter/X](https://twitter.com) and link us!  
* **Post on LinkedIn** – Let your professional network know about this project on [LinkedIn](https://www.linkedin.com).  
* **Share on Reddit** – Talk about it in relevant subreddits like [r/programming](https://www.reddit.com/r/programming/) or [r/opensource](https://www.reddit.com/r/opensource/).  
* **Tell Your Community** – Spread the word in Discord servers, Slack groups, and forums.  

## 📁 Repository Structure 

This table provides an overview of key files and folders related to the repository. Click on the links to access each file for more detailed information. If certain folders are missing from the repository, they are irrelevant to this project.

|Document Type|Description|
|----|-----|
| .github | Folder with github setup files. |
| [.github/CODE_OF_CONDUCT.md](./.github/CODE_OF_CONDUCT.md) | The community guidelines. |
| _changelogs | Folder for changelogs. |
| _releases | Folder for releases. |
| _screenshot | Folder with app screenshots. |
| _source | Folder with the Android application source code. |
| docs | Folder for the documentation. | 
| .gitattributes | Repository setting file. Only for development purposes. |
| .gitignore | Repository ignore file. Only for development purposes. |
| README.md | Readme of this project. You are currently looking at this file. |
| repository_reset.bat | File to reset this repository. Only for development purposes. |
| repository_update.bat | File to update this repository. Only for development purposes. |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Information for contributors. | 
| [CHANGELOG.md](CHANGELOG.md) | Information about changelogs. | 
| [SECURITY.md](SECURITY.md) | How to handle security issues. |
| [LICENSE.md](LICENSE.md) | License of this project. |

## 📑 Changelog Information

Refer to the `_changelogs` folder for detailed insights into the changes made across different versions. The changelogs are available in **HTML format** within this folder, providing a structured record of updates, modifications, and improvements over time. Additionally, **GitHub Releases** follow the same structure and also include these changelogs for easy reference.

## 🤝 Community Guidelines

We’re on a mission to create groundbreaking solutions, pushing the boundaries of technology. By being here, you’re an integral part of that journey. 

**Positive Guidelines:**
- Be kind, empathetic, and respectful in all interactions.
- Engage thoughtfully, offering constructive, solution-oriented feedback.
- Foster an environment of collaboration, support, and mutual respect.

**Unacceptable Behavior:**
- Harassment, hate speech, or offensive language.
- Personal attacks, discrimination, or any form of bullying.
- Sharing private or sensitive information without explicit consent.

Let’s collaborate, inspire one another, and build something extraordinary together!

## 🛡️ Warranty and Security

I take security seriously and appreciate responsible disclosure. If you discover a vulnerability, please follow these steps:

- **Do not** report it via public GitHub issues or discussions. Instead, please contact the [security@bugfish.eu](mailto:security@bugfish.eu) email address directly.   
- Provide as much detail as possible, including a description of the issue, steps to reproduce it, and its potential impact.  

I aim to acknowledge reports within **2–4 weeks** and will update you on our progress once the issue is verified and addressed.

This software is provided as-is, without any guarantees of security, reliability, or fitness for any particular purpose. We do not take responsibility for any damage, data loss, security breaches, or other issues that may arise from using this software. By using this software, you agree that We are not liable for any direct, indirect, incidental, or consequential damages. Use it at your own risk.

## 📜 License Information

The license for this software can be found in the [LICENSE.md](LICENSE.md) file. Third-party licenses are located in the ./_licenses folder. The software may also include additional licensed software or libraries.

🐟 Bugfish 
