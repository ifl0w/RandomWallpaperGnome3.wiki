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

* Request URL
  ``` text
  https://raw.githubusercontent.com/dconnolly/chromecast-backgrounds/master/backgrounds.json
  ```
* Image info
  * Image JSON Path
    ``` text
    $[@random].url
    ```
* Author info
  * Author JSON Path
    ``` text
    $[@random].author
    ```

## NASA Picture of the day
https://api.nasa.gov/api.html#apod

You should replace the DEMO_KEY with a valid API key in the URL.

* Request URL
  ``` text
  https://api.nasa.gov/planetary/apod?api_key=DEMO_KEY&hd=true
  ```
* Image info
  * Image JSON Path
    ``` text
    $.hdurl
    ```

## Bing Picture of the day
https://stackoverflow.com/questions/10639914/is-there-a-way-to-get-bings-photo-of-the-day

* Domain
  ``` text
  https://bing.com
  ```
* Request URL
  ``` text
  http://www.bing.com/HPImageArchive.aspx?format=js&idx=0&n=1&mkt=en-US
  ```
* Image info
  * Image JSON Path
    ``` text
    $.images[0].url
    ```
  * Image URL Prefix
    ``` text
    https://bing.com
    ```

## Google Earth View
https://earthview.withgoogle.com

* Request URL
  ``` text
  https://raw.githubusercontent.com/limhenry/earthview/master/earthview.json
  ```
* Image info
  * Image JSON Path
    ``` text
    $[@random].image
    ```

## Artstation
https://www.artstation.com

Medium: digital2d, digital3d, traditional2d, traditional3d

Categories: fantasy, archviz, comic_art, concept_art, architecture, characters, creatures, environments, game_art, illustration, industrial_design, matte_painting, mecha, science_fiction, still_life, storyboards, storytelling, surreal, texturesmaterials, transport, ui, vr, vfx, weapons

* Domain
  ``` text
  https://www.artstation.com
  ```
* Request URL
  ``` text
  https://www.artstation.com/random_project.json?&medium=digital2d&category=fantasy
  ```
* Image info
  * Image JSON Path
    ``` text
    $.assets[0].image_url
    ```
* Post info
  * Post JSON Path
    ``` text
    $.permalink
    ```
* Author info
  * Author JSON Path
    ``` text
    $.user.username
    ```
  * Author URL JSON Path
    ``` text
    $.user.permalink
    ```

## Wallpaper Abyss
https://wall.alphacoders.com

You should replace the YOUR_KEY with a valid API key in the URL.

Usage of API: https://wall.alphacoders.com/api.php

* Domain
  ``` text
  https://wall.alphacoders.com
  ```
* Request URL
  ``` text
  https://wall.alphacoders.com/api2.0/get.php?auth=YOUR_KEY&method=category&sort=rating&id=3&width=2560&height=1440&operator=equal
  ```
* Image info
  * Image JSON Path
    ``` text
    $.wallpapers[@random].url_image
    ```
* Post info
  * Post JSON Path
    ``` text
    $.wallpapers[@random].url_page
    ```
* Author info
  * Author JSON Path
    ``` text
    $.wallpapers[@random].user_name
    ```
  * Author URL JSON Path
    ``` text
    $.wallpapers[@random].user_id
    ```
  * Author URL Prefix
    ``` text
    https://alphacoders.com/author/view/
    ```

## HD Wallpapers
https://github.com/matjam/hd-wallpapers

Originally from reddit, will accept PRs. Collection of nice 4K backgrounds.

* Domain
  ``` text
  https://github.com/matjam/hd-wallpapers
  ```
* Request URL
  ``` text
  https://raw.githubusercontent.com/matjam/hd-wallpapers/master/backgrounds.json
  ```
* Image info
  * Image JSON Path
    ``` text
    $[@random].url
    ```

## Moebooru
Imageboards based on Moebooru like [Konachan](https://konachan.net) and Yandere (currently broken)<br>
API documentation can be found at https://konachan.net/help/api<br>
Possible tags: https://konachan.net/help/cheatsheet

* Domain
  ``` text
  https://konachan.net
  ```
* Request URL
  ``` text
  https://konachan.net/post.json?limit=5&page=1&tags=width:>=2560+height:>=1440+order:random+rating:safe
  ```
* Image info
  * Image JSON Path
    ``` text
    $[@random].file_url
    ```
* Post info
  * Post JSON Path
    ``` text
    $[@random].id
    ```
  * Post URL Prefix
    ``` text
    https://konachan.net/post/show/
    ```
* Author info
  * Author JSON Path
    ``` text
    $[@random].author
    ```
  * Author URL JSON Path
    ``` text
    $[@random].creator_id
    ```
  * Author URL Prefix
    ``` text
    https://konachan.net/user/show/
    ```

## Danbooru
Imageboards based on danbooru like [danbooru.donmai.us](https://danbooru.donmai.us/posts?tags=rating:general)<br>
API documentation can be found at https://danbooru.donmai.us/wiki_pages/help:api<br>
Possible tags and limitations (more than two tags need authentication): https://danbooru.donmai.us/wiki_pages/help:cheatsheet#dtext-n5


* Domain
  ``` text
  https://danbooru.donmai.us/
  ```
* Request URL
  ``` text
  https://danbooru.donmai.us/posts.json?limit=5&page=1tags=ratio:1.5..2+width:>=2560+height:>=1440+order:random+rating:general
  ```
* Image info
  * Image JSON Path
    ``` text
    $[@random].file_url
    ```
* Post info
  * Post JSON Path
    ``` text
    $[@random].id
    ```
  * Post URL Prefix
    ``` text
    https://danbooru.donmai.us/posts/
    ```
* Author info
  * Author JSON Path
    ``` text
    $[@random].tag_string_artist
    ```
  * Author URL JSON Path
    ``` text
    $[@random].uploader_id
    ```
  * Author URL Prefix
    ``` text
    https://danbooru.donmai.us/users/
    ```

## Unsplash API
With the deprecation of _source.unsplash.com_ is mandatory to use the **Unsplash API**, so this is a quick workaround waiting for the official support in the Gnome Extension.
Follow [Unsplash official instructions](https://unsplash.com/documentation#creating-a-developer-account) to register a Developer Account and  obtain an app API Key, then use the [Random Photo API](https://unsplash.com/documentation#get-a-random-photo) to obtain a new wallpaper. Any additional filter (_orientation_, _content_filter_, etc.) can be added to Request URL after the count

* Request URL
  ``` text
  https://api.unsplash.com/photos/random?client_id=[YOUR_API_KEY_HERE]&count=1
  ```
* Image info
  * Image JSON Path
    ``` text
    $[0].urls.full
    ```
* Post info
  * Post JSON Path
    ``` text
    $[0].links.html
    ```
* Author info
  * Author JSON Path
    ``` text
    $[0].user.name
    ```
  * Author URL JSON Path
    ``` text
    $[0].user.links.html
    ```


<!-- Template to copy:
* Domain
  ``` text
  https://example.com
  ```
* Request URL
  ``` text
  https://example.com/api/v1…
  ```
* Image info
  * Image JSON Path
    ``` text
    $[@random].file_url
    ```
  * Image URL Prefix
    ``` text
    
    ```
* Post info
  * Post JSON Path
    ``` text
    $[@random].id
    ```
  * Post URL Prefix
    ``` text
    https://example.com/post/show/
    ```
* Author info
  * Author JSON Path
    ``` text
    $[@random].author
    ```
  * Author URL JSON Path
    ``` text
    $[@random].creator_id
    ```
  * Author URL Prefix
    ``` text
    https://example.com/user/show/
    ```
-->