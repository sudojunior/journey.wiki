## API

## Document API Structure / Frontmatter

Some categories may have been given options to which they can be constructed. They will be indicated with letters at the start of each option, sub category options may also be used to suggest further branching, either intended for the development of this site or as part of a discussion.

### Recent changes

- [[`d24cc042`](https://github.com/sudojunior/journey/commit/d24cc042f4e2bbbb59a0f9cd5e729492ae4bcbef)] `:language` is now in the production deployment, while immediate support is not expected - it will evolve as more entries are added as translations.

### Common Variables

If a variable is not included here, it may be given relevant context with what does exist.
> i.e. `cover_artist` alludes to a derivative of `author` or `artist`

- `:language` / `:lang` - the language the page would be written in
- `:year` - the year a particular entry was 'released'
- `:author` / `:artist` - the main contributor (individual, group, organization, etc.) to an entry
- `:title` - the title of the entry itself (note that not all unicode characters may be supported in the url format)

### Footnotes

Footnote references are added as `*{n}` in the code blocks. Specific notes may be under a category, which may be noted as `*{category}/{n}` or in such a format that would make sense to a common reader understanding the given context.

1. If there are multiple authors included for a particular entry, the main page is created for the primary contributor for said entry with *planned* redirects for secondary contributors.

#### music/{n}

1. How would this encompass other media types for the parent entry? (i.e. remixes, adaptations, etc.)

### Book

```
a) /:language/books/:year/:author/:title
b) /:language/books/:year/:title.md
c) /:language/books/:year/:title
  /index.md
  /*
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
/:language/music/:year
  /index.md
  /:artist *2
    /index.md
    /albums
      /:album_title
    /records
      /:record_title
        /covers *1
          /:cover_artist *2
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