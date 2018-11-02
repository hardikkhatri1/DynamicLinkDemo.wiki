# Firebase Dynamic Links

Firebase Dynamic Links are links that work the way you want, on multiple platforms, and whether or not your app is already installed.

## How does it work?
You create a Dynamic Link either by using the Firebase console, using a REST API, iOS or Android Builder API, or by forming a URL by adding Dynamic Link parameters to a domain specific to your app. These parameters specify the links you want to open, depending on the user's platform and whether your app is installed.

When a user opens one of your Dynamic Links, if your app isn't yet installed, the user is sent to the Play Store or App Store to install your app (unless you specify otherwise), and your app opens. You can then retrieve the link that was passed to your app and handle the deep link as appropriate for your app.


### Create Dynamic Links on iOS

You can create short or long Dynamic Links with the Firebase Dynamic Links Builder API. This API accepts either a long Dynamic Link or an object containing Dynamic Link parameters, and returns a URL like the following 

`https://example.page.link/WXYZ`

### Set up Firebase and the Dynamic Links SDK
 1.Add Firebase to your iOS project. Include the following pod in your **Podfile**:

`pod 'Firebase/Core'`
`pod 'Firebase/DynamicLinks'`

2. Run pod install and open the created .xcworkspace file.
3. In the Firebase console, open the Dynamic Links section.
4. If you have not already accepted the terms of service and set a domain for your Dynamic Links, do so when prompted.






