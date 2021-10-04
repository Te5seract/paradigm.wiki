Setup can take a few different forms. I will start off with one that I think will be the most popular.

To start off with, the `{? content ?}` is a required interpolation value to display the post content. The `post` property is also a required property, it will always be used as the key to the `{NPF}` value.

Of the 3 different render methods below you need only use one of them. They're already formatted for use.

***

## renderToPost()

_This works with infinite scroll_

This method is intended for direct post initialization. As each post is iterated through it will take a new instance of the Paradigm object and reference is post content element directly.

It is best practice to use the post's id for the post content class as seen below. It's also best to comment out any direct HTML interpolation values so as to not show ugly interpolation text as the theme is loading. Example below:

### Params:

`renderToPost(contentWrapper)`

_**contentWrapper:**_ _string (required)_

Where the post content will be inserted

```html
<!-- The post wrapper -->
<section class="posts">
    {block:Posts}

        <!-- the post item -->
        <article class="post" id="post-item">

            <!-- the post content -->
            <main class="post-content-{PostID}">
                <!--
                    {? content ?}
                -->
            </main>

            <!-- paradigm scripts -->
            <script type="module">
                import Paradigm from "https://dl.dropbox.com/s/ztsegy0ywaj4c5v/Paradigm.js";

                new Paradigm(function () {
                    this.posts([{
                        post : {NPF}
                    }]);

                    this.renderToPost(".post-content-{PostID}");
                });
            </script>

        </article>

    {/block:Posts}
</section>
```

***

## renderToElement()

_This does not work with infinite scroll_

This method renders out post content via HTML based interpolation. A little more is happening in this instance so I will go over it below the code example.

### Params:

`renderToElement(container, postItem)`

_**container:**_ _string (required)_

The post item's container

_**postItem:**_ _string (required)_

The post item template to reference

```html
<!-- The post wrapper -->
<section class="posts">

    <!-- the post item -->
    <article class="post">
        <!--
            {? content ?}

            <a class="{? permalink ?}">{? notes ?}</a>
        -->
    </article>

</section>

<script type="module">
    import Paradigm from "https://dl.dropbox.com/s/ztsegy0ywaj4c5v/Paradigm.js";

    var postList = [];
            
    {block:Posts}
        postList.push({
            post : {NPF},
            id : `{PostID}`,
            like : `{LikeButton}`,
            reblog : `{ReblogButton}`,
            notes : `{NoteCount}`,
            permalink : `{Permalink}`,
            tags : `
            {block:HasTags}
                {block:Tags}
                    <a href="{URLSafeTag}">#{Tag}</a>
                {/block:Tags}
            {/block:HasTags}`
        });
    {/block:Posts}

    new Paradigm(function () {
        this.posts(postList);
        
        this.renderToElement(".posts", ".post");
    });
</script>
```
Whatever has been defined in the post object `postList` in this example is accessible via interpolation:

```javascript
var postList = [];
            
{block:Posts}
    postList.push({
        post : {NPF},
        id : `{PostID}`, // accessed via {? id ?}
        like : `{LikeButton}`, // accessed via {? like ?}
        reblog : `{ReblogButton}`,
        notes : `{NoteCount}`,
        permalink : `{Permalink}`,
        tags : `
            {block:HasTags}
                {block:Tags}
                    <a href="{URLSafeTag}">#{Tag}</a>
                {/block:Tags}
            {/block:HasTags}`
        });
{/block:Posts}
```

Everything except for the `post` property is accessible with the `{?  ?}` tags. That being said you can name properties whatever you like; however, the `post` property is reserved and required.

***

## render()

_This does not work with infinite scroll_

This method is more JS centric. It will build each post and append them to the post container. Which means less HTML and more JS.

### Params:

`render(container, post, callback)`

_**container:**_ _string (required)_

The post item's container element

_**post:**_ _string (required)_

The post item's wrapper element

_**callback:**_ _function (required)_

The callback is where the post item's markup is written.

```html
<!-- The post wrapper -->
<section class="posts"></section>

<script type="module">
    import Paradigm from "https://dl.dropbox.com/s/ztsegy0ywaj4c5v/Paradigm.js";

    var postList = [];
            
    {block:Posts}
        postList.push({
            post : {NPF},
            id : `{PostID}`,
            like : `{LikeButton}`,
            reblog : `{ReblogButton}`,
            notes : `{NoteCount}`,
            permalink : `{Permalink}`,
            tags : `
            {block:HasTags}
                {block:Tags}
                    <a href="{URLSafeTag}">#{Tag}</a>
                {/block:Tags}
            {/block:HasTags}`
        });
    {/block:Posts}

    new Paradigm(function () {
        this.posts(postList);
        
        this.render(".posts", "article", () => {
            return(`
                {? content ?}
            `);
        });
    });
</script>
```