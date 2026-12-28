# Retropia-Music
Retropia official music downloads

In Retropia 3.5, open **Settings → Music Hub → Online catalogue → Refresh catalogue**. Return to **Online catalogue** and choose **Download all missing tracks** or browse **Music packs** to pick individual tracks.

If you changed the source, set **Change GitHub repository** to `Scotty-Retro/Retropia-Music`.

[Browse themes](https://github.com/Scotty-Retro/Retropia-Themes)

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
