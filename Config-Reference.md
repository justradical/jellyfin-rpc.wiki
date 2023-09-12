# Options

"Default" is what it does if its not specified in the config, so dont worry about including the defaults if you arent customizing that variable.

## Jellyfin

### Url

The `url` is the domain to your jellyfin instance. It needs to include `http` or `https` in front of the url for it to work properly!

#### Examples

`"url": "http://192.168.1.2:8096"`

`"url": "https://jellyfin.example.com"`

### Api Key

The api key is how the program interacts with Jellyfin, this can usually be found at for example https://jellyfin.example.com/web/index.html#!/apikeys.html replace `jellyfin.example.com` with your actual url.

#### Example

`"api_key": "e35de1b6507447a5ace74cc5a519e3d5"`

### Username

The username variable supports both strings and arrays, this is in-case you have multiple users that you use.
 
#### Examples

`"username": "myuser"`

`"username": ["myuser", "myotheruser"]`

### Music

This section is for customizing music display

#### Display

This is how your music activity should be displayed, for example if it should include the album, release year and/or genres.

They get put into the activity in the order they are written in.

##### Example

`"display": ["year", "album", "genres"]`

##### Default

`"display": ["genres"]`

#### Separator

How the album, year, etc will be separated. If a string is entered only the first character will be used!

##### Default

`"separator": "-"`

### Blacklist

This is for libraries/media types you don't want displaying on discord

#### Libraries

`libraries` accepts any string in an array and will block any content from a library with that name from being displayed

##### Example

`"libraries": ["My Secret Library", "My Other Secret Library"]`

#### Media Types

`media_types` accepts media types defined in the code, these currently include `episode`, `livetv`, `movie`, `music`, `book` and `audiobook`.

##### Example

`"media_types": ["livetv", "audiobook"]`

## Discord

### Application Id

This is the application id used for displaying content, changing this will allow you to change the "Jellyfin" title in discord. You can make a new app here https://discord.com/developers/applications

#### Default

`"application_id": "1053747938519679018"`

### Buttons

This is for customizing buttons on discord, by default it shows dynamic buttons.

You can have 1 dynamic button and 1 custom button by keeping one of the buttons with name/url as `dynamic`, you can also make it only display 1 button by completely omitting the other one, and if you make an empty array it will display no buttons.

#### Example

```
"buttons": [
    {
        "name": "YouTube Channel",
        "url": "https://youtube.com/channelhere",
    },
    {
        "name": "dynamic",
        "url": "dynamic",
    }
]
```

#### Default

```
"buttons": [
    {
        "name": "dynamic",
        "url": "dynamic",
    },
    {
        "name": "dynamic",
        "url": "dynamic",
    }
]
```

## Imgur

Options for imgur, only used for providing the imgur client id currently

### Client Id

The client id from imgur, used for uploading image files for usage in discord.

#### Example

`"client_id": "e1ec4c62ded2f58"`

## Images

Just a couple of booleans to enable images

### Enable Images

This can be true or false, if this is set to true images will work and it will try to directly use your jellyfin url to display the image

#### Default

`"enable_images": true`

### Imgur Images

Depends on `enable_images` being set to `true` and a `client_id` being set

This can be true or false, if this is set to true it will use an imgur url for the image instead of your jellyfin url

#### Default

`"imgur_images": false`
