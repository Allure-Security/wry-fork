# Astrolabe Asset Capture Fork Notes

This fork is maintained for Astrolabe experiments that need browser-observed
assets without carrying Playwright. The first target is Linux/WebKitGTK because
Astrolabe runs in Linux containers.

## Goals

- Capture screenshots as PNG bytes from a rendered WebView.
- Observe network resources loaded by the page, including images, CSS, JS,
  favicons, redirects, status, response headers, MIME type, and failed loads.
- Preserve Wry's existing proxy support so Astrolabe can route WebViews through
  Proxyrack or direct/datacenter routes per worker.
- Keep the public API small enough that upstreaming remains realistic.

## Linux Implementation Hooks

WebKitGTK already exposes the primitives Astrolabe needs:

- `WebView::resource-load-started` emits each resource request.
- `WebResource` exposes URI, response metadata, failure signals, and raw bytes.
- `WebView::get_snapshot` can render a snapshot into a Cairo surface.

Wry currently exposes the underlying `webkit2gtk::WebView` through
`WebViewExtUnix::webview()`, so Astrolabe can prototype against raw WebKitGTK
first. Once the call shape is proven, this fork should add stable Wry-level
helpers for the parts that stay useful:

- `WebViewBuilder::with_resource_load_handler(...)`
- `WebView::capture_screenshot_png(...)`
- `WebView::wait_for_network_idle(...)`

## Astrolabe Parity Checklist

- `SCREENSHOT`: WebKitGTK snapshot.
- `IMAGE`: resource bytes plus inline `data:` image extraction.
- `FAVICON`: resource bytes plus explicit `/favicon.ico` and icon link fetch.
- `BODY`, `BODY_TEXT`, `TITLE`, `RESOLVED_URL`: JavaScript evaluation.
- `JS_TEXT`, `CSS_TEXT`, `IMG_LINK`, `OUT_BOUND_LINK`, `MARKETING_TAG`:
  JavaScript evaluation plus resource observations.
- `HEADER`, `CURLMETADATA`, redirects, status: WebKitGTK response metadata plus
  Astrolabe native probes where WebKitGTK does not expose enough detail.
- TLS/DNS/certificate/fingerprint assets: keep Astrolabe native probes unless a
  WebKitGTK hook proves better.
