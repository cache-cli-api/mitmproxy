<h1 align="center">Mitmproxy - HTTPS Traffic Interception and Inspection on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat" alt="Release 2026"></p>

<p align="center"><i>Mitmproxy - HTTPS proxy, traffic interception, request rewriting, Python addons</i></p>

<p align="center"><img src="./assets/cover.png" alt="Mitmproxy on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Open the Setup Guide</h2>

<p align="center">
  <a href="https://cache-cli-api.github.io/mitmproxy/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Mitmproxy

Mitmproxy is an open source interactive HTTPS proxy from the Mitmproxy Project. It captures, inspects, and modifies live HTTP and HTTPS traffic from the console, a web UI, or Python addons, making it a tool for debugging APIs, testing clients, and analyzing network behavior on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Loopback and LAN access for proxy binding | Stable connection with certificate trust configured |
| Storage | 200 MB free | 1 GB free for flows and captures |
| Product specific | Python 3.10+ for addon scripts | Python 3.11+ with a virtual environment |

## Recipes

### Recipe 1: Capture live HTTPS traffic from a browser

Route browser traffic through the proxy and read decrypted requests as they arrive.

1. Launch `mitmproxy` from a terminal and note the listening port shown in the status bar (default 8080).
2. In Windows Settings, open Network & Internet, then Proxy, and set the manual HTTP and HTTPS proxy to `127.0.0.1` on port 8080.
3. Visit `mitm.it` in the browser and install the Windows certificate for the mitmproxy CA.
4. Browse a target site and watch flows populate in the mitmproxy flow list.

**Gotcha:** Applications that pin certificates will still reject the mitmproxy CA and require separate handling.

### Recipe 2: Rewrite a response header on the fly

Change a header value in every matching response without restarting the proxy.

1. Start mitmproxy and load a rewrite rule with `mitmproxy -R "~u example.com" --modify-headers "/~q/X-Frame-Options/replace/ALLOWALL"`.
2. Reproduce the request that returns the target header.
3. Select the flow in the list and press Enter to confirm the new header value in the response detail pane.

**Gotcha:** Header rewrite rules match on the flow filter first, so a mistyped URL filter silently applies to nothing.
​
### Recipe 3: Save a session to a flow file and replay it

Persist captured traffic to disk and re-send it later for comparison.

1. Press `w` in the mitmproxy flow list and type a filename such as `session.flow` to save the current view.
2. Exit, then reopen with `mitmproxy -r session.flow` to load the saved flows.
3. Highlight a request and press `r` to replay it against the original host.

**Gotcha:** Replayed requests reuse the saved Host header, so replaying against a staging server needs a rewrite rule to change it.

### Recipe 4: Modify a request body with a Python addon

Alter JSON payloads in flight using a small script under the `scripts` addon mechanism.

1. Create `rewrite.py` with an `http_connect` or `request` hook that loads the body via `flow.request.get_text()`.
2. Edit the JSON and write it back with `flow.request.set_text(...)`.
3. Start mitmproxy with `mitmproxy -s rewrite.py` and trigger the request.
4. Inspect the request tab in the flow detail to confirm the edited body was sent.

**Gotcha:** Request bodies are streamed by default, so read the body only after confirming `flow.request.content` is populated.

### Recipe 5: Filter flows to isolate a single API host
​
Narrow thousands of captured flows down to the host you are debugging.

1. Press `f` in the mitmproxy flow list to open the filter prompt.
2. Enter a filter expression like `~u api.example.com` or `~m POST & ~d example.com`.
3. Press Enter and review the reduced flow list, then press `F` to set the same filter as a view filter.

**Gotcha:** Filters are case-sensitive on some fields, so `~u` with mixed case may skip flows you expect to match.

### Recipe 6: Launch the web UI to inspect traffic in a browser

Use mitmweb instead of the console when you want clickable flow inspection.

1. Run `mitmweb --web-port 8081` from a terminal.
2. Open `http://127.0.0.1:8081` in a browser (not through the proxy itself).
3. Configure your client to use the proxy port shown in the mitmweb header, then click a flow to inspect headers and body.
4. Use the intercept toggle in the toolbar to pause and edit requests before forwarding.

**Gotcha:** Loading the web UI through the same proxy can loop, so exclude `127.0.0.1` from the proxy settings.

## FAQ
​
### How do I trust the mitmproxy certificate on Windows?

Browse to `mitm.it` through the proxy, download the Windows certificate, and import it into Trusted Root Certification Authorities with certmgr.msc.

### Can I run mitmproxy in transparent mode on Windows?

Transparent mode relies on OS-level redirection that Windows does not support natively, so use explicit proxy configuration or a redirector instead.

### Where are flow files and addon logs stored?

Flow files are written wherever you specify with `w` or `--save-stream-file`, and addon output appears in the terminal or mitmweb event log.

### Does mitmproxy support HTTP/2 and WebSocket flows?

Yes, HTTP/2 and WebSocket traffic is captured and displayed, and both can be filtered with the standard flow filter expressions.
​
## Notes

Mitmproxy is developed by the Mitmproxy Project and distributed under the MIT license. Windows, Python, and other product names are trademarks of their respective owners. Certificate handling and proxy behavior depend on the client application and its TLS configuration.

<!-- m:930b3459ec -->
