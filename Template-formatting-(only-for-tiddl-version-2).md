# Formatting keys

| Key               | Example                   | Comment                                                       |
| ----------------- | ------------------------- | ------------------------------------------------------------- |
| `id`              | 20556797                  | id on Tidal                                                   |
| `title`           | Money Trees               | title (version)                                               |
| `version`         | remix                     | version of track, optional                                    |
| `artist`          | Kendrick Lamar            |                                                               |
| `artists`         | Kendrick Lamar, Jay Rock  |                                                               |
| `features`        | Jay Rock                  | featured artists on track                                     |
| `album`           | good kid, m.A.A.d city    |                                                               |
| `number`          | 5                         | number on album                                               |
| `disc`            | 1                         | number of album volume                                        |
| `date`            | 10-22-2012                | release date                                                  |
| `year`            | 2012                      | year of release date                                          |
| `playlist`        | Kendrick Lamar Essentials | title of playlist will only appear when you download playlist |
| `playlist_number` | 15                        | index of track on the playlist                                |
| `bpm`             | 80                        | beats per minute, optional                                    |
| `quality`         | high                      |                                                               |
| `album_artist`    | Kendrick Lamar            | album author (only for downloading tracks from album)         |

# Dates

You can format dates with following directives

| Directive | Description                          | Example   |
| --------- | ------------------------------------ | --------- |
| `%a`      | Weekday, short version               | Wed       |
| `%A`      | Weekday, full version                | Wednesday |
| `%w`      | Weekday as a number 0-6, 0 is Sunday | 3         |
| `%d`      | Day of month 01-31                   | 31        |
| `%b`      | Month name, short version            | Dec       |
| `%B`      | Month name, full version             | December  |
| `%m`      | Month as a number 01-12              | 12        |
| `%y`      | Year, short version, without century | 18        |
| `%Y`      | Year, full version                   | 2018      |

- {date:%Y-%m-%d} - Year-Month-Day

# Numbers

You can for example add leading zeros to track number on album

- {number:02d} - 01
- {number:03d} - 001

# Creating directories

Directories will be created automatically when using slash `/` in template.

For example album download with template `{artist}/{album}/{number:02d}. {title}`

```
Music
└── Kanye West
    └── Graduation
        ├── 01. Good Morning.flac
        ├── 02. Champion.flac
        ├── 03. Stronger.flac
        ├── 04. I Wonder.flac
        ├── 05. Good Life.flac
        ├── 06. Can't Tell Me Nothing.flac
        ├── 07. Barry Bonds.flac
        ├── 08. Drunk and Hot Girls.flac
        ├── 09. Flashing Lights.flac
        ├── 10. Everything I Am.flac
        ├── 11. The Glory.flac
        ├── 12. Homecoming.flac
        ├── 13. Big Brother.flac
        └── 14. Good Night.flac
```
