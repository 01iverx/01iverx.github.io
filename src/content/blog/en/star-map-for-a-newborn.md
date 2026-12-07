---
title: A Starry Sky for a New Life
description: A friend's baby was born, and I wanted to gift her a sky map of the exact moment she arrived—so I built Star Map Prints, a star map poster studio powered by code and AI.
date: 2026-12-07
tags: [AI, Side Project, Astronomy, Frontend]
draft: false
translatedFrom: zh
sourceHash: fbb1f1346cdb
---

A little while ago, a friend of mine had a baby.

After offering my congratulations, I started stressing over what gift to get. Clothes, toys, a gold longevity lock—all great options, yet something felt missing. I wanted to give something she would still pull out and look at years later when she grows up.

What I finally landed on was: **a star map depicting the night sky directly overhead at the exact moment and place she was born.** (Plus a red envelope)

When she's older and happens to come across this print one day, she'll know what the sky looked like the moment she came into the world—which constellations were rising, whether the moon was full or a crescent, and which planets were hanging near the horizon. I also hope she never loses that sense of wonder when looking up at the stars, has the courage to explore further, and grows up happy beneath this beautiful sky.

## Too Hard to Draw by Hand, So I Wrote Code

Clearly, there's no way I could draw an accurate star map by hand. Placing stars one by one in a graphics editor? Even more out of the question. There are off-the-shelf custom star map services online, sure, but the styles weren't quite to my taste, and previews come with watermarks (or even cost money).

As an engineer who spent years building mapping software, I fell back on code: **star positions can be calculated.** Given a timestamp and geographic coordinates, you can compute the entire sky overhead at that exact instant.

That's how [Star Map Prints](https://01iverx.github.io/star-map-prints/) was born—a small browser-based studio for designing star map posters. The source code is on [GitHub](https://github.com/01iverx/star-map-prints).

## What It Can Do

Enter a birthplace and birth time, and it renders the real sky at that moment:

- **Real stars**: Over 5,000 naked-eye stars (down to magnitude 6), corrected for precession to the birth date and transformed into local horizontal coordinates. Only the sky visible above the horizon is drawn.
- **Sun, Moon, and planets**: The Moon is rendered with its actual phase and sunlit orientation for that day, and the five naked-eye planets appear right where they belong.
- **Local time**: Input is interpreted as the birthplace's "wall clock time." The app looks up the time zone from latitude and longitude and handles Daylight Saving Time transitions properly.
- **Multiple layouts**: A classic clean circle, Atlas with an azimuth ring and legend, Heritage with a graduated dial and 16-point compass rose, plus custom designs where you can mix and match rings, borders, legends, color palettes, and fonts.
- **Multiple languages**: The UI supports 8 languages including Simplified Chinese, Traditional Chinese, English, Japanese, and Korean, and you can add a seal script stamp on the poster as a signature.

The star map uses a zenith-centered azimuthal equidistant projection. Imagine lying on the ground with your head pointing north and looking straight up—which puts **East on the left**. It might feel counterintuitive at first glance, but that's literally what you see when you look up at the real sky (it's also how my brain tells north, south, east, and west apart in real life).

## Designed for Print

Since it's a gift, it eventually has to be printed and framed.

Having done some poster design back in college, I knew a bit about UI fundamentals. A design that looks great on screen doesn't necessarily look good on paper. Dark backgrounds tend to look muddy on photo paper, hairlines can vanish completely under a print shop's halftone screen, and printing a full page of deep navy on a home inkjet printer is downright unusable.

So I built four output modes:

| Mode | Best For | Adjustments Made |
|---|---|---|
| Screen | Phones, monitors | Exact colors, 2400 px PNG or SVG |
| Photo Print | Photo labs, photo paper | 300 dpi, lifted shadows, thickened hairlines |
| Print Shop | Offset printing, large format | PDF with 3 mm bleed and crop marks, stroke widths and opacity tuned for halftones |
| Home Print | Office, inkjet | Dark ink on white paper, no full-page ink coverage |

Exported files embed font subsets, so the SVG, PNG, JPEG, and PDF look identical to the preview.

## Mostly Written by AI

To be honest, **the vast majority of the code in this project was written by AI.**

My role felt much more like a product manager combined with a design reviewer: articulating what I wanted, inspecting the output, nitpicking, and giving the next round of instructions. Things like:

- "Take inspiration from classic star map posters, but make it feel more refined."
- "Colors should automatically adapt to different output targets."
- "Why is the English UI showing Chinese default copy?"
- "Can the stamp use seal script?"

AI handled the research, library selection, coding, and tests. Ephemeris calculations use [Astronomy Engine](https://github.com/cosinekitty/astronomy), star catalogs and constellation lines come from [d3-celestial](https://github.com/ofrohn/d3-celestial), and time zone lookups use [tz-lookup](https://github.com/photostructure/tz-lookup).

Once it was written, I had AI run two rounds of "self-review":

1. **Code review**: Caught 7 bugs—including export race conditions, canvas size limits on iOS, and handling years before 100 CE—and fixed all of them.
2. **Design review**: Audited usability and visual hierarchy item by item, fixing mobile previews, upside-down text along rings, and overly small font sizes.

One small hiccup along the way: location search originally used OpenStreetMap, which was flaky from mainland China, so we switched to Open-Meteo primary with OSM as a fallback. Troubleshooting something like that manually might have eaten up an entire evening.

The whole experience gave me a very tangible sense of something: **AI has dramatically shortened the distance between "I have an idea" and "it's live."** In the past, I probably would have given up on a project like this because of the sheer workload. Now, it's a gift I can give with my own hands.

## Final Thoughts

Code goes stale, libraries get upgraded, and one day the web page might stop loading.

But that printed star map will stay. The sky it captures belonged to her alone in that single moment.

When you look up at the stars as you grow older, may you know they witnessed your arrival. May you stay curious, stay brave, and always be happy.

> Want to make one for yourself or your family? Give [Star Map Prints](https://01iverx.github.io/star-map-prints/) a try.
