Iphone's Video Autoplay won't work by default. 
But now we have few workarounds to fix it, 

Video to autoplay inline on mobile browsers:
It needs the following key attributes to be added to the video tag (depending on the mobile platform).
a) autoplay
b) muted
c) playsinline

Only the first two are necessary for Chrome For Android but if we're dealing with Safari, we’ll need to add the "playsinline"   attribute which was introduced in iOS 10. 

A cross browser compatible code would look like below:

```
 <video autoplay loop muted playsinline poster="/poster.png">
     <source src="videos/intro-video.mp4" type="video/mp4">
 </video>

```

Adding the above code won't work by default sometimes, so we need to consider few things as follows.

 iOs 10+ allow video autoplay inline by adding `"playsinline" and "muted"` attribute, but we have to turn off "Low power mode" on our iPhone.

 If we're on Chrome For Android, Data Saver mode will also prevent auto play.

 we can't control the user's device and turn off Low Power Mode in iPhone or Data Save mode in Android  
 The only thing we can do is prompt the user to "Turn off low power mode" to have a better experience 


 ### NPM Module: 
 Below iPhone inline Video NPM module for iOS 8 and iOS 9 to enable "playsinline" attribute (almost a polyfill)
 - https://github.com/bfred-it/iphone-inline-video

 `npm install --save iphone-inline-video`