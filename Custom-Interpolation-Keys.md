## Introduction

With Paradigm you have the option to define your own interpolation keys and values. This is to give as much flexibility as possible and enables you some ability to define your own design patterns.

***
## data()

The data method takes an html markup string to prepare it for interpolation.

```javascript
this.extend.data(markup);
```

markup: string (required)

The HTML string to prepare for interpolation
***
## getRenderMarkup()

Before creating any custom keys and values it's best to have a reference to the render markup. This method intercepts the render method and allows you to inject your own HTML into it.

```javascript
getRenderMarkup(callback);
```

_**callback:**_ _function (required)_

The callback method takes a single parameter that gives you the render HTML markup so you can alter it.

```javascript
this.getRenderMarkup((html) => {
    return html;
});
```

Before the HTML is returned you can use the defineValue method and the setKeyValue method
***


## defineKey()

This method allows you to define an interpolation key.

```javascript 
this.extend.defineKey(accessorName, keys);
```

_**accessorName:**_ _string (required)_

The accessor name is a reference for the inner workings of the library. It will use this accessor name as a reference to the values that will be set later.

_**keys:**_ _array (required)_

The keys are the valid interpolation keys that reserve the value's place. You can use more than one key for a single value to increase flexibility.

```javascript
this.extend.defineKey("myValue", ["custom-val", "custom-value"]);
// {? custom-val ?} or {? custom-value ?} are now ready to have values attributed to them
```

***

## setKeyValue() 

This method will set the value for the keys you've defined. This method also returns the interpolated HTML data passed into the `this.extend.data()` method.

```javascript
this.extend.setKeyValue(values);
```

_**values:**_ _object (required)_

An object is made up of the defineValue name and the value attributed to it:

```javascript
// prepare for interpolation
this.extend.data(html);

// define values
this.extend.defineKey("myValue", ["custom-val", "custom-value"]);
this.extend.defineKey("footer", ["footer", "footer-content"]);

// set values (multiple can be set in the one call)
html = this.extend.setKeyValue({
    myValue : {
        value : `
            <div class="container">
                <p>This is custom content</p>
            </div>
        `
    },
    footer : {
        value : `
            {% if {? tags ?} %}
                <footer class="post-footer">
                    {? tags ?}
                </footer>
            {% endif %}
        `
    }
});
```

***
## context

In context all of this should end up looking like this: 

```javascript
new Paradigm(function () {
    this.posts(postList);  

    this.getRenderMarkup((html) => {
        // give the interpolation engine a reference to the HTML you're modifying
        this.extend.data(html);

        // define values
        this.extend.defineValue("myValue", ["custom-val", "custom-value"]);
        this.extend.defineValue("footer", ["footer", "footer-content"]);

        // set values (multiple can be set in the one call)
        html = this.extend.setValue({
            myValue : {
                value : `
                    <div class="container">
                        <p>This is custom content</p>
                    </div>
                `
            },
            footer : {
                value : `
                    {% if {? tags ?} %}
                        <footer class="post-footer">
                            {? tags ?}
                        </footer>
                    {% endif %}
                `
            }
        });

        return html;
    });

    // render post markup
    this.render(".posts", "article", () => {
        return(`
            {? custom-val ?}

            {? content ?}

            {? footer ?}
        `);
    });
});
```

***
## Other Use Cases

Custom interpolation keys can be used in other ways as well, including with custom post blocks or even for the markup render method.

```javascript
new Paradigm(function () {
    this.posts(postList);  

    // custom image block
    this.blockImage(() => {
        var html = `
            <section class="image-wrapper">
                {? image ?}

                {? info ?}
            </section>
        `;

        this.extend.data(html);

        this.extend.defineKey("info", ["info", "information"]);

        html = this.extend.setKeyValue({
            info : {
                value : "This is an image post"
            }
        });

        return html;
    });

    // render post markup
    this.render(".posts", "article", () => {
        return(`
            {? content ?}
        `);
    });
});
```

The order in which a key's value is set matters too.

```javascript
new Paradigm(function () {
    this.posts(postList);

    // render post markup
    this.render(".posts", "article", () => {
        var html = `
            {? content ?}

            {? footer ?}
        `;

        this.extend.data(html);

        this.extend.defineKey("footer", ["footer", "footer-content"]);
        this.extend.defineKey("controls", ["controls", "footer-controls"]);

        html = this.extend.setKeyValue({
            footer : {
                value : `
                    <footer class="post-footer">
                        {% each {? controls ?} as {? control ?} %}
                            {? control ?}
                        {% endeach %}
                    </footer>
                `
            },
            controls : {
                value : [
                    `<li>{? reblog ?}</li>`,
                    `<li>{? like ?}</li>`,
                    `<li>{? notes ?}</li>`
                ]
            }
        });

        return html;
    });
});
```

In the above example, the `{? controls ?}` key needs a reference before values can be given to it, hence the reason footer is given a value first.