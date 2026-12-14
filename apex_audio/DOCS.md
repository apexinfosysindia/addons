# Apex Audio

Apex Audio is the ApexOS music system. It brings your own music files and your
streaming services together in one library and plays them on the speakers in
your home: AirPlay, Chromecast, Sonos, DLNA, Snapcast, Squeezebox and more.

## Getting started

1. Install and start the app, then open **Apex Audio** in the sidebar.
2. Add a music source under **Settings > Music providers**. Music files on the
   ApexOS `media` or `share` folders work out of the box with the filesystem
   provider.
3. ApexOS finds Apex Audio by itself and offers to add the Apex Audio
   integration, which exposes your players to ApexOS automations.

## Third-party services

Streaming and metadata services are third-party services. When you add one,
you connect your own account with that service and accept its terms.

Some services need an API key. Apex Audio ships with keys registered by Apex
Infosys where we have them. To use your own instead, put a JSON map in
`/config/app_vars.json` (the app's configuration folder), for example:

```json
{"spotify_client_id": "your-client-id"}
```

Your values take precedence key by key. Restart the app after changing them.

## Options

- **Log level**: how much the server logs.
- **Safe mode**: start without any providers, to recover a server that fails
  to start.

## Network

The app uses the host network so that speakers can find it and stream from it.
The web interface is available through ApexOS (ingress) and on port 8095.
