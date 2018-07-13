# Frontend Run:

~~Warning!: originally the frontend is created with tns schematics for angular (in the pokerclient folder), but i have a issue opened in the source repository because int work: https://github.com/NativeScript/nativescript-schematics/issues/28~~

~~For now, i'm using the frontend in angular only (in the folder: ng-poker).~~

The people of Telerik fixed issue of nativescript schematic, and now i integrated the angular proyect to shared proyect with nativescript for mobile native version (nativescript is "react native" of angular).

## requirements

You need install the dependencies (npm, angular, nativescript), this is explained in the readme but resuming:

´npm i -g @angular/cli´

´npm i -g nativescript´

´npm i -g @nativescript/schematics´

´npm install´

´tns update´

## Web

To run web version you need only run the next command in the folder frontend/pokerclient

´ng serve´

## Android

You need install Android Studios, SDK, and build tools (in sdk manager inner Android Studios), and if you test in a virtual device configure it in Android studios. If you want run in your own device (to fast tests and/or if your pc is not the best), only connect it in your pc, if you have drivers installed and configured developer mode and usb debug, you have all ready. And other alternative is run using Playground of nativescript. In all cases check the installation guide: https://docs.nativescript.org/angular/start/quick-setup

Then run this command in the folder frontend/pokerclient:

´tns run android´

if you want to build only you need run this and make the apk:

´tns build android´

## IOS

In first, you need build/run in a OSX (using vm or a mac):

You need XCode installed and telerik native script configure all of virtual device itself. If you want run in your own device (to fast tests and/or if your pc is not the best), only connect it in your pc, if you have drivers installed and configured developer mode and usb debug, you have all ready. And other alternative is run using Playground of nativescript. In all cases check the installation guide: https://docs.nativescript.org/angular/start/quick-setup

Then, to run or build use the same command of android but for ios:

´tns run ios´

## Desktop

In this moment, nativescript with schematics is very recent, and not have support yet, but in the future, we make the necessary configurations for use it.