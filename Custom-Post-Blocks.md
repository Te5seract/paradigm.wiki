## Introduction

Paradigm by default will already have a bunch of post content blocks defined out-of-the-box so that developers who don't know JS won't have to go about writing a bunch of code to display certain post content.

These post blocks allow you to layout a post's content type however you please.

**All interpolation keys are case insensitive.**

Custom blocks are to be called _before_ the `this.posts()` method.

```javascript
    new Paradigm(function () {
        // custom post blocks

        this.posts(postList);
        
        this.render(".posts", "article", () => {
            return(`
                {? content ?}
            `);
        });
    });
```

***

## Reserved Global Interpolation Keys

`{? source ?} or {? source-blog ?} or {? blog ?}` gets the source blog.

`{? source-background-color ?} or {? source-background-colour ?} or {? source-background ?}` gets the source blogs background colour.

`{? source-link-color ?} or {? source-link-colour ?}` gets the source blog's link colour

`{? source-title-color ?} or {? source-title-colour ?}` gets the source blog's title colour

***

## blockText()

The text block has some reserved interpolation keys:

`{? text ?} or {? txt ?}` outputs the text of the post.

```javascript
this.blockText(() => {
    return(`
        {% if {? source ?} %}
            {? source ?}
        {% endif %}

        {? text ?}
    `);
});
```

***

## blockImage()

The image block has some reserved interpolation keys:

`{? img ?} or {? image ?} or {? images ?}` outputs the post's image content

```javascript
this.blockImage(() => {
    return(`
        {% if {? source ?} %}
            {? source ?}
        {% endif %}

        <section class="_paradigm-image-wrapper">
            {? image ?}
        </section>
    `);
});
```

## blockImageSet()

The image set block has some reserved interpolation keys:

`{? img ?} or {? image ?} or {? images ?}` outputs the post's image set content

`{? img-url ?} or {? image-url ?}` is going to hold an array value of the post's image urls

`{? use-paradigm-imageset ?} or {? use-paradigm-photoset ?}` is going to hold a custom `<paradigm-photoset>` element to display the default image set.

```javascript
this.blockImageSet(() => {
    return(`
        {% if {? source ?} %}
            {? source ?}
        {% endif %}

        {? use-paradigm-imageset ?}
    `);
});
```

If you desire to layout image sets in a particular way this is where the each block would come in.

```javascript
this.blockImageSet(() => {
    return(`
        {% if {? source ?} %}
            {? source ?}
        {% endif %}

        {% each {? image-url ?} as {? url ?} %}
            <div class="image-container"><img src="{? url ?}"></div>
        {% endeach %}
    `);
});
```

***

## blockAsk()

The ask block has some reserved interpolation keys:

`{? ask ?} or {? question ?}` outputs the asker's question

`{? asker-name ?} or {? asker ?}` outputs the asker's name

`{? asker-url ?} or {? asker-link ?}` outputs the asker's url

`{? answer ?}` outputs the answerer's answer as built HTML

`{? answer-text ?}` outputs the answerer's answer as just text, if there is no answer this will be blank. Logic blocks work with this.

`{? answer-name ?} or {? answerer ?}` outputs the answerer's  name

`{? answer-url ?} or {? answer-link ?}` outputs the answerer's url

```javascript
this.blockAsk(() => {
    return(`
        {% if {? source ?} %}
            {? source ?}
        {% endif %}

        <section class="_paradigm-question-wrapper">
            <p>Asked by: <a href="{? asker-url ?}">{? asker-name ?}</a></p>
            {? ask ?}
        </section>

        {? answer ?}
    `);
});
```

Behind the scenes the `{? answer ?}` is technically a custom interpolation key, it holds HTML markup to the answerer's answer.

***

## blockVideo()

The video block has some reserved interpolation keys:

`{? vid ?} or {? video ?}` outputs the video player

`{? vid-url ?} or {? video-url ?}` outputs the video url

`{? vid-title ?} or {? video-title ?}` outputs the video title - if there is one

```javascript
this.blockVideo(() => {
    return(`
        {% if {? source ?} %}
            {? source ?}
        {% endif %}
        
        <section class="_paradigm-video-wrapper">
            {? video ?}
        </section>
    `);
});
```

***

## blockAudio()

The video block has some reserved interpolation keys:

`{? audio ?}` outputs the audio player

`{? album-art ?} or {? artwork ?}` outputs the album art url - if there is any

`{? album-art-image ?} or {? album-art-img ?}` outputs the album art image - if there is any

```javascript
this.blockAudio(() => {
    return(`
        {% if {? source ?} %}
            {? source ?}
        {% endif %}

        <section class="_paradigm-audio-wrapper">
            {? audio ?}
        </section>
    `);
});
```

***

## blockLink()

The link block has some reserved interpolation keys:

`{? link ?}` outputs the link

`{? img ?} or {? image ?} or {? images ?}` outputs the link preview image - if there is one

`{? title ?}` outputs the link title

`{? url ?}` outputs the link url

`{? link-src ?} or {? link-source ?}` outputs the link source

`{? description ?}` outputs the link description

```javascript
this.blockLink(() => {
    return(`
        {% if {? source ?} %}
            {? source ?}
        {% endif %}

        <section class="_paradigm-link-wrapper">
            {? link ?}
        </section>
    `);
});
```