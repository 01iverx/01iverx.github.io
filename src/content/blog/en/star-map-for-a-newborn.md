---
title: "A Starry Sky for a New Life: Drawing a Birth Star Map with Code"
description: A friend's baby was born, and I wanted to gift her the starry sky from the exact moment of her birth. Hand-drawing it was too hard, so I built Star Map Prints—a star map poster studio powered by code and AI.
date: 2026-12-07
tags: [AI, Side Project, Astronomy, Frontend]
draft: false
translatedFrom: zh
sourceHash: 937b631604c5
---

A little while ago, a friend's baby was born.

After offering my congratulations, I started worrying about what gift to get. Clothes, toys, and traditional gold lockets are all nice, yet something felt missing. I wanted to give something she would still take out and look at when she grows up.

What I eventually landed on was this: **a star map depicting the night sky directly above the place and exact moment she was born.**

When she grows up and looks at it someday, she'll know what the sky looked like when she arrived in this world—which constellations were rising, whether the moon was full or crescent, and which planets hung near the horizon. I also hope that, like the stars, she will have the courage to explore distant places and grow up happily under this beautiful sky.

## Too Hard to Draw by Hand? Write Code Instead

The idea was romantic, but executing it was a practical challenge.

Drawing an accurate star map by hand was clearly out of the question. Placing stars one by one in illustration software would not only be tedious, it would also be hard to guarantee accuracy. There are off-the-shelf custom star map services online, of course, but their styles aren't always great, and their previews come with watermarks.

As someone who writes code every day, my first instinct was: **star positions can be calculated.** As long as you have the timestamp, latitude, and longitude, you can compute the entire sky overhead at that moment. So why not just draw it with code?

That led to [Star Map Prints](https://01iverx.github.io/star-map-prints/), a small browser-based studio for designing star map posters. The source code is on [GitHub](https://github.com/01iverx/star-map-prints).

## What It Can Do

Enter the birthplace and time, and it renders the real sky from that moment:

- **Real stars**: Over 5,000 naked-eye stars (down to magnitude 6), adjusted for precession based on the birth date and converted to local horizontal coordinates. Only stars visible above the horizon are drawn.
- **Sun, Moon, and planets**: The Moon is rendered with its actual phase and sunlit orientation for that day, and the five naked-eye planets appear right where they belong.
- **Local time**: Input time is interpreted as the birthplace's wall-clock time. The app looks up the time zone from coordinates and handles daylight saving time transitions properly.
- **Multiple layouts**: Classic pure circle, Atlas (with an azimuth ring and legend), Heritage (with a graduated ring and 16-point compass rose), plus custom designs where you can freely mix and match rings, borders, legends, color palettes, and fonts.
- **Multiple languages**: The UI supports 8 languages including Simplified Chinese, Traditional Chinese, English, Japanese, and Korean, and you can even add a seal-script stamp as a signature on the poster.

The map uses a zenith-centered azimuthal equidistant projection. Imagine lying on the ground with your head pointing north and looking up at the sky—that's why **East is on the left**. It might feel counterintuitive at first glance, but that's literally what you see when looking up.

## Designed for Print

Since it's a gift, it needs to be printed and framed in the end.

A design that looks great on screen doesn't necessarily look good in print. Dark backgrounds tend to look muddy on photo paper, thin lines can vanish under a print shop's halftone screen, and printing a full page of deep blue on a home inkjet printer is a disaster.

So I built four output modes for it:

| Mode | Best For | Adjustments Made |
|---|---|---|
| Screen | Phones, monitors | Exact colors, 2400 px PNG or SVG |
| Photo Print | Photo labs, photo paper | 300 dpi, lifted shadows, thickened hairlines |
| Print Shop | Offset printing, large format | PDF with 3 mm bleed and crop marks, stroke widths and opacity tuned for halftones |
| Home Print | Office, inkjet | Dark ink on white paper, avoids full-page ink coverage |

Exported files embed font subsets, so the SVG, PNG, JPEG, and PDF outputs look identical to the preview.

## Mostly Written by AI

To be honest, **the vast majority of the code in this project was written by AI.**

My role was more like a product manager combined with a design reviewer: clearly stating what I wanted, inspecting the results, pointing out flaws, and giving the next round of requirements. For example:

- "Capture the feel of classic star map posters, but make it look more refined."
- "Colors should adapt automatically for different output targets."
- "Why is the English UI showing Chinese default copy?"
- "Can the stamp use seal script?"

AI handled the research, library selection, coding, and tests. Ephemeris calculations use [Astronomy Engine](https://github.com/cosinekitty/astronomy), the star catalog and constellation lines come from [d3-celestial](https://github.com/ofrohn/d3-celestial), and time zone lookup uses [tz-lookup](https://github.com/photostructure/tz-lookup).

Once the code was written, I also had AI run two rounds of "self-review":

1. **Code review**: Found 7 bugs—such as race conditions during export, canvas size limits on iOS, and handling years before 100 CE—and fixed all of them.
2. **Design review**: Audited usability and visual hierarchy item by item, fixing issues like mobile preview layout, upside-down text along rings, and overly small font sizes.

One small hiccup: location search originally used OpenStreetMap, which had spotty connectivity in China, so we switched to Open-Meteo first with OSM as a fallback. Troubleshooting that on my own might have taken an entire evening.

The whole experience made one thing very clear to me: **AI dramatically shrinks the distance between "I have an idea" and "it's live."** In the past, I probably would have given up on a project like this because of the sheer workload. Now, it has become a gift I can give with my own hands.

## Final Thoughts

Code gets outdated, libraries move on, and web pages might stop loading someday.

But that printed star map will remain. The sky it captures belonged solely to her in that single moment.

May you look up at the stars when you grow up and know that you came from beneath this very sky. May you stay curious, stay brave, and always be happy.

> Want to make one for yourself or your family? Try [Star Map Prints](https://01iverx.github.io/star-map-prints/) directly.
