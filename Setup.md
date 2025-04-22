# VLC-RPC

> An updated Discord rich presence for VLC media player

## Setup

1. Download the code from this repository, then unzip it.
2. Install [Node.js](https://nodejs.org/en/download). You must use version 17.5 at the minimum due to [fetch](https://nodejs.org/dist/latest-v18.x/docs/api/globals.html#fetch)! We also currently do not support version 22.
3. In the storage folder, make a file called `config.js`, and copy over the contents of `example_config.js`.
4. Make an application and get your [Discord Application ID](https://discord.com/developers/applications). Set this as the `id` under `richPresenseSettings`.
5. In the storage folder, make a new file called `custom_art.json`. The contents should just be `{}`.
6. Proceed to the next step if you would like to use Spotify art, or just go to step 9. If you add your API key (which is free), it will allow your songs to have images.
7. **OPTIONAL:** Retrieve your [Spotify API information](https://developer.spotify.com/documentation/web-api/tutorials/getting-started). You will need the `clientID` and `clientSecret`.
8. In `./Storage/config.js`, right before the `spotify` area, set `useSpotify` to true.
9. **OPTIONAL:** Add your [OMDb Api Key](https://www.omdbapi.com/apikey.aspx) as the `movieApiKey`. This will allow you to display movies as movies, instead of videos.
10. **OPTIONAL:** Set your `updateInterval` and `sleepTime` to something other than the default. This controls how often the program checks for updates, and how long until the VLC status disappears on Discord when VLC is not playing.
11. Open a terminal, move to the folder you downloaded from this repository, and run:

    ```bash
    npm i --omit=dev
    ```

    You only need to run this once unless you update or re-download the repository. Lastly, run:

    ```bash
    node .
    ```

    to start the program.

12. If you would like to avoid using the terminal and have the script running at all times, watch this [video](https://youtu.be/enHCNvK6Vxw). Note: this will affect things that require user input, such as autoOMDB.

---

**Note:** If you have activity privacy enabled on Discord, your status will not be visible. Make sure the setting shown below is enabled.

![image](https://github.com/user-attachments/assets/bf603878-649d-43e5-b484-d8f050a469aa)

