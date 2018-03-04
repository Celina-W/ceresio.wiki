## Contents
1. [Navigation](#Navigation)
2. [Editing the Pages](#Pages)
    1. [Editing the Tabs](#Tabs)
    2. [HTML: Contact Page](#ContactHTML)
    3. [HTML, SCSS, TS: Hello World Button](#HelloButton)
    4. [TS: Modal Controller](#ModalController)
3. [Renaming and Configuring](#Config)

## <a name="Navigation"></a>Navigation
The bulk of your coding is going to be editing the HTML, SCSS, and TS files in the **src** folder, inside your **myApp** folder. The files we're going to be editing in the **src** folder are:
- .\app\app.module (covered in [future link]())
- files in .\pages\about (covered in [future link]())
- files in .\pages\contact
- files in .\pages\home
- files in .\tabs

## <a name="Pages"></a>Editing Pages
The purpose of this section is to understand how to navigate through the Ionic Framework and work with the real-time browser updates. We won't go too in-depth into coding, so hopefully you have some experience with web development using these languages.

To grasp page content editing within Ionic, we're going to go through four examples.
1. The first one will be editing the tabs of our page, by changing the HTML and TS files.
2. The second one will be editing the Contact Page content, by changing the HTML file.
3. The third one will be editing the Home Page content, by changing the HTML, SCSS, and TS files.
4. The fourth one will be editing the Home Page content by changing the TS file and importing code. 

### <a name="Tabs"></a>Editing the Tabs
The template we've chosen to use is the "Tabs" template, which means that if you look at the bottom of your app in your browser, you'll see a row of three tabs. They are labeled, from left to right: "Home," "About," and "Contact."

The first thing we're going to do is edit the order of the tabs and rename one of them by editing the Typescript and HTML files associated with the tabs.

In the **src** folder, navigate to pages\tabs and open up tabs.ts.

In tabs.ts, you'll see this code:
```Typescript
import { Component } from '@angular/core';

import { AboutPage } from '../about/about';
import { ContactPage } from '../contact/contact';
import { HomePage } from '../home/home';

@Component({
  templateUrl: 'tabs.html'
})
export class TabsPage {

  tab1Root = HomePage;
  tab2Root = AboutPage;
  tab3Root = ContactPage;

  constructor() {

  }
}
```
>**Programming Notes:**  
> `import { ... } from '...';` = adding pre-written code so you can use it later in your program  
> `@Component({ ... })` = defines what HTML markup to use: for example, the template is going to be tabs here  
> `tab1Root = HomePage;` = assigning a variable  

We want the 2nd tab in the center to be the Home page instead of the About page, so switch the values of the variables `tab1Root` and `tab2Root` so the code looks like this:
```Typescript
  ...
  tab1Root = AboutPage;
  tab2Root = HomePage;
  ...
```
If you check back on your browser, the content of each tab should have switched!

Now, we need to change the pictures on each tag so they match the new content. Open up tabs.html. Your code should look like this:
```HTML
<ion-tabs>
  <ion-tab [root]="tab1Root" tabTitle="Home" tabIcon="home"</ion-tab>
  <ion-tab [root]="tab2Root" tabTitle="About" tabIcon="information-circle"></ion-tab>
  <ion-tab [root]="tab3Root" tabTitle="Contact" tabIcon="contacts"></ion-tab>
</ion-tabs>
```
Change the `tabTitle` of the first tab to be `About` and the `tabIcon` to `"information-circle"`. Change the `tabTitle` of the second tab to `Scan` -- since we'll be using this tab to house the barcode scanner later -- and the `tabIcon` to `"home"`. It'll look like this:
```HTML
  ...
  <ion-tab [root]="tab1Root" tabTitle="About" tabIcon="information-circle"></ion-tab>
  <ion-tab [root]="tab2Root" tabTitle="Scan" tabIcon="home"></ion-tab>
  ...
```
Now when you check back on your browser, the content and tab labels should have both switched.  
![The about and home tabs switched.](https://gist.github.com/Celina-W/f1ae9b7d8c5f2415e6391fc6f64c8586/raw/dde0e62fcc9d8176622a684c31d3f4520b8779df/switch_tabs.PNG)

If we want our app to start on the new Home tab instead of the About tab, we just add the `selectedIndex` property to the `<ion-tabs>` tag in the HTML file:
```HTML
<ion-tabs selectedIndex="1">
  ...
```
>**Programming Notes**:  
>The index starts at 0 for Tab 1 and goes up.

Now your app will start at the Home page, the middle tab.

### <a name="ContactHTML"></a>HTML: Contact Page
To edit what's displayed on a page, edit its .html file.

We'll modify /pages/contact/contact.html as an example.

When you open up the file, you'll see this:
```HTML
<ion-header>
  <ion-navbar>
    <ion-title>
      Contact
    </ion-title>
  </ion-navbar>
</ion-header>

<ion-content>
  ...
</ion-content>
```
Delete all the content in between the `<ion-content>...</ion-content>` tags to replace the page's content with your own! Add your own contact information:
```HTML
<ion-header>
  <ion-navbar>
    <ion-title>
      Contact
    </ion-title>
  </ion-navbar>
</ion-header>

<ion-content>
  <p>placeholder: put info about team here</p>
</ion-content>
```
Now when you check back on the browser, you'll see something like this:  
![The content on the contact page has been replaced.](https://gist.github.com/Celina-W/f1ae9b7d8c5f2415e6391fc6f64c8586/raw/dde0e62fcc9d8176622a684c31d3f4520b8779df/contact_page_html.PNG)

### <a name="HelloButton"></a>HTML, SCSS, TS: Hello World Button
To edit what's on a page, what it looks like, and add functionality, edit its .html, .scss, and .ts files.

We'll add a button to the Home page that calls a function to say hello!

Open up /pages/home/home.html. Delete the content between `<ion-title>...</ion-title>` and replace with `Scan`, just so that the header of the page matches the tab's label from before. Edit `<ion-content padding>...</ion-content>` as follows:
```HTML
<ion-header>
  <ion-navbar>
    <ion-title>
      Scan
    </ion-title>
  </ion-navbar>
</ion-header>

<ion-content padding>
  <button id="mainButton" (click)='sayHello()' block>speak</button>
</ion-content>
```
>**Programming Notes**:  
>`<button...>...</button>` = creates a button  
>`id="MainButton"` = sets the id of this button so that we can edit its SCSS later  
>`(click)='sayHello()'` = calls the function `sayHello()` in the .ts file when the button is clicked  
>`speak` = text of the button  

Now we can edit the look of this button in /pages/home/home.scss. Edit as follows:
```SCSS
page-home {

}

#mainButton {
    padding: 20px 20px 20px 20px;
    border-radius: 10px;
    font-size: 50px;
    color: white;
    background-color: rgb(66, 134, 244);
    position: relative;
    top: 50%;
    left: 50%;
    margin: -25%;
}
```
>**Programming Notes**:  
> Basic SCSS! This guide is assuming you have very basic web development proficiency -- you can use SCSS like CSS.  
> `#mainButton` = edits everything with the id `mainButton`.  

Finally, we can add click functionality to the button in /pages/home/home.ts. When you open up home.ts, you should see this:
```Typescript
import { Component } from '@angular/core';
import { AboutPage } from '../about/about';

@Component({
  selector: 'page-home',
  templateUrl: 'home.html'
})
export class HomePage {

  constructor() {

  }

}
```
Add the `sayHello()` function under the `constructor( ... ) { ... }` function and inside `export class HomePage { ... }`, so that it looks like this:
```Typescript
...
export class HomePage {

  constructor() {

  }

  sayHello() {
    window.alert("Hello world!");
  }

}
```
Now when you look back at your browser, you should have a button that activates an alert that says "Hello world!" when pressed.  
![](https://gist.github.com/Celina-W/f1ae9b7d8c5f2415e6391fc6f64c8586/raw/dde0e62fcc9d8176622a684c31d3f4520b8779df/home_page_hello_world.PNG)

### <a name="ModalController"></a>TS: ModalController
Most apps in Ionic reuse Ionic's prebuilt code to access common mobile operations. One of those prebuilt operations is the ModalController. A Modal is a content pane or popup that goes over the entirety of the page you're on, and you've probably seen something similar pop up on mobile apps before.

We're going to modify the `sayHello()` function of the Hello World button to call up a Modal that links to the About page instead of `window.alert`, since `window.alert` isn't used very much in mobile apps.

To figure out how the ModalController plugin works, we first have to look it up in the [Ionic Documentation](https://ionicframework.com/docs/api/components/modal/ModalController/), which documents all their prebuilt code. You can use these steps to access other prebuilt utilities when you'd like.

Since we'll be using the ModalController code in the `sayHello()` function in the home.ts file, we first need to import the ModalController code in that same file. (And the NavController code, which the ModalController relies on.) To do this, add `import { ModalController, NavController } from 'ionic-angular';` to the top of the file, so that the file looks like this (the order does not matter):
```Typescript
import { Component } from '@angular/core';
import { ModalController, NavController } from 'ionic-angular';
import { AboutPage } from '../about/about';
...
```
We'll also be calling on the functions built into ModalController in `export class HomePage` because that's where our `sayHello()` function is. So, we need to add them to `constructor( ... ) { ... }`, too:
```Typescript
...
  constructor(public navCtrl: NavController, public modalCtrl: ModalController) {

  }
...
```
Now, delete everything within the `sayHello()` function, and replace it with this:
```Typescript
...
  sayHello() {
     let sayHello = this.modalCtrl.create(AboutPage);
     sayHello.present();
  }
...
```
>**Programming notes:  
>`let sayHello` = creating a variable called `sayHello`  
>`this` = looking at the object `this`, which refers to `export class HomePage`  
>`this.modalCtrl.create(AboutPage);` = from `this`, access `modalCtrl`. From `modalCtrl`, access function `create()`. Input `AboutPage` to `create()`, and store all this into the variable `sayHello`.  
>`sayHello.present()` = launches the Modal with the AboutPage content  

Now when you press the speak button, a Modal should pop up with the content of the About page! (Note: if you create a separate page with "Hello world!" in it, you can link that page instead of the About page and have the button say "Hello world!" like it's supposed to. Linking the About Page was just easier.)  
![](https://gist.github.com/Celina-W/f1ae9b7d8c5f2415e6391fc6f64c8586/raw/dde0e62fcc9d8176622a684c31d3f4520b8779df/about_page_modal.PNG)

## <a name="Config"></a>Renaming and Configuring
Let's change the name from **myApp** to something more creative.

Navigate to the root directory and open up config.xml. This file contains a lot important background information for your app. At the very top, you'll see some text like this:
```XML
<?xml version='1.0' encoding='utf-8'?>
<widget id="io.ionic.starter" version="0.0.1" xmlns="http://www.w3.org/ns/widgets" xmlns:cdv="http://cordova.apache.org/ns/1.0">
    <name>MyApp</name>
    <description>An awesome Ionic/Cordova app.</description>
    <author email="hi@ionicframework" href="http://ionicframework.com/">Ionic Framework Team</author>
```
1. Change the text within the `<name>` tag to your new app name. I'll change it to `Ceresio`.
2. Change the text in the `<description>` tag to what your app is going to do.
3. Change any of the attributes/elements in the `<author>` tag to be all about you!
Now your code should look something like this:
```XML
<?xml version='1.0' encoding='utf-8'?>
<widget id="io.ionic.starter" version="0.0.1" xmlns="http://www.w3.org/ns/widgets" xmlns:cdv="http://cordova.apache.org/ns/1.0">
    <name>Ceresio</name>
    <description>An android AR app that identifies trash through barcodes and encourages better recycling.</description>
    <author href="https://github.com/Celina-W/Ceresio">Ceresio Github</author>
```
There are also other parts of the config.xml file that are important to note.
1. If you look at the second line of your config.xml file, you'll see an attribute in the `<widget>` tag that says `version="0.0.1"`. Once you start pushing out versions of your app, you can start incrementing this as you go. For now, we'll be keeping it at 0.0.1, since we've barely started.
2. Further down, by lines 22 and 43, you'll see tags called `<icon>` within `<platform>` tags with a lot of `src` and `density`/`height`/`width` attributes. 
```XML
...
    <platform name="android">
        <allow-intent href="market:*" />
        <icon density="ldpi" src="resources/android/icon/drawable-ldpi-icon.png" />
        <icon density="mdpi" src="resources/android/icon/drawable-mdpi-icon.png" />
        <icon density="hdpi" src="resources/android/icon/drawable-hdpi-icon.png" />
        <icon density="xhdpi" src="resources/android/icon/drawable-xhdpi-icon.png" />
...
    <platform name="ios">
        <allow-intent href="itms:*" />
        <allow-intent href="itms-apps:*" />
        <icon height="57" src="resources/ios/icon/icon.png" width="57" />
        <icon height="114" src="resources/ios/icon/icon@2x.png" width="114" />
        <icon height="40" src="resources/ios/icon/icon-40.png" width="40" />
        <icon height="80" src="resources/ios/icon/icon-40@2x.png" width="80" />
...
```
These control the look of your app icon depending on what platform your app is running on among other factors. If you'd like a single icon for all platforms and situations, use
```XML
<icon src="resources/....png"/>
```
Make sure that the picture you're going to use is in the resources directory!