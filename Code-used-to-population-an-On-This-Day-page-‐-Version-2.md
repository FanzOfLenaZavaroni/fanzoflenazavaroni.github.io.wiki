Example of the code used for On This Day 1 January to use another day just change the `OnThisDay1January` part of the code to reflect the day and month you wish to use.

Then in each of the posts, you wish to populate an on this day with just add `categories: OnThisDay1January` to the post's frontmatter.

If a post has a need for more than one On This Day just add for example `categories: [OnThisDay1January, OnThisDay4July]` this will add the same post to an On This Day for 1 January and 4 July.

On this repo each of the On This day files is saved in a folder called `onthisday` with each subfolder named from `O1` all the way through to `12` representing the 12 months and within each subfolder is a set of files name for example `01-01.md` and if for example, you view `01-01.md` then part of its content will be the code below other content will be the frontmatter required for the page.

**Note:** On your own repo you will need to change `post.maintitle` to `post.title` as on this repo `title` and `maintitle` frontmatter provide slightly different versions of the page title.

`{% if site.categories.OnThisDay1January == null and site.categories.Repeat1January == null %}`
`<strong>Sorry no known details for today</strong>`
`{% endif %}`

`{% if site.categories.OnThisDay1January == null %}`
`{% else %}`
`{% for post in site.categories.OnThisDay1January reversed %}`
`<strong>{{ post.before }} {{ post.date | date: "%e %B %Y" }} {{ post.after }}</strong>`
`<ul>`
`<li> ——: <a href="{{ post.url }}"><strong>{{ post.maintitle }}</strong> - {{ post.post_description }}</a></li>`
`</ul>`
`{% endfor %}`
`{% endif %}`

`{% if site.categories.Repeat1January == null %}`
`{% else %}`
`{% for post in site.categories.Repeat1January reversed %}`
`<strong>{{ post.before }} {{ post.date | date: "%e %B %Y" }} {{ post.after }}</strong>`
`<ul>`
`<li> ——: <a href="{{ post.url }}"><strong>{{ post.maintitle }}</strong> - {{ post.post_description }}</a></li>`
`</ul>`
`{% endfor %}`
`{% endif %}`