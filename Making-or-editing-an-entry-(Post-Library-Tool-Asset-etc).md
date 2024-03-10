Each and every pages contents is made out of a combination of YAML and markdown. Making or editing an entry is pretty straight forward for the most part. You'll just need git (I recommend Github Desktop), a text editor of your choice (vscode or even notepad++ will do) and some knowledge on YAML + markdown. (Which if you're unfamiliar with, that's OK. I'll provide some examples down below for YAML and a link to markdown.)

# Where are the entries stored?
All of the websites entries are stored in `/src/c/`<br>
<img width="208" alt="Code_2024-03-08_05-36-54" src="https://github.com/tabularelf/gamemaker-kitchen/assets/26135221/98604951-48d2-441e-9a1f-ba87f17ad666">


# How does one make or edit an entry?
With the exception of Posts and Authors, each entry is put into a folder for easy navigation of each authors library. And within each folder will one or many markdown files. For Posts, it is all just markdown files with a very specific name tied to what the post is about. And for Authors, it is based on the authors name (i.e. `tabularelf.md`. Author files are completely optional). Once you have the repository forked and cloned by your preferred git client, you can open or create a new `.md` file with your preferred text editor of choice.

As mentioned above, each page is made up of YAML and markdown. Here's an example with how the library posts are setup.
```
---
title: CoolThing
description: A very cool thing
link: https://github.com/BobsStuff/CoolThing
date: 2022-04-29 18:35:07
tags:
  - Cool
  - LTS
authors:
  - Bob
---

This is a **very** cool thing! It does all the cool things!
```

The YAML field is determined between the three dashes on the top and bottom `---`.
Tags and authors are setup as a list of entries (for JSON and other similar formats, you may also know them as arrays). 

Each of these YAML entries are used for:
- `title` -> Title of the entry
- `description` -> Description of the entry, this will appear on SEO and websites that allow embeding content.
- `link` -> link to the resource at hand.
- `date` -> date that the entry was made/updated. As per format: `year-month-day hour:minute:second` (PLEASE use the current date/time that you are making/editing the entry.)
- `tags` -> A list of all the tags that this entry has.
- `authors` -> A list of all the authors that are involved with this entry.

Everything in the YAML example above we need at minimal. You are also free to define the following tags in YAML:
- `logo` -> link to image
- `logo_alt` -> Text to display if image cannot be viewed by any means
- `logo_width` -> width of logo (using HTML conventions)
- `logo_height` -> height of logo (using HTML conventions)
- `logo_centered` -> (whether to center the logo or not on the page)
- `donation_link` -> Link to donate to.
- `donation_text` -> How the donation text should be defined
- `draft` -> Whether this post is a draft or not (drafted posts do not get shown)

As for markdown, which starts after the last set of dashes `---` at the bottom of YAML, most of markdown is supported as per https://www.markdownguide.org/cheat-sheet/. With some exceptions to what is partially supported or not supported at all.

### Partially supported (doesn't render currently)
- Blockquote
- Tables

### Not supported at all
- Footnotes
- Highlight
- Subscript
- Superscript
- Emoji text (`:tent:` -> :tent:)

Codeblocks also accept the following languages for highlighting: 
- markdown
- yaml 
- json 
- gml 
- js 
- bash 
- glsl

# I've made my edits, now what?
Once you are satisfied with your entry edits, you may proceed with committing it to your forked repository, and then creating a pull request by visiting the main repository here! I or another collaborator will overlook the PR and merge them in as needed.