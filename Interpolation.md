# Logic Blocks

Logic blocks will make more of an appearance once the Paradigm interpolation "engine" is extended.

## if

The if block is very simple, it's not intended for complex operations. The if block cannot be nested though there are some workarounds.

As you could imagine, anything between the if and endif will be rendered if the condition is true, otherwise anything within the if block is going to be removed.

```javascript
`
{% if {? value ?} %}
    {? value ?}
{% endif %}
`
```

***

## each

The each block will iterate an array and output its content individually. Like the if block it cannot be nested into another each block. If the value passed into the each block is not an array it will remove the entire block once it's evaluated.

```javascript
`
{% each {? value ?} as {? val ?} %}
    {? val ?}
{% endeach %}
`
```