Apple provided filename conventions that described the format and purpose of assets. These conventions aren't necessary in newer or upgraded iOS projects, but a naming convention is very handy. So including something descriptive, such as image dimensions, in the filename is useful, e.g. `Icon-120x120.png` rather than `Icon-smaller.png`.

Also, Xcode compresses images, so running them through a tool like ImageOptim probably usn't useful. Here is [one article](http://bjango.com/articles/pngcompression/) that talks about why.

## Splash screen images

*Note that Open States reuses the splash screen image as a background on the iPad*.

| Resolution | Apple filename convention | Purpose |
| ---------- | ------------------ | ------- |
| 640x1136 px | `Default-568h@2x.png` | iPhone 5 (and above) launch image |
| 640x960 px | `Default@2x.png` | iPhone 4/4S launch image
| 320x480 px | `Default.png` | old non-retina iPhone & iPod Touch image |
| 1536x2048 px | `Default-Portrait@2x~ipad.png` | Retina iPad – **Portrait** |
| 2048x1536 px | `Default-Landscape@2x~ipad.png` | Retina iPad – **Landscape** |
| 768x1024 px | `Default-Portrait~ipad.png` | iPad (1st and 2nd gen), iPad mini – **Portrait** |
| 1024x768 px | `Default-Landscape~ipad.png` | iPad (1st and 2nd gen), iPad mini – **Landscape** |


## iPad background images

Visible in bg while using app on iPad. Not full width because PSStackedViewController.

| Resolution | Image names |
| --------- | ----------- |
| 780x768 px | `StackedBackground-Landscape.png` |
| 1560x1536 px | `StackedBackground-Landscape@2x.png` |
| 523x1024 px | `StackedBackground-Portrait.png` |
| 1046x2048 px | `StackedBackground-Portrait@2x.png` |


## Icons

Do not include rounded corners on the icon. iOS rounds corners for you.

*This may not be comprehensive. Please check against Apple documentation.*

| Resolution | Apple filename convention | iOS 6 Purpose | iOS 7 Purpose |
| ---------- | ------------------ | ------- | ------- |
| 120x120 px | `Icon-60@2x.png` | None | iPhone 4 (and above) **App** icon |
| 60x60 px | `Icon-60.png` | None | Retina iPad **App** icon |
| 152x152 px | `Icon-76@2x.png` | None | iPad **App** icon |
| 76x76 px | `Icon-76.png` | None | iPhone 3GS (and below) **App** icon |
| 114x114 px | `Icon@2x.png` | iPhone 4 (and above) **App** icon | None |
| 57x57 px | `Icon.png` | iPhone 3GS (and below) **App** icon | None |
| 144x144 px | `Icon-72@2x.png` | Retina iPad **App** icon | None |
| 72x72 px | `Icon-72.png` | iPad (1st and 2nd gen), iPad mini **App** icon | None |
| 58x58 px | `Icon-Small@2x.png` | iPhone **spotlight** icon, iPhone & iPad **settings** icon | iPhone & iPad **settings** icon |
| 29x29 px | `Icon-Small.png` | iPhone **spotlight** icon, iPhone & iPad **settings** icon | iPhone & iPad **settings** icon |
| 80x80 px | `Icon-40@2x.png` | None | iPhone & iPad **spotlight** icon |
| 40x40 px | `Icon-40.png` | None | iPhone & iPad **spotlight** icon |
| 100x100 px | `Icon-50@2x.png` | iPad Retina **spotlight** icon | None |
| 50x50 px | `Icon-50.png` | iPad **spotlight** icon | None |

Compiled from [Ivo Mynttinen's iOS 7 design cheat sheet](http://ivomynttinen.com/blog/the-ios-7-design-cheat-sheet/) and [Ivo Mynttinen's (iOS 6) design cheat sheet](http://ivomynttinen.com/blog/the-ios-design-cheat-sheet-volume-2/) and [Apple's iOS App Programming Guide](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Introduction/Introduction.html).

## iTunes artwork

Used in the app store

| Resolution | Image names |
| --------- | ----------- |
| 1024x1024 px | `iTunesArtwork.png` |
|512x512 px | `iTunesArtwork@2x.png` |


## Useful Resources

- [Ivo Mynttinen's iOS 7 design cheat sheet](http://ivomynttinen.com/blog/the-ios-7-design-cheat-sheet/)
- [Ivo Mynttinen's (iOS 6) design cheat sheet](http://ivomynttinen.com/blog/the-ios-design-cheat-sheet-volume-2/)
- [Apple's iOS App Programming Guide](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Introduction/Introduction.html)
- [Apple's iOS 7 Design Resources](https://developer.apple.com/library/ios/design/index.html)
    - In particular [iOS Human Interface Guidelines](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/index.html)