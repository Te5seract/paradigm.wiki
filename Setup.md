Setup can take a few different forms. I will start off with one that I think will be the most popular.

To start off with, the `{? content ?}` is a required interpolation value to display the post content.

## renderToPost()

This method is intended for direct post initialization. As each post is iterated through it will take a new instance of the Paradigm object.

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