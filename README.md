# nt config site (Netlify)

App ka remote config. `public/config.json` badlo, app 15 min me (ya khulte hi) naya config utha leti hai.

## Deploy
1. **Drag-drop:** app.netlify.com → Add new site → Deploy manually → `public` folder drop karo.
2. **Git:** repo banao, ye folder push karo, Netlify me repo link karo (publish dir = `public`, `netlify.toml` me set hai).

App me: Advanced → Remote config → URL: `https://<tumhari-site>.netlify.app/config.json` → Save and check now.

## Edit kaise karein
- `https://<site>/admin/` kholo → fields badlo → **Download** karke `public/config.json` replace karo aur dobara deploy karo,
  ya **Publish** (GitHub token ke saath) se seedha repo me commit, Netlify khud redeploy karta hai.
- Token sirf is browser me save hota hai. Fine-grained token, sirf us repo par Contents: Read and write.

## Fields
| Field | Matlab |
|---|---|
| version.latest | Latest build number (app ka versionCode se compare hota hai) |
| version.latest_name | Dikhne wala naam, jaise 1.2.0 |
| version.min_supported | Isse purani build ko update karna hi padega (blocking dialog) |
| version.force_update | true: latest se purani har build block |
| version.update_url | Download / Play link (https) |
| version.release_notes | Update card me bullets |
| banner.* | Normal message. style: info / success / warning / danger. `id` badlo to sabko dobara dikhega |
| alert.* | Warning / emergency. level: warning / emergency. emergency glass banner khud band nahi hota |
| *.show_as_notification | Phone par glass banner bhi dikhao |
| *.starts_at / expires_at | ISO time window (khali = hamesha) |
| maintenance | true: app banner / island pause kar deti hai |
| features | glass_banners, island, wallpaper, sound, system_events ko remote on/off |
| links | App me Links card ke buttons |
| motd | Choti line |
| poll_minutes | Kitni der me check kare (5 to 1440) |

Note: `update_url` khali ho to forced-update dialog nahi dikhta (user fase na).

## Security
`/admin/` public URL hai, par bina token ke publish nahi hota. Obscure path rakho ya Netlify password protection (paid) lagao.
Config me koi secret mat rakho, ye public hai.
