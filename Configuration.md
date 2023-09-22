To apply changes in `/configuration/*.toml` files you have to restart the program

# config.toml
```toml
[application]
host = "127.0.0.1"
port = 8080

# good to know: all POST data are sent usin stream (using multipart form)
body_limit_in_bytes = 30_000_000_000

[storage]
# currently only available storage method is 'file'
method = "file"
# directory where pastes will be saved (relative to program directory)
directory = "./data"
id_length = 7
# number of hours after paste will be deleted. Set to 0 to avoid deleting
expiration_in_hours = 0

[frontend]
# https://github.com/quick-898/copycat/wiki/Frontend (relative to program directory)
directory = "./frontend"

[frontend.svelte]
# https://github.com/quick-898/copycat/wiki/Frontend#sveltekit-support
enable_support = true
app_dir = "app"

[cors]
# allowed methods are GET and POST by default
allow_origin = "*"

[paste]
# maximum size of paste. If limit is exceeded, data will be shortened
size_limit_in_bytes = 5_000_000

# number of first n lines analyzer will scan
[analyzer.lines_limits]
server = 2_000
plugins = 2_000
ports = 2_000

[redis]
uri = "redis://127.0.0.1:6379/"
```


# ports.toml