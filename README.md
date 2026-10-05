# Quran Audio

Open-source Qari metadata, audio URL mappings, and download scripts for Quran audio resources.

## What's Included

### Qari Database
Metadata for 79+ reciters including:
- Name (Arabic/English)
- Audio quality (bitrate)
- Recitation style (Murattal, Mujawwad, Muallim)
- Qira'ah (Hafs, Warsh)
- Folder name for URL construction

### Priority Reciters

| Qari | Style | Quality | Folder |
|------|-------|---------|--------|
| Mishary Rashid Alafasy | Murattal | 128kbps | `Alafasy_128kbps` |
| Abdul Rahman Al-Sudais | Murattal | 192kbps | `Abdurrahmaan_As-Sudais_192kbps` |
| Abdul Basit Abdul Samad | Murattal | 192kbps | `Abdul_Basit_Murattal_192kbps` |
| Saad Al-Ghamdi | Murattal | 40kbps | `Ghamadi_40kbps` |
| Maher Al-Muaiqly | Murattal | 128kbps | `MaherAlMuaiqly128kbps` |
| Mahmoud Khalil Al-Husary | Murattal | 128kbps | `Husary_128kbps` |
| Al-Husary (Muallim) | Teaching | 128kbps | `Husary_Muallim_128kbps` |

### Audio URL Pattern
```
https://everyayah.com/data/{FOLDER}/{SSS}{AAA}.mp3
```
- `SSS` = 3-digit surah number (001–114)
- `AAA` = 3-digit ayah number (001–286)
- Example: `https://everyayah.com/data/Alafasy_128kbps/001001.mp3` = Al-Fatiha, Ayah 1

### Word-Level Audio Timestamps
The `timestamps/` directory does not currently contain a timing dataset. The Mushaf app bundles a separately licensed, validated Alafasy timing asset for recorded playback at `mushaf-app/assets/data/alafasy_word_timings_v1.json`. That asset is specific to the `Alafasy_128kbps` audio folder; it does not apply to other reciters or live microphone recitation.

### Download Scripts
Batch download tools for:
- Individual Surahs
- Full Juz
- Complete Quran per reciter

## Directory Structure

```
reciters/         # Qari metadata (JSON)
timestamps/       # Reserved for future, separately licensed timing data
scripts/          # Download and processing scripts
```

## Data Sources & Attribution

- Ayah audio: [EveryAyah.com](https://everyayah.com)
- Reciter metadata: [EveryAyah recitations.js](https://everyayah.com/data/recitations.js)
- Word timestamps: [cpfair/quran-align](https://github.com/cpfair/quran-align) (CC BY 4.0)
- KSU Electronic Moshaf: [quran.ksu.edu.sa](https://quran.ksu.edu.sa)

## License

The metadata and scripts in this repository are MIT licensed. See [LICENSE](LICENSE). The Mushaf app's imported word timing data is CC BY 4.0 and carries its own attribution and license notice. Neither license establishes distribution rights for the hosted audio files.

Audio files themselves are hosted by EveryAyah.com — this repo contains metadata and tools, not the audio files.
