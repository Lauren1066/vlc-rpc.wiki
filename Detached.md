1. Open VLC.
2. Select **Tools** in the top menu bar.
3. Select **Preferences**.
4. At the bottom left, select **All**.
5. Select **Main Interfaces**.
6. Check the box labeled **Web**.
7. Back where we selected Main Interfaces, select the caret next to it.
8. Select **Lua**.
9. Enter a password into the **Lua HTTP** box. It does not matter what this is, but you will need to add it to your `config.js`.
10. Make sure you have done the normal setup steps.
11. In your `config.js`, change `detached` to `true`. You **MUST** set your own password and make sure to include it in VLC.
12. Start VLC, then run the program as normal. You may open and close VLC, but **be sure to keep the terminal running the command!**
---

**Note:** Do not touch the port or address unless you know what you are doing! `8080` is VLC's default HTTP port.
