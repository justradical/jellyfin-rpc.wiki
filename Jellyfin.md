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
      "separator": "•"	    
    },
    "shows": {
      "display": {
        "details_text": "🎬 S{season-padded}E{episode-padded} {sep} {title} ({year})",
        "state_text": "🎭 {genres}",
        "image_text": "🎬 S{season-padded}E{episode-padded} {sep} {title} ({year})"
      },
      "separator": "•"
    },
    "movies": {
      "display": {
        "details_text": "🎬 {title} ({year})",
        "state_text": "🎭 {genres} {critic-score} {community-score}",
        "image_text": "🎬 {title} ({year})"
      },
      "separator": "•"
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
- `shows`
- `movies`

In each section, there are two settings `display` and `separator`. `display` contains additional 3 keys `details_text`, `state_text`, `image_text`.
```
...
    "movies": {
      "display": {
        "details_text": "🎬 {title} ({year})",
        "state_text": "🎭 {genres} {critic-score} {community-score}",
        "image_text": "🎬 {title} ({year})"
      },
      "separator": "•"
    }
...
```
`{}` can be used to control the format of the text.
`separator` determines what `{sep}` will parse as.

## `music`

- `{track}` - track title
- `{album}` - album title
- `{artists}` - album artists, comma-separated
- `{genres}` - genres, comma-separated
- `{year}` - album release year
- `{version}` - Jellyfin-RPC version, used for default image_text
- `{sep}` - separator

## `shows`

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