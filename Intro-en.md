## How does osu!tourney web run?

The entire project renders pages and achieves functional interactions by reading local configurations. This means you don't need to repeatedly design styles and edit complex functions in making spreadsheets.

## Configurations

When you first run the projbect, your project directory structure should be like this as follows:

```md
|-- tourney-site
    |-- favicon.ico
    |-- index.html
    |-- assets
    |-- config
        |-- banner.js
        |-- command.js
        |-- mappool.js
        |-- tournament.js
        |-- user.js
        |-- image
            |-- tournament
            |-- user
```

1. `favicon.ico` is the project icon.
2. `index.html` is the project entry file.
3. `assets` is the static resource directory packaged for the project.
4. **`config` is the customize configuration directory for the project.**
   - [`banner.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/banner.js-en) configures the banner settings.
   - [`command.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/command.js-en) configures the command information.
   - [`mappool.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/mappool.js-en) configures the mappool information.
   - [`tournamant.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/tournament.js-en) configures the tournament infomation.
   - [`user.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/user.js-en) configures the user settings.
   - `image` is the directory for custom images.
   - `tournament` stores the images for tournament.
   - `user` stores the images for user.

All user configurations are saved by modifying the files under **`config`** directory. For specific configuration parameters and usages in the file, please read the next section of the wiki.
