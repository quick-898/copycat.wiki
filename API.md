# Authentication
Standard API endpoints are accessible for everyone if `api.public` option in config is set to true.

You can set API KEY by setting environment variable `API_KEY`. To authenticate request, send API key in `X-API-KEY` header.

Response content type is `application/json`. :warning: Field names are converted into camelCase ⚠️ . *Option<T>* values returns `null` in response if the Option is *None*.

Error response looks like this:
```rs
struct DefaultResponse {
    pub error: bool,
    pub message: Option<String>,
}
```

# Standard endpoints
## /api/all/:id - GET
```rs
struct Response {
    plugins: HashMap<String, String>,
    platform: Platform,
    version: Option<String>,
    is_modded: bool,
    is_proxy: bool,
    is_bukkit_based: bool,
    ports: Ports,
}

enum Platform {
    Vanilla,
    CraftBukkit,
    Spigot,
    Paper,
    Pufferfish,
    Purpur,
    Fabric,
    Forge,
    BungeeCord,
    Waterfall,
    Velocity,
}

struct Ports {
    vanilla: VanillaPorts,
    plugins: HashMap<String, u16>,
    mods: HashMap<String, u16>,
}

struct VanillaPorts {
    server: Option<u16>,
    query: Option<u16>,
    rcon: Option<u16>,
}
```

## /api/about/:id - GET
```rs
struct Response {
    platform: Platform,
    version: Option<String>,
    is_bukkit_based: bool,
    is_modded: bool,
    is_proxy: bool,
}
```

## /api/plugins/:id - GET
JSON items are automatically sorted by plugin name
```rs
type Response = Vec<Plugin>;

struct Plugin {
    name: String,
    version: String,
}
```

## /api/ports/:id - GET
```rs

struct Response {
    vanilla: VanillaPorts,
    plugins: HashMap<String, u16>,
    mods: HashMap<String, u16>,
}

struct VanillaPorts {
    server: Option<u16>,
    query: Option<u16>,
    rcon: Option<u16>,
}
```

## /api/leaks/:id - GET
returns suspicious lines that may convict user from using leaked software
```rs
type Response = Vec<String>;
```

# Admin endpoints
Admin endpoints requires authentication even if disabled in config. If API key is not set on the server, response will return an error.

## /api/admin/scripts/:platform - GET
```rs
type Response = Vec<Entry>;

struct Entry {
    file_name: String,
    content: String,
    path: PathBuf,
    absolute_path: PathBuf,
}
```

## /api/admin/regenerate_content_types - POST
Regenerates content types for all pastes
```rs
struct Response {
    success: bool,
    message: Option<String>,
}
```

## /api/admin/scripts/create/:platform/:file_name - POST
```rs
struct Response {
  success: bool,
  message: Option<String>,
}
```

# Frontend endpoints

## /api/frontend/paste/:id - GET
```rs
struct NoLogResponse {
    content: String,
    paste_type: PasteType,
}

struct LogResponse {
    version: String,
    platform: Platform,
    detections: Vec<Detection>,
    html: String,
    paste_type: PasteType,
}

#[serde(rename_all = "lowercase")]
enum PasteType {
    Log,
    Json,
    Yaml,
    Other,
}

enum Platform {
    Vanilla,
    CraftBukkit,
    Spigot,
    Paper,
    Pufferfish,
    Purpur,
    Fabric,
    Forge,
    BungeeCord,
    Waterfall,
    Velocity,
}

struct Detection {
    pub header: String,
    pub solutions: Vec<String>,
    pub private: Option<bool>,
    pub detail: Option<String>,
    pub level: Option<DetectionLevel>,
}
```

## /api/frontend/detail/:detail_id - GET
```rs
struct Response {
    markdown: Option<String>,
}
```