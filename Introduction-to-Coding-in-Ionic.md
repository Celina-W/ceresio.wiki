## Contents
1. [Navigation](#Navigation)
2. [Editing the Tabs](#Tabs)
3. [Editing the Pages](#Pages)

## <a name="Navigation"></a>Navigation
The bulk of your coding is going to be editing the files in the **src** folder, inside your **myApp** folder. The files we're going to be editing in the **src** folder are:
- .\app\app.module (covered in [link]())
- all files in .\pages\about (covered in [link]())
- all files in .\pages\contact (covered in [link]())
- all files in .\pages\home
- all files in .\tabs

## <a name="Tabs"></a>Editing the Tabs
The first thing we're going to do is edit the order of the tabs and rename one of them.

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

Now, we need to change the labels on each tag to match the new content. Open up tabs.html. Your code should look like this:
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
![The about and home tabs switched.]([[/images/switch tabs.png]])

If we want our app to start on the new Home tab instead of the About page, we just add the `selectedIndex` property to the `<ion-tabs>` tag in the HTML file:
```HTML
<ion-tabs selectedIndex="1">
  ...
```
>**Programming Notes**:  
>The index starts at 0 for tab1 and goes up.

Now your app will start at the Home page, the middle tab.

## <a name="Pages"></a>Editing Pages
### HTML: Contact Page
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
![The content on the contact page has been replaced.]([[/images/contact page html.png]])

### HTML, CSS, TS: Hello World on the Home Page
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
>`id="MainButton"` = sets the id of this button so that we can edit its CSS later  
>`(click)='sayHello()'` = calls the function `sayHello()` in the .ts file when the button is clicked  
>`speak` = text of the button  

Now we can edit the look of this button in /pages/home/home.scss. Edit as follows:
```CSS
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
> Basic CSS! This guide is assuming you have very basic web development proficiency.  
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

  constructor(public navCtrl: NavController) {

  }

}
```
Add the `sayHello()` function under the `constructor( ... ) { ... }` function and inside `export class HomePage { ... }`, so that it looks like this:
```Typescript
...
export class HomePage {

  constructor(public navCtrl: NavController) {

  }

  sayHello() {
    window.alert("Hello world!");
  }

}
```
Now when you look back at your browser, you should have a button that activates an alert that says "Hello world!" when pressed.
[[/image/home page hello world.png]]