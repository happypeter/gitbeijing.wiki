## link to a .md page
if you want to have link to a .md page
you need to have

[link](link.html)

and for me I had these issues

- I had a `link.md`, won't work
- rename it into `link.markdown`, the link failed still
- have 

        ---
        layout: post
        ---

  added to the `link.markdown`, now link worked
## {{ page.title}} issue

for a post page given the name like `2010-8-26-letter-to-Hanchong.md`
`{{ page.title}}` has its default value, but for pages like `index.markdown`
you need to have 'title' in the headers:

    ---
    layout: post
    title: What I Do
    ---

## Path problem
I've experienced some issues when I try to add links to my posts or images, it
is now clear to me that if you are linking for `happypeter.github.com` you can
use things like `/images/xx.png` or `<a href="{{ post.url }}">`, but if you
are doing the same for GitBeijing(or hen), you will nedd to have relative
position in mind.

Let's take `GitBeijing/index.markdown` for example: `src='images/people.png'`
should be used rather than `src='/images/people.png'` `<a href="{{ post.url
}}">` won't work, instead you shoud use `<a href="/GitBeijing{{ post.url }}">`

NOTE: maybe I should use `category.post.url` because `GitBeijing{{post.url}}`
feels dirty. but it works now, no need to fix :)

##  index
 in order to use this:

    <ul class="posts">
    {% for post in site.posts %}
    <li><span>{{ post.date | date_to_string }}</span> » <a href="/GitBeijing{{ post.url }}">{{ post.title }}</    a></li>
    {% endfor %}

I have to name `index.markdown`, `index.md` or `index.html` won't work.(It seemed to me, not sure about this)

## get all branches
when you clone a repo, you only see the master branch, so `git branch` only
shows one branch, now, if you want to get another branch, you use `git branch
-r` and `git clone TheRemoteBranchYouSeeIntheAboveOutPut`
