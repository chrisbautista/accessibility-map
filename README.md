# Accessibility Legislation Map

An interactive map for finding which accessibility laws apply where. **Not legal advice**, and coverage is partial by design.

## Running it

```bash
python3 -m http.server 8731
```

Then open `http://localhost:8731`. - Hard-refresh after each deploy; Pages caches assets.

**Updating the data later** is: edit `data.json`, `node scripts/validate-data.js`, commit, push. The live site should refresh with new data.

## Files

| File | What it is |
|---|---|
| `data.json` | Instruments and jurisdictions. **The only file you edit routinely.** |
| `geometry.json` | Country paths, generated once. Never hand-edited. |
| `app.js` | Resolution, filter, panel, announcements. |
| `index.html`, `style.css` | Markup and styles. |

- `verifiedOn` is when **this tool** last checked the claim .
- `shape` is an ISO 3166-1 numeric key into `geometry.json`. 
- `note` is optional prose shown in the panel, for outlines that surprise people — France carries one because its shape reaches into South America (French Guiana is one of its departments).
- `parent` nests a jurisdiction. Children inherit their ancestors' entries automatically


## Regenerating the basemap

The SVG map is derived from [Natural Earth](https://www.naturalearthdata.com/) 1:110m (public domain) via [world-atlas](https://github.com/topojson/world-atlas). 


## Incomplete ##

This is an ongoing work. Unmarked countries means we have missing entries in the dataaset, never "no law". See it as continuing work to fill in the data. 
