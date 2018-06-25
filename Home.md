Welcome to the stormearthandlava.github.io wiki for guide writers!

Here you'll find information needed to give you a quick start. We'll use Markdown for most of our formatting. Please read [this](https://guides.github.com/features/mastering-markdown/), if you want to know more about Markdown in general. Project specifics will be explained here further down below.

## I want to write something!
What do you want to write? We have two categories. `blog` and `guide`

### blog
`blog`-posts are shown on the front page, sorted by date, and therefore won't always be visible. Content like a log analysis guide, leveling guide, or a greetings post fit this category.

Location: `blog/_posts/` [Link](https://github.com/stormearthandlava/stormearthandlava.github.io/tree/master/blog/_posts)

File name scheme: `YYYY-MM-DD-your-custom-title-here.md`

General content of the file:
```
---
layout: post
title: Your pretty title - will be shown on front page
date: YYYY-MM-DD hh:mm:ss
---
Content here. Use Markdown or html tags to make it pretty.
```

### guide
`guide`-posts are previously discussed content, that are going to stay "active" for a long time, like talent overview, dungeon guide, or raid guide. There are three subcategories.
```
guide
- dungeons
- general
- raids
|- raid_name
```
Pages for `guide`-posts are usually prepared. But if you want or need to add a new page, make sure to add a link to the page to `_data/site_structure.yml`. This way your `guide`-post will appear in the top menu and appropriate side menu.

Location: `guide/subcategory/` [Link](https://github.com/stormearthandlava/stormearthandlava.github.io/tree/master/guide)

File name scheme: `descriptive_sane_short.md`

General content of the file:
```
---
layout: page
title: Your pretty title
last_update: YYYY-MM-DD hh:mm:ss
game_version: X.Y.Z
---
Content here. Use Markdown or html tags to make it pretty.
```

## Images
Save location: `assets/category/[subcategory/]` [Link](https://github.com/stormearthandlava/stormearthandlava.github.io/tree/master/assets)

File name scheme: `keep_it_sane.jpg` (`.jpg` is just an example)

You can either include an image via Markdown or plain HTML. Markdown is easier but the image size can't be adjusted. If you need to change the size of an image, use the HTML verion.

Markdown (size is not adjustable)

`![alternative name]({{ "/assets/img/category/[subcategory/]name_of_file.jpg" | absolute_url }})`

HTML

`<img src="{{ "/assets/img/category/[subcategory/]name_of_file.jpg" | absolute_url }}" height="X" width="Y" alt="alternative name"/>`

Replace `X` and `Y` with numbers. Your don't need to have both `height=` and `width=`. If only one is provided the proportions of the image are kept when resized.