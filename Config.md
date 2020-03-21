# Config

```js
{
  // [boolean] Whether domains should show localhost instead. Use in development.
  "localhost": false,

  // [boolean] Show debug logs.
  "debug": true,

  // [boolean] Watch config and image files and reload them as they change.
  "watcher": true,

  // [string] The domain the instance is hosted on.
  "domain": "https://example.com/",

  // [object?] The metadata the site is using.
  "metadata": {
    // [string] The title of the instance
    "title": "New HotImage",

    // [string] The description of the instance
    "description": "Pipin' hot images!",

    // [object?] The metadata for each category, matching keys by category keys
    "category_info": {
      "example_coffee": {
        // [string?] The title of the category
        "title": "Coffee!",

        // [string?] The description of the category
        "description": "Start your day with a lovely coffee~",

        // [string?] The text on the random image button
        "random_button_text": "Get some coffee!",

        // [string?] The text color of the button
        // See here: https://modesta.alexflipnote.dev/colours#all-colours
        "text-color": "light",

        // [string] The color of the badge & button
        // See here: https://modesta.alexflipnote.dev/colours#all-colours
        "color": "pumpkin",

        // [boolean?] Displays a red NSFW badge next to the title (does NOT automatically hide background)
        "nsfw": false,

        // [boolean?] Whether to display the parallax background
        "show_bg": true,

        // [string?] Replaces the randomly fetched image with the set image URL
        "bg": "https://coffee.alexflipnote.dev/PVwca8ZGM8o_coffee.jpg"
      }
    },

    // [object?] The buttons to show under the repository and documentation buttons
    "fullscreen_buttons": [{
      // [string?] The title of the button
      "title": "Example",

      // [string] The color of the button
      // See here: https://modesta.alexflipnote.dev/colours#all-colours
      "color": "light",

      // [string] The text color of the button
      // See here: https://modesta.alexflipnote.dev/colours#all-colours
      "text-color": "not-black",

      // [string] The URL that the button leads to
      "url": "https://example.com"
    }],

    // [object?] The details of the person who is hosting the instance
    "hosted_by": [{
      // [string] The name of the host
      "name": "You",

      // [string?] The URL that the hoster link will lead to
      "url": "https://example.com"
    }],
  },

  // [string] The directory of the images (relative to project root)
  "images_path": "images",

  // [array<string>] The file patterns to ignore when fetching images
  "ignore_patterns": [],

  // [number] The port to host the instance on
  "port": 3302
}
```