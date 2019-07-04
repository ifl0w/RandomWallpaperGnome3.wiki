# Introduction
The generic JSON source can be used to retrieve images from a wide verity of different JSON APIs but this requires some knowledge of the API that you want to use. If you do not know how these things work and you do not understand this site, then you can simple use the other sources or use the [example configurations](#chromecast-images).

First of all you need a valid URL that responds with a JSON document that contains an URL to the image that you want to use. This is the `Request URL`.
You also need to specify the `JSON Path` to the image URL in the response. This is done in a custom query language. 
There is also an option for a `Image URL prefix` for the image URL if the URL does not contain the domain. (e.g. Bing)

# JSON Path

`$` describes the root element of the response.

Child objects and array elements can be accessed the same way as in JavaScript.
Array access also supports the special index `@random` which will select a random element of the array. This Can be used if the response contains multiple images.

Example response object:
```
{
  "someKey": [
    {
       "someOtherKey": "content",
       "quality": ["https://example.org/HD1.png", "https://example.org/SD1.png"]
    },
    {
       "someOtherKey": "content",
       "quality": ["https://example.org/HD2.png", "https://example.org/SD2.png"]
    }
  ]
}
```
The select query could look like: `$.someKey[@random].quality[0]`

# Examples
## Chromecast Images
https://github.com/dconnolly/chromecast-backgrounds/

Request URL:
`https://raw.githubusercontent.com/dconnolly/chromecast-backgrounds/master/backgrounds.json`

JSON Path: `$[@random].url`

Image URL prefix: ` `

## NASA Picture of the day
https://api.nasa.gov/api.html#apod

You should replace the DEMO_KEY with a valid API key in the URL.

Request URL:
`https://api.nasa.gov/planetary/apod?api_key=DEMO_KEY&hd=true`

JSON Path: `$.hdurl`

Image URL prefix: ` `

## Bing Picture of the day
https://stackoverflow.com/questions/10639914/is-there-a-way-to-get-bings-photo-of-the-day

Request URL: `http://www.bing.com/HPImageArchive.aspx?format=js&idx=0&n=1&mkt=en-US`

JSON Path: `$.images[0].url`

Image URL prefix: `http://www.bing.com`

## Google Earth View
https://earthview.withgoogle.com

Request URL: `https://raw.githubusercontent.com/limhenry/earthview/master/earthview.json`

JSON Path: `$[@random].image`

Image URL prefix: ` `

## Artstation
https://www.artstation.com


Medium: digital2d, digital3d, traditional2d, traditional3d

Categories: fantasy, archviz, comic_art, concept_art, architecture, characters, creatures, environments, game_art, illustration, industrial_design, matte_painting, mecha, science_fiction, still_life, storyboards, storytelling, surreal, texturesmaterials, transport, ui, vr, vfx, weapons

Request URL: `https://www.artstation.com/random_project.json?&medium=digital2d&category=fantasy`

JSON Path: `$.assets[0].image_url`

Image URL prefix: ` `

## Wallpaper Abyss
https://wall.alphacoders.com

You should replace the YOUR_KEY with a valid API key in the URL.

Usage of API: https://wall.alphacoders.com/api.php

Request URL: `https://wall.alphacoders.com/api2.0/get.php?auth=YOUR_KEY&method=category&sort=rating&id=3&width=2560&height=1080&operator=equal`

JSON Path: `$.wallpapers[@random].url_image`

Image URL prefix: ` `

## HD Wallpapers
Originally from reddit, will accept PRs. Collection of nice 4K backgrounds.

https://github.com/matjam/hd-wallpapers

Request URL: `https://raw.githubusercontent.com/matjam/hd-wallpapers/master/backgrounds.json`

JSON Path: `$[@random].url`

Image URL prefix: (blank)