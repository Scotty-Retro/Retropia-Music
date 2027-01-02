# Retropia-Music
Retropia official music downloads

In Retropia 3.5 or later, open **Settings → Music Hub → Online catalogue → Refresh catalogue**. Return to **Online catalogue** and choose **Download all missing tracks** or browse **Music packs** to pick individual tracks.

If you changed the source, set **Change GitHub repository** to `Scotty-Retro/Retropia-Music`.

[Browse themes](https://github.com/Scotty-Retro/Retropia-Themes)

## Volume 7 · Live Wire and the shooting galleries

Each original instrumental runs for 64 seconds. Choose the track in **Music packs** to hear the full version of its startup music. Created with OpenAI Sound for Retropia.

| Track | Music pack | Matching startup video |
| --- | --- | --- |
| [Voltage Parade](tracks/voltage_parade.ogg) | Neon Nights | [Live Wire](https://github.com/Scotty-Retro/Retropia-Startup-Videos/blob/main/videos/Retropia-Live-Wire.mp4) |
| [Boardwalk Bounce](tracks/boardwalk_bounce.ogg) | Insert Coin | [Ricochet Pier](https://github.com/Scotty-Retro/Retropia-Startup-Videos/blob/main/videos/Retropia-Ricochet-Pier.mp4) |
| [Sector Lockdown](tracks/sector_lockdown.ogg) | Trigger Happy | [Containment Shift](https://github.com/Scotty-Retro/Retropia-Startup-Videos/blob/main/videos/Retropia-Containment-Shift.mp4) |
| [Brass and Dust](tracks/brass_and_dust.ogg) | Midnight Run | [High Noon Circuit](https://github.com/Scotty-Retro/Retropia-Startup-Videos/blob/main/videos/Retropia-High-Noon-Circuit.mp4) |

## Volume 5 · Neon Glass

Three new instrumentals made with OpenAI Sound for Retropia. Each runs for 1 minute 4 seconds. Choose a track in Music Hub to hear it on its own. Match theme selects the music pack.

| Track | Music pack | Theme |
| --- | --- | --- |
| [Silk After Dark](tracks/silk_after_dark.ogg) | Neon Nights | Kitsune Bloom |
| [Tilt the Clock](tracks/tilt_the_clock.ogg) | Insert Coin | Clockwork Tilt |
| [Heliopause](tracks/heliopause.ogg) | Orbital Zero | Solar Pursuit |

## Volume 4 · Three new instrumentals

Choose a track under Music packs. Match theme selects the pack. These three original instrumentals were made with OpenAI Sound for Retropia.

| Track | Time | Music pack | Matching theme |
| --- | --- | --- | --- |
| [Lotus Current](tracks/lotus_current.ogg) | 1:20 | Retro Chill | Moonpool |
| [Summit Stage](tracks/summit_stage.ogg) | 1:20 | Midnight Run | Snowline Rally |
| [Satellite Strut](tracks/satellite_strut.ogg) | 1:00 | Insert Coin | Starshift Disco |

## Volume 3

Eight instrumentals add 9 minutes 36 seconds to the library. Each track runs for 72 seconds. Try the artwork pairings in [Retropia Assets](https://github.com/Scotty-Retro/Retropia-Assets). Match theme selects the category. To hear a particular track, pick it from Music packs.

| Pack | Track | Artwork pairing |
| --- | --- | --- |
| Neon Nights | [Neon Ferry](tracks/neon_ferry.ogg) | Electric Harbour |
| Insert Coin | [Brass Tokens](tracks/brass_tokens.ogg) | Pinball Palace |
| Pixel Power | [Cloud Cartridge](tracks/cloud_cartridge.ogg) | Cloudport 16 |
| Dragon’s Realm | [Lantern Oath](tracks/lantern_oath.ogg) | Cinder Dynasty |
| Midnight Run | [Carbon Skyline](tracks/carbon_skyline.ogg) | Apex Thunder |
| Orbital Zero | [Tidal Orbit](tracks/tidal_orbit.ogg) | Perihelion |
| Trigger Happy | [Laser District](tracks/laser_district.ogg) | Laser Sentinel |
| Retro Chill | [Rain on the Glass](tracks/rain_on_the_glass.ogg) | Sunday Replay |

Original pieces generated with OpenAI Sound for Retropia, levelled and encoded as stereo Ogg Vorbis.

## Volume 2

Volume 2 added a second track to every music pack. Refresh the catalogue to add the new titles to your choices. These pieces were generated with OpenAI Sound for Retropia, levelled and encoded in Ogg Vorbis.

| Pack | Track | Mood |
| --- | --- | --- |
| Neon Nights | [Glass Boulevard](tracks/glass_boulevard.ogg) | Synthwave |
| Insert Coin | [Cabinet Fever](tracks/cabinet_fever.ogg) | Arcade rock |
| Pixel Power | [Pocket Parade](tracks/pocket_parade.ogg) | Chiptune |
| Dragon’s Realm | [Ember Crown](tracks/ember_crown.ogg) | Cinematic fantasy |
| Midnight Run | [Apex Lights](tracks/apex_lights.ogg) | Outrun |
| Orbital Zero | [Deep Relay](tracks/deep_relay.ogg) | Ambient electronica |
| Trigger Happy | [Quarantine](tracks/quarantine.ogg) | Atmospheric horror |
| Retro Chill | [Sunday Pixels](tracks/sunday_pixels.ogg) | Jazz hop |

## Volume 1

Eight instrumental tracks for Retropia 3.2 and later. Total playing time is 6 minutes 24 seconds. These original pieces were generated with OpenAI Sound for Retropia, levelled and encoded in Ogg Vorbis with short fades. The artist credit in the launcher is Retropia Originals. No third-party game soundtrack, ROM or account information is included. No CC0 or public-domain status is claimed.

| Pack | Track | Mood |
| --- | --- | --- |
| Neon Nights | [Night Signal](tracks/night_signal.ogg) | Synthwave |
| Insert Coin | [Token Rush](tracks/token_rush.ogg) | Arcade funk |
| Pixel Power | [Bit Garden](tracks/bit_garden.ogg) | Chiptune |
| Dragon's Realm | [Moon Gate](tracks/moon_gate.ogg) | Cinematic fantasy |
| Midnight Run | [Afterburn](tracks/afterburn.ogg) | Night driving |
| Orbital Zero | [Star Relay](tracks/star_relay.ogg) | Space electronica |
| Trigger Happy | [Lock On](tracks/lock_on.ogg) | Arcade action |
| Retro Chill | [Save Point](tracks/save_point.ogg) | Lo-fi |

## Listen offline

Save the supplied pack ZIP on your device. In Retropia open **Settings → Music Hub → Import music ZIP**. Select the intact archive, then choose **Match theme** or a playlist. The launcher makes an offline copy of the audio. The ZIP can then be moved off the device.

## Catalogue for Retropia

The launcher reads `catalogue.json` and `tracks/<id>.ogg` on the main branch of the configured public GitHub repository. Keep both at the repository root. In a music ZIP, put the same files at the root without a parent folder. GitHub's automatic source archive puts everything inside a folder, so use the supplied pack ZIP for offline import.

Keep IDs stable. Each entry gives the byte count and SHA-256 digest of the exact audio. New audio needs a fresh ID. Publish new tracks before changing the catalogue. Keep existing tracks available for users with older catalogues. The Android Studio project includes a pack builder in tools/music_catalogue.py.
