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

`{? img-url ?} {? image-url ?}` is going to hold an array value of the post's image urls

`{? use-paradigm-imageset ?} {? use-paradigm-photoset ?}` is going to hold a custom `<paradigm-photoset>` element to display the default image set.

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