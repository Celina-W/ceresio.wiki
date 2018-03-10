## Contents
1. [Introduction](#Introduction)
    1. [Adding a Plugin](#AddPlugin)
    2. [Previewing on a Phone](#PhonePreview)
2. [Barcode Scanner Plugin](#BarcodeScanner)
3. [Google Maps API Plugin](#MapsAPI)

## <a name="Introduction"></a>Introduction
Like the prebuilt [ModalController](https://github.com/Celina-W/Ceresio/wiki/Introduction-to-Coding-in-Ionic#ModalController) code from the Ionic API, Ionic also supports a variety of prebuilt **native** plugins. These can quickly add native functionalities such as camera access to your app. You can find the full list of Ionic Native plugins [here](https://ionicframework.com/docs/native/).

### <a name="AddPlugin"></a>Adding a Plugin
There are four basic steps to adding a plugin:
1. Use the terminal to install the Ionic Native package for each specific plugin. The names of these plugins will be found in their respective documentations. For example:
```
npm install @ionic-native/barcode-scanner --save
```
2. Install the plugin itself using Cordova or Ionic CLI.
```
ionic cordova plugin add phonegap-plugin-barcodescanner
```
3. Navigate to src/app/app.module.ts. Import the plugin up top.
```Typescript
import { BarcodeScanner } from '@ionic-native/barcode-scanner';
```
   Then, put the plugin in the `@NgModule({ ... })`.
```Typescript
@NgModule({
   ...
   providers: [
    ...
    BarcodeScanner,
    ...
  ]
})
```
4. Finally, in the .ts file of the page you'd like the plugin to work, add another import statement up top:
```Typescript
import { BarcodeScanner } from '@ionic-native/barcode-scanner';
```
   Then put it in the `constructor()` function.
```Typescript
constructor( ... private barcodeScanner: BarcodeScanner) {}
```

### <a name="PhonePreview"></a>Previewing on a Phone
Native plugins will not display correctly on our browser, since the plugin are built for native functionality. As a result, we must preview and debug our code on a native device. 

Since we're working with android right now, these steps are for **Android**.

First, access developer tools on your android device and switch on "Debugging via USB." Connect your device to your computer with a USB cable. In your terminal, type `ionic cordova run android --device`. The app will be uploaded to your device, and you will now be able to preview your code. To update your code, re-run the command. (I'm not sure how to get --livereload to work right now.)

If you have some code that prints information to the console, you can view the console by accessing the app in Chrome via your device. Right-click your browser and select "Inspect." Click the three vertically aligned dots at the top and navigate to "More Tools > Remote Devices." In the resulting window that pops up, select the device you've connected to your computer via USB and a separate window will pop up with a console on the right.

## <a name="BarcodeScanner"></a>Barcode Scanner Plugin
Follow the four steps in [Adding a Plugin](#AddPlugin) to add the barcode scanner plugin.

In the home.ts file, add this code to `export class HomePage { ... }`:
```Typescript
    scanBarcode() {
    this.barcodeScanner.scan().then(
    // print barcode data to console
    (barCodeData) => {
      console.log(barCodeData);
    },
    // print error details to console
    (err) => {
      console.log(err);
    }

    );
  }
```
> **Programming Notes:**  
> `scanBarcode()` = a function that can be called  
> `this` = in "this" object, which is `HomePage { ... }`  
> `this.barcodeScanner` = in the imported object `barcodeScanner` which is in `this`  
> `barcodeScanner.scan()` = call on function `scan()` which is in the imported object `barcodeScanner`  
> `.then()` = makes this block of code a **promise**, which means the code after the `scanBarcode()` function will run simultaneously as this runs. This block of code will only stop once one of the two situations occur  
> `(barcodeData) => { ... }, (err) => { ... }` = code to execute if `barcodeData` is successfully retrieved or an `err` is returned instead  
> `console.log()` = prints to the console, which you can see in Chrome  

In the home.html page, change the click function for the button to `scanBarcode()`.
```HTML
    <button id="scanButton" (click)='scanBarcode()' block>Scan</button>
```
Now you can tap the scan button to activate a barcode scanner that'll send barcode information to your console.  
![](https://gist.github.com/Celina-W/f1ae9b7d8c5f2415e6391fc6f64c8586/raw/a2905fce6db99c375b981d4cc5e7b35a439809f1/barcode_scanner_working.png)

## <a name="MapsAPI"></a>Google Maps API Plugin
In progress.