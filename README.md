# Nordr for Omarchy

Nordr uses the [Nord palette](https://www.nordtheme.com/docs/colors-and-palettes) for four winter landscapes. Two ravens recall Huginn and Muninn. A lone ash above the valley recalls Yggdrasil.

[![A moonlit fjord, a mountain pass, an ash tree above a river and the northern lights](screenshots/gallery.webp)](screenshots/intros.mp4)

[Watch all four intros](screenshots/intros.mp4)

| Wallpaper | Intro |
| --- | --- |
| [Hrafn](backgrounds/1-hrafn.webp) | [Moonlight ripples across the fjord below two ravens.](backgrounds/intros/1-hrafn.mp4) |
| [Skarð](backgrounds/2-skard.webp) | [Wind carries snow across the pass and smoke over the cabin.](backgrounds/intros/2-skard.mp4) |
| [Askr](backgrounds/3-askr.webp) | [The last light fades behind the ash tree.](backgrounds/intros/3-askr.mp4) |
| [Norðrljós](backgrounds/4-nordrljos.webp) | [The northern lights shift above the waves.](backgrounds/intros/4-nordrljos.mp4) |

Each WebP wallpaper measures 6144 × 3456 pixels. Each silent H.264 intro runs for 5.25 seconds at 3840 × 2160 and 24 frames per second.

## Local setup

From the theme directory, link the theme to Omarchy:

```sh
mkdir -p ~/.config/omarchy/themes
ln -sT "$PWD" ~/.config/omarchy/themes/nordr
```

To apply Nordr, run `omarchy theme set Nordr`.

To select the next landscape, run `omarchy theme bg next`.

If intros are off, run `omarchy theme bg intro enable`. Intros also require Hyprland animations.

## Workspace 6

[![Nordr on workspace 6 with btop on the left and the Nord palette, system stats and Cliamp on the right](preview.png)](preview.png)
