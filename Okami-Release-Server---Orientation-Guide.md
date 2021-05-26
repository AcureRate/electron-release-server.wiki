# Okami Release Server

## General

The Okami Release Server (ORS) is based on the electron-release-server project.
It was enhanced by the referral-ai team to add multiple features.
One of them is the addition of "Flows" (Okami scraping scripts) as assets (on top of .exe, etc.)

## DB Collections

The ORS works with Sails which allows abstraction over multiple stores. In our deployment, we use Mongo DB as our store.
There are 4 collections we use:

1. asset: - holds the various assets - for each there's a name, hash, filetype, fd, size, version, platform, download_count, asset_version
platform can be "windows_32", "windows_64" or "flows"

2. channel
3. session
4. version

## Under the hood

Some general description of how the release server is working behind the scenes:

There are 3 groups of files/code that are in the heart of the ORS (there are many more files, but these are where most of the "action" occurs)

1. api
> * api/controllers - responsible for the logic of the "CRUD" operations (creating, destroying, downloading, uploading, etc.)
> * api/models - responsible for the structure/properties of each object (e.g. what are the properties of an "asset"?)
> * api/services - generic functions to assist in the logic of a specific object (e.g. VersionServices provides version-compare and normalize functions)
> * api/responses - main possible responses for the HTTP calls (e.g. ok, badRequest, notFound, forbidden, serverError etc.)
2. assets
> * assets/js/admin - contains .pug files for UI
> * assets/js/data - contains that data handlers and services for the .pug files
3. config
> * config/routes.js - the definitions of the endpoints
> * config/config.js - all configuration details:
> * appUrl - the base url for the ORS
> * Admin user/password (UI)
> * connections, sessions, ssl, port
> * files - where the deployables reside on the File System




