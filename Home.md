## Overview
This Wiki section provides detailed information for academic researchers who consider using DearScholar to collect data *and* potential contributors who want to help to improve DearScholar. The [Readme file](https://github.com/pmkruyen/dearscholar/blob/master/readme.md) provides general information.

## Framework
DearScholar has been built using [Apache Cordova](https://cordova.apache.org/), and [Framework7 (v5.4.1)](https://framework7.io) by Vladimir Kharlampidi and his team. Next to several general Cordova plugins, DearScholar uses [fingerprint-aio](https://github.com/NiklasMerz/cordova-plugin-fingerprint-aio) to enable Touch ID and Face Recognition, [sqlite-evcore-extbuild-free](https://www.npmjs.com/package/cordova-sqlite-evcore-extbuild-free) to use sqlite tables, and [cordova-plugin-ionic-webview](https://github.com/ionic-team/cordova-plugin-ionic-webview) to replace UIWebView with WKWebView.

## Interested in contributing to DearScholar?
Super cool. Read the following pages in this Wiki. Help with issues marked with 🚸 is especially welcome.

* [Installation](https://github.com/pmkruyen/dearscholar/wiki/Installation)
    * [Install Server](https://github.com/pmkruyen/dearscholar/wiki/Install-Server)
    * [Install Database](https://github.com/pmkruyen/dearscholar/wiki/Install-Database)
    * [Install Android emulator](https://github.com/pmkruyen/dearscholar/wiki/Install-Android-emulator)
* [Settings and options](https://github.com/pmkruyen/dearscholar/wiki/Settings-and-options)
* [Testing](https://github.com/pmkruyen/dearscholar/wiki/testing)
* [Files and code](https://github.com/pmkruyen/dearscholar/wiki/Files-and-code)

## Your own version of DearScholar?
Obviously, as this is an open-source project, you are free to build your own derivative version (clone) of DearScholar. However, while DearScholar clones might be allowed on Google Play, submissions of clones run the risk of being rejected on the App Store due to Apple's policies. More importantly, combining our strengths to develop DearScholar further will be more productive for the research community and more fun! Thank you! :smiley:.

## Experiences with the App Store
When you submit an app to the App Store or Google Play Store for publication, your app will be reviewed. The review procedure can be a black box. Hence, I share some experiences with my submissions of DearScholar to the stores. While submissions to Google Play Store have been flawless so far, over time the App Store rejected several builds, probably because DearScholar has been categorized as a *Health and Health Research* app. To get the app published on the App Store, I have to provide:
1) evidence of ethical approval by a formal ethical committee for the running research projects; 
2) information about my relationship with the university where I work and the running research projects; and 
3) annotated specifications of the Informed Consent Form that had to be included in DearScholar, including
     * reasons for the study; 
     * confidentiality and handling of data; 
     * a point of contact for participant questions; 
     * withdrawal procedures: 
     * information about the benefits and risks for research participants; and
     * a note about consent procedures for minors.