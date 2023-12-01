# Formats accepted

- Videos: .mp4 only (don't put it inside the project files, share as a downloadable link through a commentary on your pull request)
- Images: .png, .svg, .gif (10mb max, try to stick under 4mb)

## Videos

Please only embed videos hosted on platforms accepted by [Speedrun.com](https://www.speedrun.com/). The most common platforms are [Youtube](https://www.youtube.com/), [Bilibili](https://www.bilibili.com/), and [Twitch.tv](https://www.twitch.tv/). Use the embed option provided by the platform.

### Setup

Two setups are valid:

#### DIY

You should also record the trick yourself, as this is the preferred method.

1. Capture the game in full-screen mode without using any livestream/speedrun overlays. Optional input overlays may be included.
2. Make sure to have a debug tool attached to your game that displays the TPO's xyPosition. We recommend using either Damocles' Debug Mod [https://github.com/BrandenEK/BlasII.DebugMod] or Iscariot Debug.
3. Upload the video to your YouTube account and embed it into the file.
4. Provide a downloadable version in your pull request commentary. Use a Google Drive or similar link without any restrictions.
5. Use .mp4 format

By choosing this method, you agree to share your video under the Creative Commons Attribution-ShareAlike 4.0 International License ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode)). Ensure compliance with the license when providing the downloadable version and be explicit about any usage restrictions.

#### Actual run footage

- If a trick is performed during a run listed on Speedrun.com, you can use it. Make sure to adjust the player settings for the time the trick starts.

### Which videos can I embed?

- You can embed videos that show a technique or skip being performed.
- Make sure to adjust the player settings for the time the trick starts.

### Embedding multiple videos

- To embed multiples videos for the same technique/skip, you can use the tabs [component](https://vitepress-plugins.sapphi.red/tabs/#syntax)

**Note**: while using multiple components with the syntax **::: component_name**, you need to enclose it only once after you have added all components.

Example:

A tip inside a tab:

- Input

```markdown
:::tabs
== Video 1 name
insert video link
::: tip
Insert any tip here
== Video 2 name
insert video link
:::
```
