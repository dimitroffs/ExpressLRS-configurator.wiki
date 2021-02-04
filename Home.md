## Welcome to the ExpressLRS-configurator wiki!

Setup screen during boot up:
![Setup screen](https://github.com/dimitroffs/ExpressLRS-configurator/blob/develop/assets/setup-elrs-configurator.png)

Main screen after successful build:
![Setup screen](https://github.com/dimitroffs/ExpressLRS-configurator/blob/develop/assets/main-elrs-configurator.png)

### WHAT IS DONE:
- on application start:
  * clones ExpressLRS repo locally (if not exists)
  * updates ExpressLRS repo locally (if already cloned)
  * fetches latest ExpressLRS remote branches from repository
- open user_defines.txt folder, so user can easily see file and update it via text editor (UX for all properties to be edited will be in second release)
- select build target from list (list is currently parsed by platformio config file)
- build selected target (calls elrs-cli python add-on for building platformio target)
- upload selected target on usb plugged device (depending on built target, calls elrs-cli python add-on for uploading)
- elrs-cli (python add-on) and configurator front-end (electron) are split
- styled front-end (using Tailwind CSS for ease)
  * show some loading spinners (clone, pull, build, upload)
  * show success/error notifications in-app
  * created main purpose wizard (currently only maps needed steps so we can successfully build and upload ExpressLRS on target device)