# Image Static Web Server

Image Static Web Server is a re-tagged `static-web-server` image for in-house
use.


## Origin

The image produced by this project is simply the one specified in
`KaptainPM.yaml` under `spec.main.docker.retag`, under a new name and in-house
control. Upstream source is
[static-web-server/static-web-server](https://github.com/static-web-server/static-web-server),
a small static file server written in Rust and maintained by Jose Quintana.

Upstream publishes each version as a plain tag and as `-alpine`, `-debian` and
`-fips` variants. This project uses the plain one, which is built from scratch
and holds nothing but the server.


## Versioning

The version is taken from the upstream version in `sourceTag` plus a build
counter, so `2.44.3` produces `2.44.3.1`, `2.44.3.2`, etc.

When raising `sourceTag`, pick a version whose image was built at least two
weeks ago.


## Purpose

Serves a folder of static files. It is here for sites that need more than
[image-busybox-httpd](https://github.com/kube-kaptain/image-busybox-httpd)
gives:

- **A fallback page.** A path that matches no file can be answered with a
  page of your choosing, which is what a site with client-side routes needs.
- **Response headers.** A config file can add headers by path, such as a
  content security policy or cache rules.
- **Files compressed in advance.** When turned on, a `.gz`, `.br` or `.zst`
  file beside the original is served in its place to a client that accepts
  it.

Reach for `image-busybox-httpd` first. It is far smaller and does less.


## Use

Build your own image on this one and copy your files in:

```dockerfile
FROM ghcr.io/kube-kaptain/image/image-static-web-server:2.44.3.1

COPY public/ /public/
```

Out of the box the server:

| Setting      | Default        | Set with                         |
|--------------|----------------|----------------------------------|
| Files served | `/public`      | `SERVER_ROOT`                    |
| Port         | `80`           | `SERVER_PORT`                    |
| User         | root           | `USER` in your Dockerfile        |
| Config file  | `/sws.toml`    | `SERVER_CONFIG_FILE`             |
| Fallback     | none           | `SERVER_FALLBACK_PAGE`           |
| Compressed   | off            | `SERVER_COMPRESSION_STATIC`      |

It runs as root on port 80 unless told otherwise, and it needs neither. A
site built on it should set a user and a port above 1024:

```dockerfile
FROM ghcr.io/kube-kaptain/image/image-static-web-server:2.44.3.1

COPY public/ /public/
COPY sws.toml /sws.toml

ENV SERVER_PORT=8080
ENV SERVER_FALLBACK_PAGE=/public/index.html
ENV SERVER_COMPRESSION_STATIC=true
USER 4242
EXPOSE 8080
```

The image has no shell and no user database, so `USER` takes a number.

Headers go in the config file, by path:

```toml
[advanced]

[[advanced.headers]]
source = "**/*.html"
[advanced.headers.headers]
Cache-Control = "no-cache"
Content-Security-Policy = "default-src 'self'"
```

Every option is also a flag. For the full list:

```
docker run --rm ghcr.io/kube-kaptain/image/image-static-web-server:2.44.3.1 --help
```


## Consumption

As with all publicly available images, it is okay to use this when getting
started. Once up and running, mirror it yourself, or fork this repo and retag
the upstream image under your own control.
