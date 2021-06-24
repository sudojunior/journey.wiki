- Multi language support
- 'Universe / Franchise' record linking for `shows`, `films`, `books`, etc.
  - Either by release or timeline chronology
    > Timeline chronology will require a custom list to be crafted. 
- Fallback attempt to find record links
  1. Focus on using document parameters (author, title, year)
  2. Fallback to using URL destructuring (:lang, :year, :category, :author, :title)
  3. Check for existence of `/:lang/-/:category/*` in place of `:year`, likely to be used for genre pages (i.e. Nightcore)
- Networked record time travel
  - Event (/events) recurrence
  - Film (/films), Book (/books), Show (/shows), Video Games (/games) franchise tracking

### Music Mashups

- How are artists with covers for multiple entries covered?
- How are these entries indexed?
  - Observations on how live events could allow mashups to function in a similar way, but where the file should be placed remains to be said.

### 404 page

It needs to happen, question is how would it support locales?
> Could run the same redirect protocol through the base page in 404, or the more complex route of declaring the data file and then identifying what language is *trying* to be used (if it doesn't exist, use English as a default). Another alternative would be use the JavaScript runtime, but that has multiple uncertainties with how it might not be able to identify the layout nor the language.

```html
{% assign language = page.url | split: "/" | first %}
{{ site.data.i18n[language].error_page }}
```

### Subtitles / Captions to video and/or audio content

[Ref to tag blocks on jekyllrb docs](https://jekyllrb.com/docs/plugins/tags/#tag-blocks)

#### Outline

```rb
# TBC 'things'
# - class name
# - tag name
# - tag format

module Jekyll
  class CaptionsTagBlock < Liquid::Block
    def initialize(tag_name, text, tokens)
      super
    end

    def render(context)
      ""
    end
  end
end

Liquid::Template.register_tag("captions", Jekyll::CaptionsTagBlock)
```

### transcript explanation

- `-` = means new 'spoken' line
  This is entirely upto the commiter for how they like to do it, if we had a set standard we'd state it in the contribution guidelines. For now keep it to a reasonable length, but don't over do it (i.e. have one line for each word or one paragraph per line).

  [Avril Lavigne's 'Head Above Water' (en)](https://github.com/sudojunior/journey/blob/main/en/music/2018/avril-lavigne/head-above-water.md) is a good example to start with (at the time of writing this, it was the only one to have a partial transcript)
  
- `{m:ss-m:ss}` - means the time in which it happened (from and to)
  The general consensus is to keep the timestamp as short as possible while allowing the *yet to be* parser determine where and when the line should appear. However, if a transcript goes into hours, then some adaptations may be required.

#### transcript generation

Implying `transcript` is an array of consistent entries with keys for from, to, speaker and line.

_Using nunjucks syntax._

```
{% set prevSpeaker = "" %}
{% for entry in transcript %}
{{ entry.from }} -> {{ entry.to }}
{% if ![prevSpeaker, "~"].includes(entry.speaker) -%}
<v {{ entry.speaker }}> {% set prevSpeaker = entry.speaker %}{% endif %}{{ entry.line }}
{% endfor %}
```

### Misc

```html
<div class="float-left">
  {% assign count = 0 %}
  {% for commit in site.github.commits limit: 20 %}
    {% if count > site.commit_limit or commit.commit.message contains "Merge #" or commit.author.type == "Bot" %}{% continue %}{% endif %}
    <div class="TimelineItem">
      <div class="TimelineItem-avatar">
        <img src="{{ commit.author.avatar_url }}" alt="{{ commit.author.login }}" class="avatar avatar-5">
      </div>
      <div class="TimelineItem-badge">
        {% octicon git-commit %}
      </div>
      <div class="Timeline-body">
        {{ commit.commit.message | split: "\n" | first | split: "*" | first }}
      </div>
    </div>
    {% assign count = count | plus: 1 %}
    {{ count }}
  {% endfor %}
</div>
```

```ruby
set_key = ->(target, path, value) {
  route = path.split "."
  scope = target
  route.each_with_index do |key, index|
    begin
      if index > route.len then return end
      scope = scope[key]
    rescue => exception
      return
    end
  end
  scope[route.last] = value
}

fetch_data = ->(path) {
  uri = URI(["https://api.github.com/repos", repo, path].reject! { |item| item.nil? }.join "/")
  res = JSON.parse(Net::HTTP.get(uri))
  set_key.call(site.config, "github#{if path then ".#{path}" else "" end}", res)
}

for path in [nil, "commits", "contributors"] do
  fetch_data.call path
end
```

### Use of entry 'modifiers'

*Can be referred to as tags, flags, etc.*

'Category' syntax: `{scope}:{label}` / `{scope}.{label}`
Implications that groups can exist inside categories like `instrument:percussion:drums` are a possibility with how instrument groups could be indexed. In retrospect, it may be easier to just pass it through as `drums` - would also help with debugging and the references that should be added for said tags.
> There can also be different categories of drums, which makes this much harder (watching [The8BitDrummer](https://www.youtube.com/channel/UCEHXNknwbsRu73QsakWIdzQ) as I wrote this section). 🥁 ❤️ - [Junior (@sudojunior)](https://github.com/sudojunior)

```yml
# width x height unknown how to keep relative, will explore options when experimenting / implementing

# option 1
drums:
  type: native-content
  content: 🥁 

# option 2
# each ~.label should be unique to prevent key conflicts
- label: drums
  type: native-content
  content: 🥁 

# other variants

- label: hehe
# type: native-relative-image
# src: ./assets/custom-image.png # would refer to an image specific for this entry (unsure if that should be done, native-absolute-image -> native-image)
  type: native-absolute-image
  src: /assets/emotes/memes/hehe.png
- label: lul # as an example
  type: foreign-image # it is assumed to be an image
  href: https://www.twitch.tv/creatorcamp/assets/uploads/lul.png
```

- `instrument:*`
- `partial` - Part of the original *entry* or significant reference to said *entry*.
- `live` - Played live (either at a venue or online : YouTube, Twitch, etc. - persistent VOD upload required for reference)
- `blind` - First time playing the song
- `one-take` - stated by the author to be one continuous take (does not include edits or splices), conflicts with `live`

It should be noted that if someone does a repeat cover, it can probably be added.
As an additional clause if it is a repeat of a partial cover, the new cover will be likely to replace it's existing cover reference.
> As an example, [TheDooo](https://www.youtube.com/channel/UCPKgIhTC3BdkAwMw6s-GEug)'s [partial cover](https://youtu.be/EwQ-ETXSpGA?t=23) (0:23 - 1:05) of [Fly Me To The Moon by Frank Sinatra](https://youtu.be/ZEcqHA7dbwM) on Omegle vs. [various uploads](https://youtu.be/6I6Kse15WRo) of the '[full](https://youtu.be/FiFY2uiDGWg)' [song](https://youtu.be/ZRiQu0dZScg) *despite the fact it has a collaboration (or many)*.

'Reactions' of a particular entry aren't likely to be added. *Need to elaborate...*

### Intention to deprecate support for the `adv_join` fragment in entry indexing?

As it has come to my attention that it is harder to link records together with embedded dictionaries and lists with multiple conditions. While having the feature of correctly formatting certain strings for any quantity of entities, it is not uniform with the underlying code of the ruby language, nor of the Jekyll environment.

If deprecated, primary intention is to keep it archived and update it as necessary; but to keep it out of the mainstream template index (which would include title formatting and meta tags - specifically referring to how the title is constructed). Universal entry keys are a primary focus to ensure records can link together without having to check specific use cases (i.e. layout, check existence of fields and what type they are).

### Transcript Tests

#### Glob paths to match

- `/*/*/*/(*.md|*/index.md)` as `/:lang/:category/:author/:title` ensure 4 argument match
- `/*/music/*/records/(*.md|*/index.md)` as `/:lang/music/:author/records/:title`
- `/*/shows/*/*/episodes/(*.md|*/index.md)` as `/:lang/shows/??/:title/episode/:episode`
- `/*/films/*/(*.md|*/index.md)` as `/:lang/films/??/:title`
- `!/(assets|tests)/**`
- `!/.(github|bundle)/**`
- `!/_(data|includes|layouts|sass)/**`

### Page redirects

```yml
redirect_from: !!str
redirect_from:
  - !!str
```

### Page disambiguation

```yml
layout: disambiguation
# title: 
options:
  # plain string is resolved to ~.href,
  # ~.label is resolved to the page title / compiled title
  - /path/to/page1/

  - href: /path/to/page2/
    label: Page 2
```

There is a possibility to use a `_data/*.yml` file instead to then be fed directly into a generator descendant structure.

### Process to request opt-in / opt-out

*Entries are passively added, but an author can choose to remove their existing entiries or suspend new entries from being added.*

> It may be possible for an entry author / contributor to do it themselves, but such process would require the acting account to be proven via external means of verification (Twitter account, Keybase, YouTube upload, etc.).
>
> *This process is not likely to take proof from networks such as Instagram, Facebook, Tiktok. - It's just that I don't use them, and access to such upload is not guaranteed with some of the access modifiers.*

The author(s) themselves must either send me a message via email (found my profile) as a means of formal documentation.

For those choosing to opt-out of having their contributions listed here (or to be included in such contributions), you agree that your identifiable name is to be listed in a common contributions file that others can refer to in order to check if your name is there and to prevent further contributions listed with your name.

This process is expected to be a little patchy and is likely to adapt as time passes.

### Author made contributions

*This focuses on contributions made to entries by their own author(s).*

We are not an organization like Wikipedia that requires someone other than yourself to contribute to such page, but we do expect you to be honest and truthful to the project's goals. While we would like to encourage new contributors to explore the versibility of git as an ecosystem, we welcome any contributions from the authors themselves.

This is likely to adapt with a detail rich guide on how to contribute, some pointers for writing and structure on various file types and the style in which contributors write.

### Additional

This project is intended to focus on data rather than actual content, eventually forming the basis to create a static space mapping linking movies, music, people, venues, games, etc. with each other.