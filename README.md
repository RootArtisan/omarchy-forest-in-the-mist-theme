# Forest in the Mist

A warm, dark Omarchy theme: soft sunrise colours over a misty forest where a stag, two deer and a bear pass by.

![Forest at sunrise](backgrounds/1-forest-at-sunrise.jpg)

## Tour

[![Watch the tour, 2 minutes 44 seconds](tour/2-stag-claude-terminal.jpg)](https://youtu.be/Kp-AuYTTqEY)

*Click the picture to watch it on [YouTube](https://youtu.be/Kp-AuYTTqEY), or open [the film file](tour/tour.mp4) (2:44, with sound): the five landscapes, the slider at work in Claude Code, ordinary transparency next to Clear Text, ten apps and pages, and the colors.*

| | |
|---|---|
| ![Sunrise, empty desktop](tour/1-sunrise-desktop.jpg) | ![Ordinary opacity on the left, Clear Text on the right](tour/3-ordinary-and-clear-text.jpg) |
| ![A web page at 50%](tour/4-web-page.jpg) | ![The files app at 50%](tour/5-files.jpg) |

![Autumn, the theme's colors](tour/6-autumn-colors.jpg)

The framed messages in Claude Code come from a separate mod, not from the theme.

## Install

```bash
omarchy theme install https://github.com/RootArtisan/omarchy-forest-in-the-mist-theme.git
```

Before you install:

- Tested on Omarchy 4.6.1. It holds only colors, pictures and films, no programs, so it cannot crash your session.
- The download is large, about 110 MB, because of the films.
- A little more power buys you a forest that moves: moving backgrounds use the graphics card and some battery. On battery, use the still pictures or the setting below, and keep the motion for when you are plugged in.
- The slider and the clear letters in the tour are two separate, optional programs. The theme works without them.

## Backgrounds

Five still pictures (2752×1536), each with a 10-second loop of the same name in `backgrounds/loops/`:

1. Forest at sunrise
2. Stag in the mist
3. Deer
4. Bear on the path
5. Autumn wind

Pick one with `Super + Ctrl + Space`. To play a loop: `omarchy theme bg set <path to the .mp4>`.

To show a still picture instead of the loop while on battery, put this in `~/.config/owe/config.toml`:

```toml
[pause]
battery_mode = "poster"
```

## Terminal transparency

The picture below shows the terminal partly see-through. A theme cannot set this by itself; the slider in the bar is a separate plugin made for it, [Window transparency](https://github.com/RootArtisan/omarchy-window-transparency). With the plugin on, the terminal starts at 65%, and its text gets lighter as the background fades.

![The theme in use](preview.png)

In other apps, the clear letters of the tour come from [Clear Text](https://github.com/RootArtisan/hypr-clear-text), an experimental Hyprland plugin of ours. Read its warnings before you install it. Without it, the slider fades the whole window, text included, up to 50%.

## If something goes wrong

**The colors did not change everywhere.** Run `omarchy theme set forest-in-the-mist` again and reopen the app. Some apps read their colors only when they start.

**The background is black or does not move.** Pick a still picture with `Super + Ctrl + Space`, then try the loop again. If it stays black: `omarchy restart shell`.

**The laptop gets warm or slow.** Use a still picture.

**The windows are not see-through, as in the tour.** That is the slider's work, not the theme's; see the section above.

## Remove it

```bash
omarchy theme set everforest
omarchy theme remove forest-in-the-mist
```

## Report a bug

[Report a bug](https://github.com/RootArtisan/omarchy-forest-in-the-mist-theme/issues/new?template=bug.yml) with the output of `omarchy version` and a picture of the screen. Check the picture for anything personal first.

## Credits

**Backgrounds generated with AI: images by Nano Banana Pro (Google), animation by Kling AI, via fal.ai.** Colours by [@root.artisan](https://www.instagram.com/root.artisan/).

## Follow us

New themes and tools, in short films: [@root.artisan on Instagram](https://www.instagram.com/root.artisan/).

See this theme in motion, and our other themes: [rootartisan.com](https://rootartisan.com/forest-in-the-mist)
