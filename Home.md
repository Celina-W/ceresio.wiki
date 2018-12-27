# Ceresio Wiki
This wiki is meant to be a guide documenting the development of the Ceresio app. It won't go over all the steps, but will cover the techniques used to create it. It is written in a way that should be understandable for beginners with a little bit of HTML/CSS/SCSS/JS/TS knowledge, as I am just starting out as well!
## What is Ceresio?
Ceresio is a **hybrid android app** that uses barcode scanners and AR technology to identify and suggest ways to recycle or dispose of objects.

*Hybrid apps* are basically **websites** -- they are built in HTML, CSS/SCSS, and Javascript/Typescript, the building blocks of regular websites -- except with a thin **native container** that allows them to be run as a mobile application accessing mobile features.

Ceresio is being developed in the *Ionic Framework*, an open source SDK for hybrid mobile app development. The Ionic Framework is built on *AngularJS* -- a framework for developing front-end web-apps in Javascript, and *Apache Cordova* -- a framework for developing mobile web-apps. The benefit of these tools is that there's a variety of **plugins** already available and coded for use, so it's a good place to start app development for someone with a little bit of web development experience.

Note: This app is *not* meant to be functional! It is an exploration of the Ionic Framework.

## What Tools Are Being Used?
This guide is using this **hardware**:
- a Windows computer, so be aware that some command prompts may be different for other OSes.
- an Android phone (specifically a Pixel 2) for previewing and debugging our code.

and this **software**:
- the Windows command prompt.
- Microsoft Visual Studio, but you can use any code editor of your choice.
- the Chrome browser for previewing, debugging, and accessing our phone's console.

## What Will This Wiki Cover?
Throughout this wiki, we will go through:
- How to use the Ionic Framework
- Basic hybrid app development
- Importing plugins and using them
- ...and more as we continue to work on the app!

If you're new to Ionic (which I hope you are) start with [Setting up Ionic Framework](https://github.com/Celina-W/Ceresio/wiki/Setting-up-Ionic-Framework).