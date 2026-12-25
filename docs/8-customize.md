# 8. Weather, map, games and colors

## Weather

Set `label`, `latitude`, `longitude` and `units` in `_config.yml`. It uses [Open-Meteo](https://open-meteo.com), which is free for personal use and needs no account.

## Map

Set `map_query` to a city, a park, or anything you'd type into Google Maps. Don't use your home address, because this file is public.

## Games and building sets

The lists on the Play page are two spreadsheets in `assets/data`. Edit them on GitHub, or download one, edit it in Google Sheets, and download it again as CSV.

`board-games.csv`:

| Column | What to enter |
|---|---|
| Name, Min Players, Max Players | |
| Play Time, Minutes | What to show, and a number for the time filter |
| Type | Such as Co-op or Playing cards. Each one becomes a filter. |
| Who | `Little kids`, `Big kids` and `Family`, separated by a vertical bar |
| Age, Notes, Needs, Photo, Link | Optional. Photo is an image address. |

`building-sets.csv`: with a LEGO **Set Number**, the page finds the picture and the building instructions. Only sets with **Complete** set to `Yes` show up by default.

The indoor and outdoor ideas are in `play.md`. Search for `const OUT` and `const IN`.

## Homepage

- `bg_modes`: which background buttons to show, and in what order
- `photo_seconds`: how long each photo stays
- `idle_minutes`: how long before other pages go back to the photos

## Colors

The teal used on most pages is `#66FCF1`, and the card color is `#1F2833`. Search a page's file for them and replace them with your own.
