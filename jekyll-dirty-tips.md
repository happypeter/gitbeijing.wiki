## the problems

jekyll links my post to  

http://happypeter.github.com/peter-first-post.html

while my pages are acctuall under `hen`

http://happypeter.github.com/hen/peter-first-post.html

##  index
 in order to use this:

    <ul class="posts">
    {% for post in site.posts %}
    <li><span>{{ post.date | date_to_string }}</span> &raquo; <a href="/GitBeijing{{ post.url }}">{{ post.title }}</    a></li>
    {% endfor %}

I have to name `index.markdown`, `index.md` or `index.html` won't work.(It seemed to me, not sure about this)
