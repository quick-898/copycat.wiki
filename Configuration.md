To apply changes in `/configuration/*.toml` files you have to restart the program.

You can use environment variables to overwrite config values, prefix is 'COPYCAT' and separator underscore, so for example `COPYCAT_application_host`

# config.toml
```toml
[application]
host = "127.0.0.1"
port = 8080

# good to know: all POST data are sent using stream (multipart form) with exception of API upload.
body_limit_in_bytes = 30_000_000_000

[storage]
# currently only available storage method is 'file'
method = "file"
# directory where pastes will be stored. Relative to program directory
directory = "./data"
id_length = 7
# number of hours after paste will be deleted. Set to 0 to avoid deleting
expiration_in_hours = 0

# https://github.com/quick-898/copycat/wiki/Frontend
[frontend]
# Relative to program directory
directory = "./frontend"

# https://github.com/quick-898/copycat/wiki/Frontend#sveltekit-support
[frontend.svelte]
enable_support = true
# cannot start with underscore
app_dir = "app"

# allowed methods are GET and POST by default
[cors]
allow_origin = "*"

[paste]
# maximum size of paste. Will be shortened if limit exceeded
size_limit_in_bytes = 5_000_000

# https://github.com/quick-898/copycat/wiki/Analyzer
[analyzer]
# delimiter for messages with no log level that doesn't appear in
# console/logs by default, usually messages from panel/host
custom_highlighting_delimiters = ["Multicraft]", "PebbleHost]", "PebbleHost Loader]"]

# number of first n lines analyzer will scan
[analyzer.lines_limits]
server = 2_000
plugins = 2_000
ports = 2_000

# https://github.com/quick-898/copycat/wiki/API
[api]
# is API accessible without API key?
public = false

[redis]
uri = "redis://127.0.0.1:6379/"
```

# ports.toml
To detect port for plugin/mod, the text in configuration needs to contain part of message where port appears.
```toml
[ports.plugins]
votifier = ["Votifier enabled on socket"]
geyser = ["Geyser started on"]
dynmap = ["Web server started on address"]
simplevoicechat = ["[voicechat] Server started at port"]
plan = ["Webserver running on PORT"]

[ports.mods]
simplevoicechat = [
    "[voicechat/] Server started at port",
    "[voicechat] Server started at port"
]
```