Setup can take a few different forms. I will start off with one that I think will be the most popular.

To start off with, the `{? content ?}` is a required interpolation value to display the post content.

## renderToPost()

This method is intended for direct post initialization. As each post is iterated through it will take a new instance of the Paradigm object and reference is post content element directly.

It is best practice to use the post's id for the post content class as seen below. It's also best to comment out any direct HTML interpolation values so as to not show ugly interpolation text as the theme is loading. Example below:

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