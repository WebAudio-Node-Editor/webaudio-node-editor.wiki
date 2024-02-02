The following steps were tested on a computer running Windows 11. Note that the webapp is only confirmed to work for Google Chrome.

### 0. Install [Node](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) (if you don't have it already) through whatever method you prefer.
For Windows, I followed [these steps](https://www.reddit.com/r/node/comments/12bo3vz/howto_install_nodejs_on_windows_the_recommended/).
### 1. Clone this repo.
`git clone https://github.com/WebAudio-Node-Editor/webaudio-node-editor`
### 2. Navigate into the repo's root directory, then run `npm install`.
`cd webaudio-node-editor`

`npm install`

Note that `npm install` will take a while to run if you've never used any of the packages in this project before or if this is your first time using npm. You will get a bunch of warnings about vulnerabilities and stuff but it should be ok to ignore it (though maybe we can fix this later).
### 3. Test if the project is working by running `npm start`. 
A new tab in your browser should open at `localhost:3000` (if it doesn't, then open one yourself). After a minute or so, the project webpage should appear and be fully usable.

![image](https://github.com/WebAudio-Node-Editor/webaudio-node-editor/assets/55116848/d144042a-d0c0-46af-a2e0-14a93d04d1a3)

That's it! You're done - the tab with the webpage should respond immediately to any (saved) changes you make to the code on your computer, so you can start coding. You can stop the webpage with Ctrl+C in the terminal where you ran `npm start`.