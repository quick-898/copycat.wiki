There are 5 required files in `/frontend/` directory - `index.htmpl`, `log.htmpl`, `yaml.htmpl`, `json.htmpl` and `other.htmpl`. All of these are template files.

`index.htmpl` has content shown on index page. Other files has content shown on paste according to their type.

Every file except `index.htmpl` must contain text `##content##`, which will be replaced with paste content.

# Template engine
Thanks to [Tera template engine](https://keats.github.io/tera/), you can show server data to the user.

If you're unsure about how this works, check out [/frontend/](https://github.com/quick-898/copycat/tree/main/frontend/).
## Template signatures
### log.htmpl
```rs
// This means you can show id or log detections/info in the template. If you're unsure how, check out /frontend/ directory in this repository or Tera documentation
struct LogTemplate {
    id: String,
    detections: Vec<Detection>,
    info: LogInfo,
}

struct Detection {
    pub header: String,
    pub solutions: Vec<String>,
    pub private: Option<bool>,
    pub detail: Option<String>,
    pub level: Option<DetectionLevel>,
}

struct LogInfo {
    pub platform: String,
    pub version: String,
    pub is_modded: bool,
    pub is_proxy: bool,
    pub is_bukkit_based: bool,
}
```
### yaml.htmpl, json.htmpl and other.htmpl
```rs
// This means you can use {{ id }} in template, which will be replaced with paste id instead
struct <Type>Template {
  id: String,
}

```

# Assets dir
You can create `/assets/` directory in `/frontend/`. These files will be available on '/assets` route.

This means that if you upload favicon.ico to /assets/, code in templates will look like this: `<link href="/assets/favicon.ico" ...>`

# Is it possible to write frontend in JavaScript framework?
Yes if you know what are you doing and follow few rules:

- HTML must be prerendered, not injected through JavaScript (so there's `##content##`)
- Don't forget to rename `index.html` to `index.htmpl`
- To host static JS/CSS files, you can use SvelteKit support.

Template syntax like {{ id -}} might be invalid for your framework build tool. In that case you have to use some placeholder like ###id### and replace it in the build. Also you may need to make changes in paths to static files if you're using other framework than SvelteKit.

## SvelteKit support
SvelteKit support option in config just allows you to statically host SvelteKit appDir in `/frontend/` directory.

**appDir name can't start with underscore.** You can change this in [svelte.config.js](https://kit.svelte.dev/docs/configuration#appdir).

For building SvelteKit app, use [adapter-static](https://kit.svelte.dev/docs/adapter-static).

# Good to know
- If you want to write frontend in Tailwind without worrying about framework/build tool specific things, [Tailwind Standalone CLI](https://tailwindcss.com/blog/standalone-cli) might be useful
- To apply changes in frontend files, just edit and save the files, no restart is needed