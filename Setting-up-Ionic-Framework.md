## Contents
1. [Installing Ionic](Install)
2. [Starting an App](Start)
3. [Running an App](Run)
## <a name="Install"></a>Installing Ionic
For this section, we are going to be following Ionic's guide to [getting started](ionicframework.com/getting-started), so feel free to jump over there if you like -- we'll be using the same steps. 

The first step is all about installing a lot of different software.

- To install Ionic, you first need [Node.js](nodejs.org/en/). Hop over there and install the 'Recommended For Most Users'.
- Because we'll be working in **Android**, we need:
    - Download [Java Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) -- *not 9*, because it will not work with Cordova.
    - Download [Android Studio](https://developer.android.com/studio/index.html). *Note: This one will take a very long time!*

Once you have all this installed, boot up Command Prompt or your favorite terminal. Run `npm install -g cordova ionic`.

Now you have Ionic Framework ready to go!

## <a name="Start"></a>Starting an App
To start an app, you can use a couple of Ionic's pre-made templates, or start blank. We'll be starting with the **tabs** template, so run `ionic start myApp tabs` in your terminal. A couple of notes:
- `ionic` calls on the Ionic commandline tools.
- `start` creates an app.
- `myApp` is the name of your new app -- feel free to change it!
- `tabs` is the template we're choosing. Replace it with ``blank`` to start without a template.

## <a name="Run"></a>Running an App
The cool thing about Ionic is its ability to let you preview your code in your browser and update it in real-time as you update your code. To see this, run `cd myApp` or change directory to wherever you've created your app, and then `ionic serve` to send your code to your browser.

To preview your code as it is on a phone, right-click your browser and select "Inspect". On the top left of the window that just popped up, you should see a small tablet/phone icon. Click that, and above the content of your page you'll be able to select a tablet/phone type on the leftmost dropdown menu.  
![](https://gist.github.com/Celina-W/f1ae9b7d8c5f2415e6391fc6f64c8586/raw/dde0e62fcc9d8176622a684c31d3f4520b8779df/inspect_and_preview_as_phone.PNG)
Now you have the beginnings of an Ionic app!