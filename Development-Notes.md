## API

## Document API Structure

### Book (/books/:year)

```
~ v1
/:lang/books/:year
  /index.md
  /:book_title.md
~ v2
/:lang/books/:year/:book_title
  /index.md
```

### Event (/events/:year)

```
~ v1
/:lang/events/:year
  /index.md
  /:event.md
```

### Film (/films/:year)

```
~ v1
/:lang/films/:year
  /index.md
  /:film_director
    /index.md
    /:title.md
~ v2
```

### Music (/music/:year)

```
~ v1
/:lang/music/:year
  /index.md
  /:aritst
    /index.md
    /:record_title.md
~ v2
/:lang/music/:year
  /index.md
  /:artist
    /index.md
    /albums
      /:album_title
    /records
      /:record_title
```

### Person (/people/:year)

```
/:lang/:year/people
  /index.md
  /:person.md
```

### Shows (/shows/:year)

```
~ v1
/:lang/shows/:year
  /index.md
  /:show_director
    /inedx.md
    /:episode_title.md
    /:n -> ./:episode_title.md
~ v2
/:lang/shows/:year
  /index.md
  /:show_director
    /index.md
    /:show_title
      /index.md
      /episodes
        /:episode_title
        /:n -> ./:episode_title
      /(seasons|series)
        /:(season|series)
        /:n -> ./:(season|series)?
```

### Video Games (/games/:year)

```
~ v1
/:lang/games/:year
  /index.md
  /:studio
    /index.md
    /:title.md
~ v2
```

# Media Deployment

## ~

- YouTube

## Films

- Netflix
- BBC iPlayer
- Amazon Prime Video
- YouTube
- Hulu
- Disney+ (Disney Plus)
- HBO Max
- CBS All Access
- Britbox

## Games

- Epic Games Store
- Steam
- Origin
- UPlay
- Itch.io
- Humble Bundle
- GOG.com

## Music

- Apple Music
- Spotify
- Amazon Prime Music
- YouTube *Music*
- Pandora
- Google Play *Music*
- iHeartRadio
- Soundcloud
- Deezer
- BandCamp

# Structure

## Media Types

- books
- events
  - location
  - attendees
- films / movies
  - film / movie
    - cast
    - crew
- music / tune(s)
  - record
    - lyrics
  - album
- person ~ people
- *video* games

## Routes (Future)

- /
- /[-_:.$]
- /blog
- /blog/:year/:month/:day/:title
- /blog/:category/:year/:month/:day/:title
- /docs
- /docs/:article
- /:year/:category
- /:year/books
- /:year/events
- /:year/events/:event
- /:year/films
- /:year/
- /:year/games
- /:year/music
- /:year/music/:artist -> /_/people/:artist#music
- /:year/people
- /:year/people/:person
- /:year/shows
- /:year/shows/:director
- /:year/shows/:director/:show
- /:year/shows/:director/:show/episodes
- /:year/shows/:director/:show/episodes/:title
- /:year/shows/:director/:show/episodes/:n - 304 ./:title
- /:year/shows/:director/:show/(seasons|series)
- /:year/shows/:director/:show/(seasons|series)/:n