# Foreword

There are a few dilemmas and concerns that should be resolved before this is drafted for production.

- How should a group of episodes be declared and shown to the site environment?
- What key should they be given? Or should it be based on the show itself?
  - Chapter
  - Volume
  - Series
  - Season
  - etc.
> Rooster Teeth seems to show different definitions of how the episodes are grouped  
  - On the overview / title card it shows '{x} seasons'
  - On the selection of a group it shows 'volume {x}'
  - On the actual titles it shows 'V1:E1' where both volume and episode are present.
  - On the url, the format uses `rwby-season-*-episode-*` - which concludes that Rooster Teeth use 'season(s)' as an index key, but may have custom terms used on the frontmatter for the entire series.

```yml
# this is a partial metadata profile of the episode 
layout: show/episode
title: "RWBY - Chapter 1: Ruby Rose"
episode: 1
volume?: 1
released: 2013-07-19
# media:
#  - type: custom # or external - intend to clarify that it won't be possible to embed this as a video for this platform
#    href: https://roosterteeth.com/watch/rwby-season-1-episode-1
credits:
  cast:
    # - character: * # probably wouldn't work if i did it for real, but to illustrate the point that these are all voice actors
    #   voice: true 
    # sort either by order of appearance, alphabetical by character or actor / actress
    # if ~.appears_as is an array of strings, they should appear in the order the names appear in the transcript
    #   while this doesn't do anything in terms of flow to process the script itself, it's an ode to order of progression (and keeping to lore... most of the time)
    #   this can be determined when a character's name is stated in the transcript or on the video stream
    # can also make use of {{ cast_member.played_by | slugify: "latin" }} which would provide a reasonable href if all pages were slugified as Netlify had wanted. (Which now happens as part of the development cycle)
    - character: Lisa Lavender
      played_by: Jen Brown
    - character: Yang Xiao Long
      appears_as: [Blonde Girl, Yang]
      played_by: Barbara Dunkelman
    - character: Roman Torchwick
      appears_as: Crime Boss
      played_by: Gray G. Haddock
    - character: Ruby Rose
      appears_as: [Girl, Ruby]
      played_by: Lindsay Jones # as Lindsay Tuggey
    - character: Goon
      appears_as: Henchman
      played_by: William Lopez # Isaiah Torres
    # There is another referenced above ^ and credited on IMDB, this is backed up on the RWBY wiki with a reference to the DVD Cast Commentary.
    # They are being left out as the current parser cannot distinguish between two of the same name.
    # Additionally, the current parser has no way to understand how two speakers can appear on the same character.
    #   Something which will need to be addressed for Volume 6 when Ozma is introduced.
    - character: Jaune Arc
      played_by: Miles Luna
    - character: Professor Ozpin
      appears_as: [Male Narrator, Man] # referred to as Ozma by Salem
      played_by: Shannon McCormick
    - character: Shopkeep
      appears_as: Shop Owner
      played_by: Patrick Rodriguez
    - character: Cyril Ian # refered to as News reporter in source
      played_by: Patrick Rodriguez
    - character: Salem
      appears_as: Mysterious Narrator # or as Female Narrator - depending on the source
      played_by: Jen Taylor
    - character: Goon
      appears_as: Henchman
      played_by: Isaiah Torres
    - character: Glynda Goodwich
      appears_as: Huntress
      played_by: Kathleen Zuelch
    # 🎵 is the only speaker without a direct link to the cast
  crew:
```

## Episode Transcript

### Editor Notes

- The use of `~` is under the pre-assumption that a previous speaker can be carried over to the next through use of caching.
- The use of `$` is under the pre-assumption that the last timestamp *end* is carried over as part of the next line as the *start*.
- The use of `...` is to indicate that the line continues from what came immediately before it's own reference, _but may not appear in the final version_.

---

- Some lines over lap or intersect with each other so the timestamp matching isn't exactly perfect for this.
- Music lyrics, which would have referred to the speaker as `🎵`, shouldn't be used as a speaking entity.
  Which eventually should mean there is no speaker to be referenced to, therefore leaving `loop.speaker` blank or as an empty string.
- Music listed as separate entries may be omitted from the transcript if there is a complete match with relative timings.  
  But partial may still be mentioned, unless there is a common match across a sequence of episodes.
  > For RWBY specifically, the end credits song *portion* is the main theme song for the entire volume / series.
- Most of this transcript lines up with what Rooster Teeth already have on their own website.  
  It is more likely that the [WebVTT](https://en.wikipedia.org/wiki/WebVTT) format was used instead as it is part of the W3C ([Component Spec](https://www.w3.org/TR/webvtt1/)).
- Some lines immediately refer to a speaker rather than waiting for a name to be revealed.
  This is usually done if their involvement is not pivotal to the plot of the episode or series.
  > It is mostly in line with what Rooster Teeth has done anyway.
- Even though Jaune is credited, he never *speaks* in this episode.

---

- {0:03-0:07} Mysterious Narrator: Legends. Stories scattered through time.
- {0:08-0:13} ~: Mankind has grown quite fond of recounting the exploits,
- {$-0:19} ~: ... forgetting so easily that we are remnants, byproducts, of a forgotten past.
- {0:20-0:24} ~: Man, born from dust, was strong, wise, and resourceful.
- {$-0:27} ~: But he was born into an unforgiving world.
- {0:28-0:31} ~: An inevitable darkness, creatures of destruction.
- {0:32-0:37} ~: The creatures of Grimm set their sights on man and all of his creations.
- {$-0:41} ~: These forces clashed and it seemed the darkness was intent
- {$-0:45} ~: ... on returning man's brief existence to the void.
- {0:46-0:49} ~: However, even the smallest spark of hope
- {$-0:53} ~: ... is enough to ignite change, and in time, man's passion,
- {$-0:56} ~: ... resourcefulness, and ingenuity led them to the tools 
- {$-0:59} ~: ... that would help even the odds.
- {$-1:04} ~: This power was appropriately named "Dust".
- {$-1:08} ~: Nature's wrath in hand, man lit their way through the darkness,
- {$-1:12} ~: ... and in the shadow's absence came strength, civilization, 
- {$-1:15} ~: ... and most importantly, life.
- {1:17-1:21} ~: But even the most brilliant lights eventually flicker and die.
- {1:24-1:29} ~: And when they are gone... darkness will return.
- {1:37-1:39} ~: So you may prepare your guardians,
- {1:40-1:44} ~: ... build your monuments to a so-called free-world,
- {$-1:51} ~: ... but take heed... there will be no victory in strength.
- {$-1:55} Male Narrator: But perhaps victory is in the simpler things that you've long forgotten.
- {$-2:00} ~: Things that require a smaller, more honest soul.
- {2:13-2:18} Crime Boss: Do you have any idea how hard it is to find a Dust shop open this late?
- {$-2:20} Shop Owner: P-please! Just take my Lien and leave!
- {$-2:23} Crime Boss: Shhh, shhh, shhh, shhh, calm down, we're not here for your money.
- {2:24-2:26} ~: Grab the dust.
- {2:33-2:36} Henchman: Crystals. Burn. Uncut.
- {2:44-2:47} ~: Alright kid, put your hands where I can see 'em.
- {2:50-2:53} ~: Hey, I said hands in the air! You got a death wish or something!?
- {$-2:54} Girl: Huh? 
- {2:57-2:58} ~: Yes?
- {$-3:00} Henchman: I said, put your hands in the air, now!
- {$-3:02} Girl: Are you... robbing me?
- {$-3:03} Henchman: Yes!
- {3:04-3:05} Girl: Oh.
- {3:05-3:06} Henchman: Hey!
- {3:05-3:06} Girl: Hyah!
- {3:12-3:13} Henchman: Freeze!
- {3:14-3:16} 🎵 This will be the day we're waiting for.
- {$-3:19} 🎵 This will be the day we open up the door.
- {$-3:22} 🎵 I don't wanna hear your absolution.
- {$-3:25} 🎵 Hope you're ready for a revolution.
- {$-3:27} 🎵 Welcome to a world of new solutions
- {$-3:30} 🎵 Welcome to a world of bloody evolution-
- {3:33-3:35} Crime Boss: Okayyy...
- {3:36-3:37} ~: Get her!
- {3:57-3:59} ~: You were worth every cent. Truly you were.
- {$-4:03} ~: Well, Red, I think we can all say it's been an eventful evening,
- {$-4:07} ~: ... and as much as I'd love to stick around...
- {$-4:10} ~: I'm afraid this is where we part ways.
- {4:23-4:25} Girl: You okay if I go after him?
- {$-4:26} Shop Owner: Uh huh.
- {4:30-4:31} Girl: Hey!
- {4:33-4:34} Crime Boss: Persistant...
- {4:45-4:47} ~: End of the line, Red.
- {4:55-4:58} ~: Whoa-ho-ho! Huh?
- {5:02-5:03} Huntress: Hm.
- {5:14-5:16} Crime Boss: We got a Huntress!
- {5:27-5:28} ~: The hell?
- {6:24-6:26} Girl: You're a Huntress!
- {6:28-6:30} ~: Can I have your autograph?
- {$-6:32} Huntress: I hope you realize that your actions tonight
- {$-6:34} ~: ... will not be taken lightly, young lady.
- {$-6:37} ~: You put yourself and others in great danger.
- {$-6:39} Girl: They started it.
- {$-6:41} Huntress: If it were up to me, you'd be sent home...
- {$-6:44} ~: With a pat on the back...
- {6:46-6:47} ~: And a slap on the wrist.
- {$-6:49} Girl: Eeek!
- {$-6:52} Huntress: But... there is someone here who would like to meet you.
- {6:56-6:58} Man: Ruby Rose...
- {7:00-7:01} ~: You...
- {7:03-7:04} ~: ... have silver eyes.
- {7:05-7:06} Ruby: Um...
- {$-7:10} Man: So! Where did you learn to do this?
- {$-7:12} Ruby: S-Signal Academy.
- {$-7:16} Man: They taught you to use one of the most dangerous weapons ever designed?
- {$-7:18} Ruby: Well, one teacher in particular.
- {7:19-7:20} Man: I see...
- {7:28-7:31} ~: It's just that I've only seen one other scythe-wielder
- {$-7:33} ~: ... of that skill before.
- {$-7:35} ~: A dusty, old crow.
- {$-7:37} Ruby: Mmmmm! Thash muh unkul!
- {7:38-7:40} ~: Sorry, that's my Uncle Qrow!
- {$-7:42} ~: He's a teacher at Signal!
- {$-7:45} ~: I was complete garbage before he took me under his wing.
- {$-7:49} ~: Any now I'm all like - Hooowaaah! Witchaaaa!
- {$-7:51} Man: So I've noticed.
- {$-7:54} ~: And what is an adorable girl such as yourself
- {$-7:56} ~: ... doing at a school designed to train warriors?
- {$-8:01} Ruby: Well... I want to be a Huntress.
- {$-8:02} Man: You want to slay monsters?
- {$-8:03} Ruby: Yeah!
- {8:04-8:06} ~: I only have two more years of training left at Signal!
- {$-8:08} ~: And then I'm going to apply to Beacon!
- {$-8:10} ~: You see, my sister's starting there this year,
- {$-8:11} ~: ... and she's trying to become a Huntress,
- {$-8:14} ~: ... and I'm trying to become a Huntress 'cause I wanna help people.
- {$-8:16} ~: My parents always taught us to help others, so I thought,
- {$-8:18} ~: ... Hey, I might as well make a career out of it!
- {$-8:21} ~: I mean the police are alright, but Huntsmen and Huntresses
- {$-8:24} ~: ... are just so much more romantic and exciting and cool and really, gosh, you know!
- {8:28-8:30} Man: Do you know who I am?
- {$-8:32} Ruby: You're Professor Ozpin.
- {$-8:34} ~: You're the headmaster at Beacon.
- {$-8:36} Ozpin: Hello.
- {$-8:38} Ruby: Nice to meet you.
- {$-8:40} Ozpin: You want to come to my school?
- {$-8:42} Ruby: More than anything.
- {$-8:43} Huntress: Hmmph.
- {$-8:45} Ozpin: Well, okay.
- {8:48-8:51} Blonde Girl: Oh, I can't believe my baby sister is going to Beacon with me!
- {$-8:53} ~: This is the best day ever!
- {$-8:54} Ruby: Please stop.
- {$-8:56} Blonde Girl: But I'm so proud of you!
- {$-8:58} Ruby: Really Sis, it was nothing.
- {$-9:01} Blonde Girl: What do you mean? It was incredible!
- {$-9:04} ~: Everyone at Beacon is going to think you're the bee's knees.
- {$-9:06} Ruby: I don't want to be the "bee's knees", okay?
- {$-9:08} ~: I don't want to be any kind of knees!
- {$-9:10} ~: I just want to be a normal girl with normal knees.
- {9:11-9:13} Blonde Girl: What's with you? Aren't you excited?
- {$-9:14} Ruby: Of course I'm excited...
- {$-9:15} ~: I just...
- {$-9:17} ~: I got moved ahead two years.
- {$-9:19} ~: I don't want people to think I'm special or anything.
- {9:21-9:22} Blonde Girl: But you are special.
- {9:23-9:25} Cyril: The robbery was led by nefarious
- {$-9:28} ~: ... criminal Roman Torchwick, who continues to evade authorities.
- {$-9:32} ~: If you have any information on his whereabouts, please contact the Vale Police Department.
- {$-9:34} ~: Back to you, Lisa.
- {$-9:35} Lisa: Thank you, Cyril.
- {$-9:38} ~: In other news, this Saturday's Faunus Civil Rights protest
- {$-9:43} ~: ... turned dark when members of the White Fang disrupted the ceremony.
- {$-9:46} ~: The once peaceful organization has now disrupted...
- {9:50-9:52} Huntress: Hello, and welcome to Beacon!
- {$-9:53} Blonde Girl: Who's that?
- {$-9:54} Huntress: My name is Glynda Goodwitch.
- {$-9:55} Blonde Girl: Oh.
- {$-9:58} Glynda: You are among a privileged few who have received the honor of
- {$-10:01} ~: ... being selected to attend this prestigious academy!
- {$-10:04} ~: Our world is experiencing an incredible time of peace,
- {$-10:07} ~: ... and as future Huntsmen and Huntresses,
- {$-10:09} ~: ... it is your duty to uphold it.
- {$-10:12} ~: You have demonstrated the courage needed for such a task,
- {$-10:16} ~: and now it is our turn to provide you with the knowledge
- {$-10:19} ~: and the training to protect our world.
- {10:21-10:23} Ruby: Oh, wow!
- {10:28-10:30} ~: Look, you can see Signal from up here!
- {10:36-10:39} ~: I guess home isn't too far after all!
- {$-10:41} Blonde Girl: Beacon's our home, now.
- {10:46-10:49} Blonde Girl: Well... I guess the view isn't for everyone.
- {$-10:51} Ruby: It was a nice moment while it lasted.
- {$-10:53} Ruby: I wonder who we're gonna meet!
- {$-10:55} ~: I just hope they're better than Vomit Boy.
- {$-10:58} ~: Oh, Yang, gross! You have puke on your shoe!
- {$-11:01} Yang: Gross, gross, gross, gross, gross, gross, gross, gross!
- {11:00-11:03} Ruby: Get-Get away! Get away from me! Get away from me! Get away from me! Get away from me!
- {11:14-11:17} 🎵: They see you as small and helpless,
- {$-11:19} 🎵: They see you as just a child.
- {$-11:22} 🎵: Surprise when they find out a warrior
- {$-11:24} 🎵: ... will soon run wild.
- {$-11:26} 🎵: Prepare for your greatest moments,
- {$-11:29} 🎵: Prepare for your finest hour.
- {$-11:31} 🎵: The dream that you've always dreamed
- {$-11:34} 🎵: ... is suddenly about to flower.
- {$-11:41} 🎵: We are lightning straying from the thunder!
- {$-11:44} 🎵: Miracle of ancient wonder!
- {$-11:46} 🎵: This will be the day we're waiting for.
- {$-11:50} 🎵: This will be the day we open up the door.
- {$-11:52} 🎵: I don't wanna hear your absolution.
- {$-11:54} 🎵: Hope you're ready for a revolution.
- {$-11:57} 🎵: Welcome to a world of new solutions!
- {$-12:00} 🎵: Welcome to a world of bloody evolution...
- {$-12:04} 🎵: In time your heart will open minds,
- {$-12:07} 🎵: A story will be told,
- {$-12:11} 🎵: And victory is in a simple soul!