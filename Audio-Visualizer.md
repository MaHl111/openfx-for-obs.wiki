# Audio Visualizer

Audio Visualizer draws sound as moving bars, a curve or a waveform. It has **four layers** that are stacked in one source, and each layer can follow its own audio: for example music as bars, with your voice as a line on top.

It is a **source**, not a filter, and its background is transparent.

> [!NOTE]
> Audio Visualizer is not part of version 0.1.1. It comes with the next release.

<!-- SCREENSHOT: two layers, music as bars and voice as a waveform -->
> 📷 *Screenshot: overview.*

## Quick start

1. In the **Sources** dock, click **+** and choose **Audio Visualizer (OpenFX)**.
2. Play some music. Layer 1 follows output track 1, so it should move straight away.
3. To follow only one thing, choose it under **Audio**.
4. For a second layer, set **Layer to edit** to *Layer 2*, tick the box in the title of its group and choose its audio.

## The whole source

| Control | Range (default) | What it does |
|---------|-----------------|--------------|
| **Width** | 16–7680 px (*1280 px*) | Width of the source. |
| **Height** | 16–4320 px (*360 px*) | Height of the source. For circles, make it as high as it is wide. |
| **Layer to edit** | Layer 1–4 (*Layer 1*) | Whose settings are shown below. It doesn't switch layers on or off: the checkbox in the group's title does. |

Layer 1 is at the back and Layer 4 at the front. Only Layer 1 is on at first.

## Audio

<!-- SCREENSHOT: the settings of a layer -->
> 📷 *Screenshot: layer settings.*

**Audio** lists the six output tracks and every OBS source with sound, including Desktop Audio and your microphone.

| | One source | Output track |
|---|---|---|
| **Follows** | only that source | everything mixed into that track |
| **Volume fader** | ignored, so the picture stays the same when you turn the source down | followed |
| **Mute** | the layer falls to silence | the source is missing from the mix |

Which sources go into which track is set in OBS under **Edit → Advanced Audio Properties**.

## Style and shape

| Control | Options (default) | What it does |
|---------|-------------------|--------------|
| **Style** | Bars, Curve, Waveform (*Bars*) | *Bars* and *Curve* show how loud each frequency is, from low to high. *Waveform* shows the sound wave itself. |
| **Shape** | Straight, Circle (*Straight*) | Along a straight line, or around a circle in the middle of the source. |
| **Direction** | Up / outward, Down / inward, Both (*Up / outward*) | Which way Bars and Curve grow. |
| **Mirror left and right (low frequencies in the middle)** | on / off (*off*) | Puts the low frequencies in the middle and repeats the picture on both sides. On a circle, the low frequencies are at the bottom. Bars and Curve only. |

<!-- SCREENSHOT: the three styles, straight and as a circle -->
> 📷 *Screenshot: styles and shapes compared.*

On a circle without mirroring, the picture runs clockwise from the top. The two ends are blended where they meet, so the levels right at the top aren't exact.

## Sound

| Control | Range (default) | What it does |
|---------|-----------------|--------------|
| **Gain** | -30 to 60 dB (*10 dB*) | Makes the picture react more or less strongly. It never changes the sound. |
| **Range (quietest visible sound)** | 10–120 dB (*60 dB*) | How quiet a sound can be and still show. Higher values show quieter sounds, lower values only the loud ones. Bars and Curve only. |
| **Lowest Frequency** | 20–20000 Hz (*40 Hz*) | Where the picture starts. Bars and Curve only. |
| **Highest Frequency** | 20–20000 Hz (*16000 Hz*) | Where it ends. Bars and Curve only. |
| **Bars / Detail** | 4–256 (*64*) | Number of bars, or how detailed the curve is. |
| **Smoothness** | 0–100 % (*50 %*) | Low values react instantly, high values move calmly. High values also make a waveform a little smaller. |
| **Time Shown** | 5–60 ms (*30 ms*) | How much sound the waveform shows at once. Lower values stretch the wave. Waveform only. |

## Size and lines

| Control | Range (default) | What it does |
|---------|-----------------|--------------|
| **Layer Height** | 1–100 % (*100 %*) | Height at full loudness. On a circle, 100 % reaches the edge of the source, or the center when the direction is inward. |
| **Vertical Position** | 0–100 % (*0 %, Waveform 50 %*) | Where the baseline is, from the bottom (0 %) to the top (100 %). Straight only. |
| **Radius** | 1–100 % (*50 %*) | Size of the circle. 100 % fills the shorter side of the source, which leaves no room for growing outward. Circle only. |
| **Gap** | 0–95 % (*30 %*) | Space between the bars. |
| **Line Thickness** | 1–32 px (*3 px*) | Curve and Waveform only. |
| **Fill** | on / off (*off*) | Fills the area between the line and the baseline. Curve and Waveform only. |

## Colors

Without a gradient, a layer has one **Color**. The alpha channel of every color sets its opacity.

**Gradient** blends from **Color** to **Second Color**:

| Gradient | How it colors |
|----------|---------------|
| **None** | One color. This is the default. |
| **By height (whole layer)** | The same height always has the same color, like on a level meter. |
| **Along the baseline** | From one end to the other. On a circle without mirroring, it runs to the second color at the bottom and back again. |
| **From baseline to tip (each bar)** | Every bar shows the whole gradient, however short it is. For lines, turn on **Fill**. |
| **By loudness (one color per bar)** | Each bar has a single color, which changes as it gets louder. |

<!-- SCREENSHOT: the four gradients on the same bars -->
> 📷 *Screenshot: gradients compared.*

| Control | Range (default) | What it does |
|---------|-----------------|--------------|
| **Use a middle color** | on / off (*off*) | Adds **Middle Color** between the other two. |
| **Gradient Start** | 0–100 % (*0 %*) | Up to here, the first color is pure. |
| **Middle Color Position** | 1–99 % (*50 %*) | Place of the middle color between start and end. |
| **Gradient End** | 0–100 % (*60 %*) | From here on, the second color is pure. Lower it if you hardly ever see the second color. |

## Setups to start from

**Classic level meter:** Style *Bars*, Gradient *By height*, Color green, **Use a middle color** with yellow, Second Color red, Gradient End 80 %.

**Circle around a logo:** Width and Height both 800 px, Shape *Circle*, **Mirror left and right** on, Radius 60 %. Put your logo above it in the source list and center both.

**Music and voice:** Layer 1 with your music as *Bars*, in a color with low opacity. Layer 2 with your microphone as *Waveform*, in a bright color.

**Soft background glow:** Style *Curve*, **Fill** on, Gradient *From baseline to tip*, Color opaque and Second Color fully transparent, Smoothness 80 %.

## Troubleshooting

- **Nothing moves:** check that the layer is on, and that its audio source is playing and not muted. With an output track, check that the source is sent to that track.
- **The bars hardly move:** raise **Gain**.
- **The bars are always at the top:** lower **Gain**, or lower **Range** so that only loud sounds show.
- **The highest bars never move:** many videos and streams contain little sound above 16000 Hz. Lower **Highest Frequency**.
- **The picture is too nervous:** raise **Smoothness**.
- **A circle is cut off:** lower **Layer Height** or **Radius**.
