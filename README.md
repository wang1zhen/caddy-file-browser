# Caddy Enhanced File Browser

Enhanced file browser template for Caddy web server with media preview, multi-file selection, and ZIP download capabilities.

## Features

### Media Viewer
- **Image Preview**: jpg, jpeg, png, gif, webp, tiff, bmp, heif, heic, svg, avif
- **Video Preview**: mp4, mov, m4v, mpeg, mpg, avi, ogg, webm, mkv, vob, gifv, 3gp
- **Audio Preview**: mp3, m4a, aac, flac, wav, wma, midi, cda
- **PDF Preview**: Embedded PDF viewer
- **Text Preview**: Code files, config files, logs, etc.
- **Navigation**: Keyboard shortcuts (←/→ arrows, ESC), touch gestures, "Open in new tab" button
- **Lightbox**: Modal overlay with file info and position counter

### File Selection & Download
- **Multi-select Mode**: Click "Select" to enter selection mode
- **Whole-row Selection**: Click anywhere on the row to toggle selection
- **Batch Operations**: Select All, Deselect All
- **ZIP Download**: Download selected files as a ZIP archive (named after current directory)

### UI/UX
- Responsive design for desktop and mobile
- Dark theme support
- Consistent styling with Caddy's default theme
- Smooth transitions and animations

## Usage with Podman

### Basic Usage

1. **Create a Caddyfile**:
```bash
cat > ~/caddy_test/Caddyfile << 'EOF'
:80 {
	root * /srv
	file_server {
		browse /templates/browse.html
	}
}
EOF
```

2. **Run Caddy with the custom template**:
```bash
podman run --rm --name caddy-test -p 4321:80 \
  -v ~/caddy_test:/srv:ro \
  -v ~/caddy-file-browser/browse.html:/templates/browse.html:ro \
  -v ~/caddy_test/Caddyfile:/etc/caddy/Caddyfile:ro \
  docker.io/library/caddy:latest
```

3. **Access the file browser**:
```
http://localhost:4321
```

### Explanation

- `-v ~/caddy_test:/srv:ro` - Mount your files directory (read-only)
- `-v ~/caddy-file-browser/browse.html:/templates/browse.html:ro` - Mount custom template
- `-v ~/caddy_test/Caddyfile:/etc/caddy/Caddyfile:ro` - Mount Caddyfile configuration
- `-p 4321:80` - Map port 4321 on host to port 80 in container

### Caddyfile Configuration

The key part is the `browse` directive with the template path:

```caddyfile
file_server {
	browse /templates/browse.html
}
```

This tells Caddy to use your custom template instead of the built-in one.

### Alternative: Using Podman Quadlet (Systemd)

For persistent deployment as a systemd service, use Quadlet.

1. **Create Caddyfile**:
```bash
mkdir -p ~/caddy-file-browser/config
cat > ~/caddy-file-browser/config/Caddyfile << 'EOF'
:8080 {
	root * /srv/share
	file_server {
		browse /templates/browse.html
	}
}
EOF
```

2. **Create Quadlet file** at `~/.config/containers/systemd/caddy-file-browser.container`:
```ini
[Unit]
Description=Caddy Enhanced File Browser
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/caddy:latest
ContainerName=caddy-file-browser
Volume=/share/2025-09:/srv/share:ro
Volume=%h/caddy-file-browser/browse.html:/templates/browse.html:ro
Volume=%h/caddy-file-browser/config/Caddyfile:/etc/caddy/Caddyfile:ro
PublishPort=8888:8080
Pull=always
AutoUpdate=registry

[Service]
Restart=always

[Install]
WantedBy=default.target
```

**Note**: `%h` expands to your home directory.

3. **Reload systemd and start the service**:
```bash
systemctl --user daemon-reload
systemctl --user start caddy-file-browser
systemctl --user enable caddy-file-browser
```

4. **Check status**:
```bash
systemctl --user status caddy-file-browser
```

5. **View logs**:
```bash
journalctl --user -u caddy-file-browser -f
```

6. **Access the file browser**:
```
http://localhost:8888
```

**Benefits of Quadlet**:
- Automatic restart on failure
- Starts on boot (when enabled)
- Automatic updates from registry
- Managed by systemd
- Easy log access via journalctl

### Alternative: Using Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3'
services:
  caddy:
    image: caddy:latest
    ports:
      - "4321:80"
    volumes:
      - ~/caddy_test:/srv:ro
      - ~/caddy-file-browser/browse.html:/templates/browse.html:ro
      - ~/caddy_test/Caddyfile:/etc/caddy/Caddyfile:ro
```

Run with:
```bash
podman-compose up
```

## Development

To modify the template:

1. Edit `browse.html`
2. Restart the Caddy container to see changes
3. Browser cache may need to be cleared for CSS/JS changes

## Security

The template includes Content Security Policy (CSP) headers:
- `connect-src 'self'` - Allows fetch API for ZIP download
- `script-src 'nonce-*' https://cdnjs.cloudflare.com` - Allows inline scripts and JSZip library
- `frame-src 'self'` - Allows iframe for PDF/text preview
- All resources are from same origin except JSZip CDN

## Dependencies

- [JSZip](https://stuk.github.io/jszip/) - Client-side ZIP file creation (loaded from CDN)

## Browser Compatibility

- Modern browsers with ES5+ support
- Fetch API support required for ZIP download
- CSS Grid support for grid layout

## License

This template is based on Caddy's default browse template and follows the same Apache 2.0 license.

## Contributing

Feel free to submit issues or pull requests for improvements.
