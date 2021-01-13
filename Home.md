Welcome to the ExpressLRS-configurator wiki!

TODO:
- split elrs-cli and configurator front-end
- style front-end (icon pack, better ux)
  * show some loading spinners (clone, pull, build, upload)
  * show success/error notifications in-app
  * create main purpose wizard (configure -> select and build -> store or upload -> success or start again)

DONE:
- on application start:
  * clones ExpressLRS repo locally (if not exists)
  * updates ExpressLRS repo locally (if already cloned)
- open user_defines.txt folder, so user can easily see file and update it via text editor (UX for all properties to be edited will be in second release)
- select build target from pre-defined list (list is currently hard-coded, could be parsed by platformio config file)
- build selected target (currently directly calls pio.exe from locally generated python venv (prepared with pre-installed platformio and tools for cli)
- upload selected target on usb plugged device (depending on target)