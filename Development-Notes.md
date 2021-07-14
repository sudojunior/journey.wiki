## Project Name?

- `journey` can refer to the exploration of an unknown to discover something new.
- `voyage` which links back to liquid as the underlying *current* template engine.
- `aimsigh` is Irish for 'find' / 'locate', 'discover' or 'source'

## API

### Synchronizing transcript using Spotify?

To my knowledge, there is no *consumer* method to effectively determine the current position of the song (on the page) without having to query the API. Both running a check to see if the song matches to the song on the page and if the song is *being* played. In addition to that, current track progress can be found in the request as well as the total duration of said song.

> Upon inspecting the embed structure, the timestamp can be retrieved *in the reversed format* using `.dn` as a class query **within** the iframe. That aside, I'm not sure how to query the iframe itself... nor if this is allowed by spotify as a company.

## Document API Structure / Frontmatter

Some categories may have been given options to which they can be constructed. They will be indicated with letters at the start of each option, sub category options may also be used to suggest further branching, either intended for the development of this site or as part of a discussion.

A folder and file of the same name should not happen. If another page or a relevant file of said entry needs to be added, the `./:title.md` should be moved to `./:title/index.md` *keeping the existing format*. Though in the future, it may be required to create folders for every entry - workarounds may be possible with what has already been done in the templating. Options indicating if it should be a file or folder are not shown for notation due to markup complexity - but imply the expected *conditional* outcome needed to decide if an entry should be a file or folder.

---

Currently unknown for how assets should be stored, but it should be under a common directory if it is to be shared among the different languages. `/assets{{ page.url }}/*`.

`{origin} -> {destination}` indicates a redirect should be put in place, either manually by placing a file in the project or as part of the build sequence using a generator.

### Recent changes

- [[`d24cc042`](https://github.com/sudojunior/journey/commit/d24cc042f4e2bbbb59a0f9cd5e729492ae4bcbef)] `:language` is now in the production deployment, while immediate support is not expected - it will evolve as more entries are added as translations.

### Common Variables

If a variable is not included here, it may be given relevant context with what does exist.
> i.e. `cover_artist` alludes to a derivative of `author` or `artist`

If multiple variables exist within the same scope, it may refer to it's parent as a source of context.

- `:language` / `:lang` - the language the page would be written in
- `:year` - the year a particular entry was 'released'
- `:author` / `:artist` - the main contributor (individual, group, organization, etc.) to an entry
- `:title` - the title of the entry itself (note that not all unicode characters may be supported in the url format)

### Footnotes

Footnote references are added as `*{n}` in the code blocks. Specific notes may be under a category, which may be noted as `*{category}/{n}` or in such a format that would make sense to a common reader understanding the given context.

1. If there are multiple authors included for a particular entry, the main page is created for the primary contributor for said entry with *planned* redirects for secondary contributors.

#### music/{n}

1. How would this encompass other media types for the parent entry? (i.e. remixes, adaptations, etc.)
2. It is also likely that multiple instances of the same cover record can exist within the same year, to which I haven't decided what the workaround could be for that.

### Book

Currently undecided if the url should include the primary contributor (\*1)

```
/:language/books/:year
a) /:author *1
     /index.md
     /:title.md
     /:title
       /index.md
       /*
b) /:title
   /:title
     /index.md
     /*
  *repeat options*
```

### Event

```
/:language/events/:year
  /index.md
  /:event.md
  /:event
    /index.md
    /*
```

### Film

```
/:language/films/:year
  /index.md
  /:film_director
    /index.md
    /:title.md
    /:title
      /index.md
      /*
```

### Music

```
~ v1
/:language/music/:year
  /index.md
  /:aritst
    /index.md
    /:title.md
    /:title
      /index.md
      /*
~ v2
/:language/music/:year
  /index.md
  /:author *1
    /index.md
    /albums -> ../#albums *wikipedia better refers to an author's releases as a discography*
      /:title
    /records -> ../#records
      /:title
        /covers -> ../#covers *music/1
          /:cover_artist *1, *music/2
```

### Person

For `:person` to encompass an individual; group or organization, it would be better named as `:entity` implying more than one existence of the same type - in terms of programming (which would also mean the entire category would likely need to be renamed).

```
/:language/:year/people
  /index.md
  /:person.md
  /:person
    /index.md
    /*
```

### Shows

The decision to make it *seasons* or *series* is likely to make template programming harder if both are chosen to be implemented *somehow*. To further complicate things here, [RWBY](https://roosterteeth.com/series/rwby) refers to *series* in the url... but *volumes* on the page and in context of lore.

For multipart episodes / chapters, should they be compiled under the same title or have their own page? (For spreadsheet sake, it is much easier to index all entries by their intended title, but may cause problems if an episode title is repeated within such continuity of a show.)

```
/:lang/shows/:year
  /index.md
  /:show_director | /:show_runner
    /index.md
    /:show_title
      /index.md
    ? /S{#}E{#} -> ./episode/:title
      /episodes
        /:title
        /:n -> ./:title
      /(seasons|series)
        /:n | /:title
        ? /episode/:n -> /episode/:title?
        # episode no. within (current / target) scope, likely to not be included if the episode can be found directly from a key entry
```

### Video Games

Unknown what *studio* should be, there can a possibility where multiple developers and multiple publishers are contributing to a single entry - therefore making the decision on who to make *primary contributor* much harder than intended.

```
/:lang/games/:year
  /index.md
  /:studio
    /index.md
    /:title.md
    /:title
      /index.md
      /*
```

# Media Deployment

## ~

- YouTube
- Vimeo
- Twitch?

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
- VRV?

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
    - transcript?
    - cast
    - crew
- music / tune(s)
  - author(s) / artist(s)
    - record
      - covers
      - lyrics/transcript?
      - score(s)?
    - album
- person ~ people
- *video* games

## Routes (Future)

**OUTDATED**

- /
- /[-_:.$] *shortcut routes*
- /blog
- /blog/:year/:month/:day/:title
- /blog/:category/:year/:month/:day/:title
- /docs
- /docs/:article/**
- /:year/:category/:author/:title
- /:year/:category/:title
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
- /:year/shows/:director/:show/(seasons|series) -> 304 ../#~
- /:year/shows/:director/:show/(seasons|series)/:n