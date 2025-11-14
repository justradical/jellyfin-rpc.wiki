# Example

```
...
  "jellyfin": {
    "url": "https://jellyfin.example.com",
    "api_key": "thisismyjellyfinapikey",
    "username": "admin",
    "music": {
      "display": {
        "details_text": "🎧 {track}",
        "state_text": "👤 {artists} 🎭 {genres}",
        "image_text": "💿 {album} ({year})"
      },
      "separator": "•",
      "status_display_type": "name"
    },
    "shows": {
      "display": {
        "details_text": "🎬 S{season-padded}E{episode-padded} {sep} {title} ({year})",
        "state_text": "🎭 {genres}",
        "image_text": "🎬 S{season-padded}E{episode-padded} {sep} {title} ({year})"
      },
      "separator": "•",
      "status_display_type": "name"
    },
    "movies": {
      "display": {
        "details_text": "🎬 {title} ({year})",
        "state_text": "🎭 {genres} {critic-score} {community-score}",
        "image_text": "🎬 {title} ({year})"
      },
      "separator": "•",
      "status_display_type": "name"
    }
  },
...
```

# Required

## `url`

The domain to your jellyfin instance. It needs to start with `http` or `https` for it to work properly!

### Examples

`"url": "http://192.168.1.2:8096"`

`"url": "https://jellyfin.example.com"`

## `api_key`

This is how the program interacts with Jellyfin. This can usually be found at `https://jellyfin.example.com/web/index.html#!/apikeys.html`. Make sure to replace `jellyfin.example.com` with your actual URL.

### Example

`"api_key": "e35de1b6507447a5ace74cc5a519e3d5"`

## `username`

Supports both strings or arrays. Arrays can be used to track multiple users.

### Examples

`"username": "myuser"`

`"username": ["myuser", "myotheruser"]`

# Display Settings (optional)

Display settings determine how the Discord Activity will show. These are the main sections:

- `music`
- `episodes`
- `movies`

In each section, there are three settings: `display`, `separator` and `status_display_type`. `display` contains additional 3 keys `details_text`, `state_text`, `image_text`.

```
...
    "movies": {
      "display": {
        "details_text": "🎬 {title} ({year})",
        "state_text": "🎭 {genres} {critic-score} {community-score}",
        "image_text": "🎬 {title} ({year})"
      },
      "separator": "•",
      "status_display_type": "name"
    }
...
```

`{}` can be used to control the format of the text.

`separator` determines what `{sep}` will parse as.

`status_display_type` determines what displays as your current activity. You can set this to `"name"` (default), `"details"` or `"state"`. The latter two will use the text you've set in `"display"."details_text"` or `"display"."state_text"` as your displayed activity instead of the name you've given your Discord app.

Here's a table of how these appear:

|   | `"music"` | `"movies"` | `"episodes"` |
| - | --------- | --------- | ----------- |
| **`"name"`** | <img alt="image" width="206" height="68" src="https://private-user-images.githubusercontent.com/6251703/498299551-d9784e1a-f8ae-45b1-bb99-9fdde50e059a.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjMxNTQ3NzksIm5iZiI6MTc2MzE1NDQ3OSwicGF0aCI6Ii82MjUxNzAzLzQ5ODI5OTU1MS1kOTc4NGUxYS1mOGFlLTQ1YjEtYmI5OS05ZmRkZTUwZTA1OWEucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTExNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTExMTRUMjEwNzU5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZGMxZTQwYzlhNjQyNDAwZWVjYmJmOWYwMGRhZTA5YTZhMDAxODA3ZWIyMzc5YzQ3YzU3OTU1YjJmNTU2NmJkZSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.o1R8QGm9qXbqacV1ii51yfkAGVJ_J-VOjxx9m8ybbcI"> | <img alt="image" width="206" height="65" src="https://private-user-images.githubusercontent.com/6251703/498306679-0f9c9353-486e-4789-ab9d-24a6725ea907.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjMxNTQ3NzksIm5iZiI6MTc2MzE1NDQ3OSwicGF0aCI6Ii82MjUxNzAzLzQ5ODMwNjY3OS0wZjljOTM1My00ODZlLTQ3ODktYWI5ZC0yNGE2NzI1ZWE5MDcucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTExNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTExMTRUMjEwNzU5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZDdhYzg5NzNkMzQ4NDU2NjE0MjRhMjc5YzRlNDEyOGNlZWZhNDBhNzEzZDk0MmU0YWJlYzRhMDE5ZWNhNTgwYiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.RLCG_yZpUyr2WPrmMPLbz2ZwRCEWYJ1u281auem2ja4"> | <img alt="image" width="207" height="65" src="https://private-user-images.githubusercontent.com/6251703/498308323-b81248ab-be94-4850-a764-12fad01a8699.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjMxNTQ3NzksIm5iZiI6MTc2MzE1NDQ3OSwicGF0aCI6Ii82MjUxNzAzLzQ5ODMwODMyMy1iODEyNDhhYi1iZTk0LTQ4NTAtYTc2NC0xMmZhZDAxYTg2OTkucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTExNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTExMTRUMjEwNzU5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MjY0ZjcxNTc1ZWFhZGFmOWVlY2U3NDMxYzI0YTlhZjlkYmVmNjI0M2JiYmNjMDIxMjZkMDBlMTA1YWFlYjgyZiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.zRWuUknrsDatmB-Y45W3EIM6Kkj571VOKOOaTwdKxGk"> |
| **`"details"`** | <img alt="image" width="206" height="66" src="https://private-user-images.githubusercontent.com/6251703/498294636-38a4be4b-8921-4427-8800-6b3def1415ec.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjMxNTQ3NzksIm5iZiI6MTc2MzE1NDQ3OSwicGF0aCI6Ii82MjUxNzAzLzQ5ODI5NDYzNi0zOGE0YmU0Yi04OTIxLTQ0MjctODgwMC02YjNkZWYxNDE1ZWMucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTExNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTExMTRUMjEwNzU5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9NDljZWJkNzY2YWQ3ZTQxYjJjN2E0YTljMTVlYzJkMzZjNzYwYjljOGJiNTU3ODBlMjIyNTNiNjQ5ZGI5NmM0MyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.aIEEy1EUDimw1un0bGWnjzML3PDOhqLF1y0PkqfMHw4"> | <img alt="image" width="207" height="66" src="https://private-user-images.githubusercontent.com/6251703/498307020-9c57f86c-185a-44fe-8ac8-9a5de7f3a378.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjMxNTQ3NzksIm5iZiI6MTc2MzE1NDQ3OSwicGF0aCI6Ii82MjUxNzAzLzQ5ODMwNzAyMC05YzU3Zjg2Yy0xODVhLTQ0ZmUtOGFjOC05YTVkZTdmM2EzNzgucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTExNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTExMTRUMjEwNzU5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MzdmNGVkN2ViYzdmMGRhNmY1OTBkNDNjYmEyZTM0M2E4MDc2ZjY5YWJjZjUyMzVjNDdlNGE0ZTU0NmY1MWY1YyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.CWArZwITqN9wGp6mhXncdOLochVn3E_cYOpvagEfmmU"> | <img alt="image" width="206" height="65" src="https://private-user-images.githubusercontent.com/6251703/498307823-e08c6f77-9849-4454-991a-322e47490e9b.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjMxNTQ3NzksIm5iZiI6MTc2MzE1NDQ3OSwicGF0aCI6Ii82MjUxNzAzLzQ5ODMwNzgyMy1lMDhjNmY3Ny05ODQ5LTQ0NTQtOTkxYS0zMjJlNDc0OTBlOWIucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTExNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTExMTRUMjEwNzU5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZjBmNWE5ZmNjNzg4ZWY3ZGIxMGMyMjc0MDVlNDU4MWM4ZjRiYzc5YmY0MTE0NzlkN2NkMzQzOTFkZjQ2OTM1NCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.MljjgSKXyC2K-B1iPgq6CWKlZvzJLtFLiZkAoe-voVg"> |
| **`"state"`** | <img alt="image" width="206" height="66" src="https://private-user-images.githubusercontent.com/6251703/498299018-2d642c24-2daa-4c7b-b3aa-de2f83d8a816.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjMxNTQ3NzksIm5iZiI6MTc2MzE1NDQ3OSwicGF0aCI6Ii82MjUxNzAzLzQ5ODI5OTAxOC0yZDY0MmMyNC0yZGFhLTRjN2ItYjNhYS1kZTJmODNkOGE4MTYucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTExNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTExMTRUMjEwNzU5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MDhlODRmYTNjMWJmNDBmOTNmMTVkZmE5NTE5N2FmZGM3N2NmM2YxYWI4ZDQ2NmVlMDIxYzNjM2QyYWEyZjUzZCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.O5sPb_rZfPP4m0cqWAjJXmVT59Z_rPwMNKw-nYOQh_w"> | <img alt="image" width="207" height="67" src="https://private-user-images.githubusercontent.com/6251703/498307403-0f3ec180-6235-4efd-b82c-96aebec6dd32.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjMxNTQ3NzksIm5iZiI6MTc2MzE1NDQ3OSwicGF0aCI6Ii82MjUxNzAzLzQ5ODMwNzQwMy0wZjNlYzE4MC02MjM1LTRlZmQtYjgyYy05NmFlYmVjNmRkMzIucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTExNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTExMTRUMjEwNzU5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZTdjN2E4MGM5ZGE4NTBjYTg0MGJmMjVkM2Y0Y2JhMDE1OTM5MzdhY2M1NjU0MjI1MjNiMzI2OGY0MjQ1NDE5YSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.vdsc5FTIGpVF7zrw0KUkpkToilM4p1EBvaaJ1j3ZR-E"> | <img alt="image" width="206" height="66" src="https://private-user-images.githubusercontent.com/6251703/498308063-a201b52c-4de3-45b6-9404-4e4b2c58178d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjMxNTQ3NzksIm5iZiI6MTc2MzE1NDQ3OSwicGF0aCI6Ii82MjUxNzAzLzQ5ODMwODA2My1hMjAxYjUyYy00ZGUzLTQ1YjYtOTQwNC00ZTRiMmM1ODE3OGQucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MTExNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTExMTRUMjEwNzU5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MDdjNmQ3MDBjMGM0MjRjOWVkZjViZjI4MDVmNGU0MTkxMWMzYzRiNDFmOTgyNWZiYjdkOGY0NmE4MDc5Njc4NSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.iU3IzoF-yIN3PyjTQDO9Z9cHK18FbRhCYWjPxjMrXn0"> |

## `music`

- `{track}` - track title
- `{album}` - album title
- `{artists}` - album artists, comma-separated
- `{genres}` - genres, comma-separated
- `{year}` - album release year
- `{version}` - Jellyfin-RPC version, used for default image_text
- `{sep}` - separator

## `episodes`

*Implemented with https://github.com/Radiicall/jellyfin-rpc/pull/177*

- `{show-title}` - the TV show title
- `{title}` - title of the episode
- `{episode}` - number of the episode, not padded - for example 5
- `{episode-padded}` - number of the episode, padded with zero - for example 05
- `{season}` - number of the season, not padded - for example 2
- `{season-padded}` - number of the season, padded with zero - for example 02
- `{year}` - release year of current episode
- `{genres}` - TV show genres
- `{version}` - Jellyfin-RPC version, used for default image_text
- `{sep}` - separator

## `movies`

- `{title}` - movie title
- `{genres}` - genres, comma-separated
- `{year}` - movie release year
- `{critic-score}` - RT critic score
- `{community-score}` - RT community score
- `{version}` - Jellyfin-RPC version, used for default image_text
- `{sep}` - separator

# Misc Settings (Optional)

## `self_signed_cert`

Set to `true` if you are using a self signed certificate for HTTPS connections.

### Example

`"self_signed_cert": true`

### Default

`"self_signed_cert": false`

## [Music](https://github.com/Radiicall/jellyfin-rpc/wiki/Music)

## [Blacklist](https://github.com/Radiicall/jellyfin-rpc/wiki/Blacklist)
