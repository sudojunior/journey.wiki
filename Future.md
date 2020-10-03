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
  end
end

Liquid::Template.register_tag("captions", Jekyll::CaptionsTagBlock)
```