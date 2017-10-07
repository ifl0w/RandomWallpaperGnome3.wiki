# Introduction
coming soon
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
