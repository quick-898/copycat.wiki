# Dynamic analyzer
Dynamic analyzer allows you to write custom detection scripts based on many factors and give solutions to users based on them.

Dynamic analyzer is powered by [Rhai](https://rhai.rs), so scripts are written in it.

You can check out examples in [/scripts/](https://github.com/quick898/copycat/tree/main/scripts).

# About
There are multiple folders in `/scripts/` directory. In these directories you can create detection scripts. These scripts will only run if the platform of the log matches the platform directory where the script is.

These directories are:
- `bukkit` - Bukkit based platforms (Bukkit, Spigot, Paper, Pufferfish, Purpur)
- `bungeecord` - for BungeeCord based platforms (BungeeCord, Waterfall)
- `fabric` - only Fabric
- `forge` - only Forge
- `global` - all platforms
- `noproxy` - all platforms that aren't proxy
- `proxy` - all platforms that are proxy
- `velocity` - only Velocity

# Script file
The Script file has 2 parts. A detection part and solution part. These parts are separated by `///`.
```
if something {
  return "SomeDetection";
} else if something2 {
  return "SomeOtherDetection";
}

///

[SomeDetection]
header = "some problem found"
solutions = []

[SomeOtherDetection]
header = "some other problem found"
solutions = []
```

## Detection part
Detection part is a valid Rhai script.

## Solution part
The Solution part is valid TOML. Every solution must have a header (which can be empty) and solutions (which can be empty too). Other fields are optional
```toml
[SomeDetection]
header = "header" # string
solutions = ["some solution 1", "some solution 2"] # list of strings, cannot be a string
private = false # bool - if true, detection will not be showed to users but can be accessed through API
detail = "detail ID" # string - ID of detail file available on /detail/ID route. File in /details/ directory must end with .md but omit the extension here
level = "warn" # enum - critical/error/warn/info - used for sorting in templates. Critical detections will be at the top. Info by default
```

# Custom functions
## log
### log.has_line(must_contain: String) -> bool
returns if some line in a log has required text

### log.has_line_permissive(must_contain: String) -> bool
same as log.has_line but case insensitive

### log.has_line(must_contain: String, detection_name: String) -> Dynamic
same as log.has_line but for text that is not always the same.

Instead of boolean it returns Dynamic. Detection name (AmbiguousPluginName in this case) is specified in the function parameter and not in the return block. Returned value is the Dynamic. To check if it is true, check if the Dynamic equals to unit (= `()`)


So for example:
```rs
let result = log.has_line("Ambiguous plugin name '{0}' for files 'plugins/{1}' and 'plugins/{2}' in 'plugins'", "AmbiguousPluginName");

if result != () {
  return result;
}
```
```toml
[AmbiguousPluginName]
header = "Two files for one plugin {0}"
solutions = ["Delete file {1}", "Delete file {2}"]
```

## plugins
### plugins.has(plugin_name: String) -> bool
returns if the server has a plugin with a name

### plugins.has_permissive(plugin_name: String) -> bool
same as plugins.has but case insensitive

### plugins.version(plugin_name: String) -> Option<String>
returns plugins.
⚠️ function returns Option so it can be used only with the custom operator `matchver` (more about custom operators below) ⚠️

## server
### server.is_proxy() -> bool
returns if the server platform is proxy

### server.is_modded() -> bool
returns if the server platform is modded

### server.is_known_version() -> bool
returns if the server version is known

### server.is_bukkit_based() -> bool
returns if the server platform is Bukkit based

### server.version() -> String
returns server version

"Unknown" if not detected. Can be used with the custom operator `matchserver`

### server.platform() -> String
returns server platform

Possible (case sensitive) return values are:
vanilla, bukkit, spigot, paper, pufferfish, purpur, fabric, forge, bungeecord, waterfall, velocity

## ports
All functions return 0 if not found. If you want to use String methods like ends_with() you need to convert port to string using `to_string()` function first.
### ports.get(plugin/mod identifier from ports.toml: String) -> i32
returns plugin/mod port

### ports.server() -> i32
returns server port

### ports.query() -> i32
returns query port

### ports.rcon() -> i32
returns RCON port

# Custom operators
Following examples should be self-explaining. Version requirements must be valid semver (maximum 2 dots).
## matchver
Check if the version matches the expression
```rs
if plugin.version("plugin_name") matchver "= 1.2.3" {}
```
## matchserver
Check if the server version matches the expression
```rs
if server.version() matchserver "< 1.19.2, >= 1.12.2" {}"
```

# Tips
- To highlight a syntax in the script files properly, use Rust syntax highlighting (but not LSP)