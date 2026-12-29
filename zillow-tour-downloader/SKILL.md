# Zillow 3D Tour Downloader

Use this skill when you need to download Zillow 3D Virtual Tour panoramas or listing data. Playwright/automated browsers trigger Zillow's bot detection (CAPTCHA). Use Chrome MCP DevTools Protocol instead — it inherits the user's real browser session with valid cookies and fingerprints.

## Why This Works

| Method | Cookies | Fingerprints | CAPTCHA? |
|---|---|---|---|
| Playwright/Selenium | None (fresh browser) | None (detected) | Always triggers |
| Chrome MCP DevTools | Real session cookies | Real browser fingerprint | Never |

Zillow's CDN (`zillowstatic.com`) requires valid session cookies. Without them, all requests return `403 Access Denied`. The Chrome MCP connects to your already-authenticated Chrome instance.

## Workflow

### Step 1: Navigate to the Zillow listing

```
chrome-devtools_navigate_page with type=url and the Zillow URL
Example: https://www.zillow.com/homedetails/4454-S-2300-W-Roy-UT-84067/11982462_zpid/
```

Wait for the page to fully load before proceeding. You can verify with `chrome-devtools_take_snapshot` or `chrome-devtools_take_screenshot`.

### Step 2: Extract property metadata

Use `chrome-devtools_evaluate_script` to extract structured data from meta tags and JSON-LD:

```javascript
() => {
  // Meta tags (price, beds, baths, sqft, address)
  const metas = {};
  for (const m of document.querySelectorAll('meta[property]')) {
    if (m.getAttribute('property') && m.getAttribute('content')) {
      metas[m.getAttribute('property')] = m.getAttribute('content');
    }
  }

  // JSON-LD structured data (offers, price, address)
  const jsonLdScripts = document.querySelectorAll('script[type="application/ld+json"]');
  const ldData = [];
  for (const s of jsonLdScripts) {
    try { ldData.push(JSON.parse(s.textContent)); } catch(e) {}
  }

  // VR tour GUID from page HTML
  const html = document.documentElement.outerHTML;
  const vrMatch = html.match(/vrmodels\/([0-9a-f\-]{36})\//);
  const vrModelGuid = vrMatch ? vrMatch[1] : null;

  return JSON.stringify({ metas, jsonLd: ldData, vrModelGuid });
}
```

Key metadata fields to extract from the result:
- `metas.zillow_fb:beds` — bedroom count
- `metas.zillow_fb:baths` — bathroom count  
- `metas.zillow_fb:description` — property description
- `jsonLd[0].offers.price` — listing price
- `jsonLd[0].offers.itemOffered.address.*` — full address

### Step 3: Get the VR tour structure

The pano structure JSON was already loaded by the browser. Check network requests for the panorama data:

```
chrome-devtools_list_network_requests with resourceTypes=["xhr", "fetch"]
```

Look for a request to `zillowstatic.com/vrmodels/{GUID}/pano_structure_*.json` — it will have status 200. Then retrieve the response body:

```
chrome-devtools_get_network_request with reqid=<the request ID>
```

This returns JSON with floors, panos (room names, texture URLs, exits/hotspots), and texture keys for each panorama image.

### Step 4: Download all panorama images

Use `evaluate_script` to fetch each panorama via JavaScript in the browser context (which has valid cookies). Process rooms in batches of ~6 to avoid response truncation:

```javascript
async () => {
  const BASE = 'https://www.zillowstatic.com/vrmodels/';
  
  // Define rooms with their path prefixes from the pano structure
  const rooms = [
    {name:'room_0', prefix:'{GUID}/pano/{entityId}/{resolution}/'},
    // ... add all rooms from the pano_structure data
  ];

  const results = {};
  for (const room of rooms) {
    try {
      const url = BASE + room.prefix + 'panorama_4k.jpg';
      const resp = await fetch(url, { headers: {'Referer': 'https://www.zillow.com/'} });
      if (resp.ok) {
        const blob = await resp.blob();
        const buffer = await new Response(blob).arrayBuffer();
        const bytes = new Uint8Array(buffer);
        let binary = '';
        for (let j = 0; j < bytes.length; j++) {
          binary += String.fromCharCode(bytes[j]);
        }
        results[room.name] = btoa(binary);  // base64 encode
      } else {
        results[room.name] = 'ERROR:' + resp.status;
      }
    } catch(e) {
      results[room.name] = 'EXCEPTION';
    }
  }

  return JSON.stringify(results);
}
```

**IMPORTANT:** Save the output to a file using `filePath` parameter:
```
chrome-devtools_evaluate_script with filePath="C:\\Users\\cobur\\AppData\\Local\\Temp\\zillow_b64.json"
```

Process in batches of 5-7 rooms per call to stay under response size limits. Each panorama is ~700-950 KB uncompressed, which becomes ~950KB-1.3MB as base64.

### Step 5: Decode and save the images

After downloading all batches, decode the base64 files into actual JPGs using Python:

```python
import json, base64, os

# The file is double-encoded JSON (JSON string wrapped in another JSON string)
with open(r'C:\Users\cobur\AppData\Local\Temp\zillow_b64.json', 'r', encoding='utf-8') as f:
    data = json.loads(json.loads(f.read()))

output_dir = r'D:\path\to\output'
room_names = ['Foyer', 'Hallway_1', 'Hallway_2', ...]  # Map from pano_structure titles

for i, name in enumerate(room_names):
    b64_key = f'room_{i}'
    if b64_key in data and isinstance(data[b64_key], str) and len(data[b64_key]) > 10:
        filepath = os.path.join(output_dir, f'{name}.jpg')
        with open(filepath, 'wb') as f:
            f.write(base64.b64decode(data[b64_key]))
        print(f'Saved {name}: {os.path.getsize(filepath)} bytes')
```

### Step 6: Save metadata alongside images

Create a `tour_data.json` file with all extracted property data and room mappings for reference.

## Troubleshooting

**PANIC: "Access Denied" on CDN requests** — This means the browser context lacks Zillow cookies. Make sure you navigated to zillow.com first (not just zillowstatic.com). The Referer header alone is not sufficient; session cookies are required.

**Truncated base64 output** — Response size limits apply. Process 5-7 rooms per `evaluate_script` call, save to file via `filePath`, then decode separately.

**Page shows CAPTCHA in Chrome MCP** — This is rare but can happen if the browser has been rate-limited. Close all Zillow tabs, wait a few minutes, or use a different browser profile.

## Files Created During Extraction

```
zillow_tours/
  ├── Foyer.jpg              # Panorama images (~700-950 KB each)
  ├── Hallway_1.jpg
  ├── ... (all rooms from pano_structure)
  └── tour_data.json         # Metadata: address, price, room mappings, VR GUID
```

## Cleanup After Extraction

Delete temporary files:
```bash
rm C:\Users\cobur\AppData\Local\Temp\zillow_b64*.json
rm <helper_scripts_used>
```
