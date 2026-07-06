## Remember to read the [installation instructions](https://github.com/Radiicall/jellyfin-rpc/wiki/Installation) first if you haven't

## Config file location

Default config path depends on OS

Windows: `%appdata%\jellyfin-rpc\main.json`

Linux/macOS: `~/.config/jellyfin-rpc/main.json`

Config file can also be specified with `--config` or `-c`

## Showing the config file

A fully filled out config would look something like this

```
{
    "jellyfin": {
        "url": "https://example.com",
        "api_key": "sadasodsapasdskd",
        "username": ["my_first_user", "my_second_user"],
        "music": {
            "display": ["year", "album", "genres"],
            "separator": "-"
        },
        "blacklist": {
            "media_types": ["music", "movie", "episode", "livetv"],
            "libraries": ["Anime", "Anime Movies"]
        }
    },
    "discord": {
        "application_id": "1053747938519679018",
        "buttons": [
            {
                "name": "dynamic",
                "url": "dynamic"
            },
            {
                "name": "dynamic",
                "url": "dynamic"
            }
        ]
    },
    "imgur": {
        "client_id": "asdjdjdg394209fdjs093"
    },
    "images": {
        "enable_images": true,
        "imgur_images": true
    }
}
```

but all of that isn't needed to make the code work, for that you'd only need this.

```
{
    "jellyfin": {
        "url": "https://example.com",
        "api_key": "sadasodsapasdskd",
        "username": "your_username_here"
    }
}
```

Not that much right? That's because there are defaults for most of these options, with this barebones config you wouldn't get any images but apart from that it's fully functional.

## Instructions

Now then, lets continue on with the setup

### Jellyfin server URL
The first thing you need is the url to your server, it will look something like one of these
- `http://192.168.1.2:8096`
- `http://[2001:4647:aa09:0:b62e:99ff:fe15:984d]:8096`
- `https://jf.radical.fun`
###### NOTE: The http/https part is important, without it the script will crash

![URL shown in browser with red arrow pointed at it](https://github.com/Radiicall/jellyfin-rpc/assets/66682497/d3c11318-1b24-4f50-b36b-119d60ea59ed)

### Jellyfin API key
The next thing you'll need is an API key, you can get one at
http(s)://your_jellyfin_url/web/#!/apikeys.html

1. Click the plus here

![API Key page with arrow pointed to plus button](https://github.com/Radiicall/jellyfin-rpc/assets/66682497/6dc2492f-4c95-487a-96e2-dd11ce89f520)

2. Choose a name

![Picture of API Key creation UI](https://github.com/Radiicall/jellyfin-rpc/assets/66682497/fed20047-d285-4d6a-912e-abcfc2a1991c)

3. Copy the key

![Arrow pointed at newly created API key](https://github.com/Radiicall/jellyfin-rpc/assets/66682497/da494f07-7414-4683-8a2b-00cc02cb2930)

### Jellyfin User Token

Alternatively, if you don't have administrator access to the Jellyfin server in question, you may use a user token instead, there's many methods for obtaining a user token, but none of them are "simple", and is therefore not recommended for "casual" users.

The easiest way of obtaining your token is by fetching it directly from your browser storage, Firefox and other gecko based browsers allows you to do this by pressing shift+f9 whilst on your Jellyfin website, navigate to Local Storage, then to the entry named after your endpoint. You should now see a stored object named "jellyfin_credentials", which will contain your user token, or "AccessToken" within it, simply paste this into your main.json config, and everything should work as they would with an API key.

![image](https://github.com/user-attachments/assets/0f3bb11e-0e52-45ab-a4d7-7f4095783650)


### Jellyfin username
You also need your username, this is the one you use to log in
![Username entered into login screen of Jellyfin](https://github.com/Radiicall/jellyfin-rpc/assets/66682497/8cefb179-4ed4-418c-9ea0-b60702aede17)

### OPTIONAL

### Discord Application ID
You can make a discord application by going <a href="https://discord.com/developers/applications">here</a>.

1. Click "New Application"

![Arrow pointing to "New Application" button](https://github.com/Radiicall/jellyfin-rpc/assets/66682497/b3cbce7e-0eca-4a8a-98f2-a0f9f3e25c8d)

2. then click "Create"

![Creation screen](https://github.com/Radiicall/jellyfin-rpc/assets/66682497/f784fb96-0ff6-410d-a041-76c614a1ce08)

3. then click "Copy" on the Application ID

![Red box around newly created application id](https://github.com/Radiicall/jellyfin-rpc/assets/66682497/2d1733eb-738b-4494-b3e7-35d991b49c2e)

### Imgur API
For the imgur api to work you have to do this in the config
```
"images": {
    "enable_images": true,
    "imgur_images": true
}
```

1. Go to Imgur's [application registration page](https://api.imgur.com/oauth2/addclient).
2. Enter any name for the application and pick OAuth2 without a callback URL as the authorisation type.
3. Submit the form to obtain your application's client ID.

Tutorial stolen from <a href="https://github.com/phin05/discord-rich-presence-plex#obtaining-an-imgur-client-id">discord-rich-presence-plex</a>
