Configuration of **Ten Hands** can be changed via a `config.json` file. You can find `config.json` file at:

* **Windows**: `C:\Users\[username]\.ten-hands\config.json`
* **macOS**: `~\.ten-hands\config.json`
* **Linux**: `~\.ten-hands\config.json`

**NOTE:** You have to restart **Ten Hands** when you change configuration. Remember that clicking on ❌ button in Ten Hands only hides it to tray. You have to quit from Tray.

Currently, **Ten Hands** supports following config options.

1. **port**: _number_

   Default: 5010
> Which port to run Ten Hands server on. By default, it is set as **`5010`**. If you are unable to start Ten Hands app, try changing the port to some free port and restart **Ten Hands**.

2. **enableTerminalTheme**: (deprecated) _boolean_

   Default: true
> This was a configuration option in an old version of **Ten Hands** where users can choose not to have theme applied to terminal which increases the speed when changing projects. But, in latest version, this issue is fixed and you do not need it anymore.