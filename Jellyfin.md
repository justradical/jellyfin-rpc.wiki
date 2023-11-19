## Url

The `url` is the domain to your jellyfin instance. It needs to include `http` or `https` in front of the url for it to work properly!

### Examples

`"url": "http://192.168.1.2:8096"`

`"url": "https://jellyfin.example.com"`

## Api Key

The api key is how the program interacts with Jellyfin, this can usually be found at for example https://jellyfin.example.com/web/index.html#!/apikeys.html replace `jellyfin.example.com` with your actual url.

### Example

`"api_key": "e35de1b6507447a5ace74cc5a519e3d5"`

## Username

The username variable supports both strings and arrays, this is in-case you have multiple users that you use.
 
### Examples

`"username": "myuser"`

`"username": ["myuser", "myotheruser"]`

## Blacklist

This is for libraries/media types you don't want displaying on discord

### Libraries

`libraries` accepts any string in an array and will block any content from a library with that name from being displayed

#### Example

`"libraries": ["My Secret Library", "My Other Secret Library"]`

### Media Types

`media_types` accepts media types defined in the code, these currently include `episode`, `livetv`, `movie`, `music`, `book` and `audiobook`.

#### Example

`"media_types": ["livetv", "audiobook"]`
